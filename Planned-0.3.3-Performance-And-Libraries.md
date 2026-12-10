# Planned 0.3.3: Performance and libraries

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [Streaming: record by record](#streaming-record-by-record)<br>
3\. [Off the main thread](#off-the-main-thread)<br>
4\. [Libraries: use one or build it](#libraries-use-one-or-build-it)<br>
5\. [Requirements](#requirements)
<!-- /toc -->

## The goal

A file with 100,000 objects loads and saves without a visible stall. No call reads a whole file into memory when it can read it record by record, and no long job blocks the main thread unless I ask for that.

## Streaming: record by record

Readers and writers work on a file, not on one large text. A reader keeps a small window of the file in memory and hands out one record at a time; a writer writes each record as soon as it has it.

```mermaid
flowchart LR
    F[(File)] -->|window of a few KiB| R[Reader]
    R -->|one record of plain values| M[DataMapper]
    M -->|one object| A[Array of objects]
    A -->|one object| M2[DataMapper]
    M2 -->|one record| W[Writer]
    W -->|bytes, flushed in blocks| F2[(File)]
```

```gdscript
var reader := JSONReader.open("user://items.json")       # the readers of today: a static open(), then record by record
while not reader.is_eof():
	var record: Dictionary = reader.read_record()         # only this record is in memory
	inventory.add(DataMapper.from_values(record, Item))
reader.close()
```

What streams and what cannot:

| Format | Read record by record | Write record by record | Note |
|---|---|---|---|
| JSON | yes | yes | an array at the top, or an array under a key |
| CSV | yes | yes | one line is one record (quoted cells can span lines) |
| INI | yes | yes | a record ends where the next numbered section starts |
| XML | yes | yes | one `record` element at a time |
| YAML | yes | yes | one list entry at a time |
| TOML | yes | yes | one `[[table]]` at a time |
| Binary layout | yes, and any record directly | yes | fixed record size |
| SQLite | yes, row by row | yes, in one transaction | the database does it |

A file that is one large nested document, not a list, is read in one piece. The `serialize()` and `deserialize()` calls that take or return a text work on memory by their nature; the `_to_file` and `_from_file` calls stream. A flat format with inner tables streams each table on its own; the reader of an inner table groups its rows by `parent`.

## Off the main thread

Every `_from_file` and `_to_file` call has a `request_` form that returns at once and reports progress. It returns a started `LoadRequest`, the class the engine already uses for everything that loads, so a loading screen can show it without extra code. The request gets a new kind for data and also covers writing.

```gdscript
var entries: Array[Item] = []
var request := JSONDeserializer.request_deserialize_from_file_into("user://items.json", entries)
request.changed.connect(func(): progress_bar.value = request.get_ratio())
request.finished.connect(func(): inventory.entries = entries)       # the target that was passed in is filled
request.failed.connect(func(error): print("Loading failed: ", error_string(error)))

var save := JSONSerializer.request_serialize_to_file("user://items.json", inventory.entries)
```

```mermaid
sequenceDiagram
    participant G as Game (main thread)
    participant W as Worker thread
    participant F as File
    G->>W: request_deserialize_from_file_into(path, entries)
    loop one block of records at a time
        W->>F: read a block
        F-->>W: text
        W->>W: text to plain values
        W-->>G: block of plain values
        G->>G: plain values to objects, at most a few ms per frame
        G-->>G: signal changed
    end
    G-->>G: signal finished
```

- **The worker thread** reads the file and turns text into plain values. That is the slow part, and it touches no object of the game.
- **The main thread** turns plain values into objects, a slice per frame with a time budget. This is a choice, not a limit of the engine: converters and scripts may touch the scene. `options.build_on_worker = true` builds resources on the worker thread too, for classes without a converter; nodes are always changed on the main thread.
- **A block** holds the records that fit into about 1 MiB of plain values, at least 64 and at most 4096 records. At most two blocks exist at a time.
- **Writing** runs the other way: the main thread turns objects into plain values in slices, the worker thread writes them.
- **Web export** has no threads: the same request reads a slice per frame on the main thread. The code of the game does not change.
- **Without a scene tree** (a tool script, a test) the request runs as the blocking call and is finished when it returns.
- **Cancel:** `request.cancel()` stops after the current block.
- **No half files.** A writer writes to a temporary file and renames it at the end, as the writers of today do. A write of several files renames them one after the other at the end; a failure in between is reported with the names of the files that were replaced. SQLite uses one transaction.
- **Where a game can write:** `user://`. `res://` is read-only in an exported game; the calls return an error there.
- The blocking calls stay for small files and for tools.

## Libraries: use one or build it

For every format there are popular C++ libraries. Whether to use one was measured before: 100,000 rows with 10 columns each, flat records, full load into a table with one array per column, editor release build (setup in #566, numbers in #576, shipped readers in #597).

| Format | 0.3.1 reader (#576, series A) | Prototype reader (#576) | Shipped reader (#597) | Best library (#576) |
|---|---|---|---|---|
| JSON | 892 ms | 52 ms | 54.4 ms | simdjson 44.7 ms |
| XML | 1010 ms | 55.7 ms | 78.6 ms | pugixml 135 ms |
| YAML | 676 ms | 42.5 ms | 85.2 ms | rapidyaml 262 ms |
| TOML | 785 ms | 47.7 ms | 99.9 ms | toml++ 912 ms |
| INI | 901 ms | 45.6 ms | 103.7 ms | inih 371 ms |
| CSV | not in this series | not in this series | 58.0 ms | not measured |

- The prototypes read only the dialect our writer produces and no nesting; the shipped readers are the honest numbers.
- Only simdjson beats our own reader, by 1.2x. Every other library is slower than the shipped reader of its format.
- The libraries are built for whole documents: they build a tree of every value and hand that over. Our readers hand each value straight to its place, which is why they win on lists of records.
- The rule set in #566 stays: a library comes in only when it is more than 2x faster end to end and builds on every platform, the web export included.

| Format | Candidates looked at | Decision for 0.3.3 |
|---|---|---|
| JSON | simdjson (Apache-2.0), yyjson (MIT), RapidJSON (MIT) | own reader and writer. simdjson is below the 2x rule and adds 300 to 600 KB to every export. |
| XML | pugixml (MIT), Expat (MIT) | own reader (the fast path of #597). Godot's `XMLParser` stays untouched and is not used for records; calling it per row was the cost #572 found. |
| YAML | rapidyaml (MIT), libyaml (MIT) | own reader for the part of YAML the concept of this format names. |
| TOML | toml++ (MIT) | own reader. |
| CSV | csv-parser, fast-cpp-csv-parser | own reader. Both libraries throw exceptions and bring their own threads and file access; neither builds for the web export. |
| INI | inih (BSD-3) | own reader. |
| SQLite | SQLite (public domain) | the library, as today (`thirdparty/sqlite`). Nobody rebuilds a database. |
| Binary layout | FlatBuffers, MessagePack, Cap'n Proto | own reader and writer. These libraries define their own file formats with a description inside the file or generated code; a fixed record with a layout outside is a few lines on top of `FileAccess`. |

What is taken from the libraries is their ideas, not their code: reading in place without copying text (yyjson, pugixml), reading on demand instead of building a tree (simdjson), and one fast shared routine that turns text into numbers.

What is known and what is not:

- The fast paths of #597 move into the format modules and become the base of the `Reader` classes. They cover flat record lists (target 1, and the rows of target 5).
- Nested files (targets 2 to 4) take the general reader of today, which is slower. There is no measurement for them yet.
- The numbers above fill a table with one array per column. 0.3.3 hands out one dictionary per record and builds one object per record; #576 names exactly this as the dominant cost (14 to 25 µs per GDScript object). So these requirements start with a baseline measurement, not with a guess.

## Requirements

Expected values first; the measured values are added when the code exists, with machine and build type.

| ID | Requirement | Expected | Measured |
|---|---|---|---|
| P-1 | Reading 100,000 items of target 1 from a file into plain values, per text format | baseline first: the reader of 0.3.2 into `Array[Dictionary]`; then at most that value | open |
| P-2 | Reading the same file into an `Array[Item]` with the blocking call | at most 2.5 s in GDScript, at most 3.1 s in C# (#576, 14 to 25 µs per object); target after the rework: baseline first | open |
| P-3 | Longest frame while a request reads or writes that file in a running game at 60 frames per second | at most 16.7 ms plus 8 ms | open |
| P-4 | Peak memory while a request streams that file, above the finished array | at most 2 blocks of 1 MiB plus the read window | open |
| P-5 | Writing 100,000 items to a file, per text format | baseline first: `save()` of 0.3.2; then at most that value | open |
| P-6 | Reading record 50,000 by its position from a binary layout file of 100,000 records, file already open | at most 0.1 ms | open |
| P-7 | Web export: a request reads 10,000 items without threads, in a build with the default heap | finishes, longest frame as P-3 | open |
| P-8 | A cancelled or failed write of one file leaves the old file byte-identical | passes | open |
| P-9 | No format module adds a third-party library except SQLite | passes | open |
| P-10 | Nested files: 10,000 quests of target 2, read and written per format | baseline first | open |

- Concept: [#827](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/827); earlier measurements: [#566](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/566), [#576](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/576), [#597](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/597)

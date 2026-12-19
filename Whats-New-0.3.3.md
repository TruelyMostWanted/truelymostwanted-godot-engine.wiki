# What's New in Truely 0.3.3

*2026-12-18 · Godot 4.8 stable · commit [`712f72af36`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/712f72af36b) · [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.3-godot4.8)*

![Banner of Truely 0.3.3](images/Whats-New/0.3.3/banner.png)

Truely 0.3.3 rebuilds the data file formats and their docks: one module per format, a Tables, a Tree and a SQLite Database dock, and Serialize As in the editor menus. It is based on Godot 4.8 stable (0.3.2: RC 3).

Coming from 0.3.2? Read [Breaking changes](#breaking-changes) first. Jump to the [Downloads](#downloads) section.

<!-- toc -->
**Contents**

1\. [Highlights](#highlights)<br>
&emsp;1.1\. [Data files: One module per format](#data-files-one-module-per-format)<br>
&emsp;1.2\. [Editor: Tables, Tree and SQLite Database docks](#editor-tables-tree-and-sqlite-database-docks)<br>
&emsp;1.3\. [Editor: Serialize As and Deserialize From](#editor-serialize-as-and-deserialize-from)<br>
&emsp;1.4\. [Localization: Catalogs in the Tables dock](#localization-catalogs-in-the-tables-dock)<br>
&emsp;1.5\. [Editor: Truely theme](#editor-truely-theme)<br>
&emsp;1.6\. [And more!](#and-more)<br>
2\. [Breaking changes](#breaking-changes)<br>
3\. [Known limits](#known-limits)<br>
4\. [Changelog](#changelog)<br>
5\. [Downloads](#downloads)<br>
6\. [Bug reports](#bug-reports)<br>
7\. [Measurements](#measurements)<br>
&emsp;7.1\. [Reading data files](#reading-data-files)<br>
&emsp;7.2\. [Tables, nested records and many keys](#tables-nested-records-and-many-keys)<br>
&emsp;7.3\. [Writing data files](#writing-data-files)<br>
&emsp;7.4\. [Memory](#memory)<br>
&emsp;7.5\. [How it was measured](#how-it-was-measured)
<!-- /toc -->

## Highlights

### Data files: One module per format

JSON, CSV, INI, XML, YAML, TOML, binary records and SQLite each have their own module. All follow the same scheme: a `Reader`, a `Writer`, a `Serializer`, a `Deserializer` and an `Options` class. SQLite has no reader and writer, because the database does that job.

A file holds only your values, no `$type` marker. Your code names the type: a typed array, a class or an existing object.

```gdscript
JSONSerializer.serialize_to_file("user://items.json", items)

var loaded: Array[Item] = []
JSONDeserializer.deserialize_from_file_into("user://items.json", loaded)
```

- `try_` calls return a `DataResult` with the error, its line and its column.
- `DataMapper` applies the same rules for enums, colors and nested objects to every format.
- `DataLayout` names and types the columns when no class is at hand.
- `NodeRecords` writes the nodes of a scene as records and applies them again.

Wiki: [Text Serialization](Text-Serialization), [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [Binary Layout](Binary-Layout), [Node Records](Node-Records)  
Issue: [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)  
PRs: [#882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882) to [#891](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/891)

### Editor: Tables, Tree and SQLite Database docks

Three docks replace the old Data Table, Data Tree and INI docks.

- **Tables:** the lists of records in JSON, CSV, INI, XML, YAML and TOML files.
- **Tree:** nested files as a tree, with the attributes of the selected node beside it.
- **SQLite Database:** create a database and its tables, edit rows and columns, run queries.

In the Tables and Tree docks, a file starts in **View Mode**: you type in the script editor and the dock follows. In **Edit Mode** the dock edits the file and the script editor is locked. Both share one undo history.

Select a data file in the FileSystem dock, or double-click a database.

![The Tables dock in Edit Mode: lists of files and tables on the left, the rows of a CSV file as a grid on the right.](images/Whats-New/0.3.3/tables-dock.png)

![The Tree dock: the nodes of a JSON file as a tree, the attributes of the selected node as a table.](images/Whats-New/0.3.3/tree-dock.png)

![The SQLite Database dock with the Rows tab of a table and the tabs Columns and Query.](images/Whats-New/0.3.3/sqlite-dock.png)

Wiki: [Data Docks](Data-Docks), [View Mode and Edit Mode](Data-Files-View-And-Edit-Mode), [SQLite Database Dock](SQLite-Database-Dock)  
Issues: [#871](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/871), [#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873), [#875](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/875), [#877](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/877)  
PR: [#906](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/906)

### Editor: Serialize As and Deserialize From

Write an array, a dictionary, a resource or the nodes of a scene to a file without a script, and read it back. A preview shows what arrives before anything changes. **Save In SQLite Database** creates a table or inserts into one.

Right-click a property in the Inspector or a node in the Scene dock, or open the resource menu of the Inspector.

![The Serialize As dialog with path, name, the list of files it writes and the checkboxes Data and DataLayout.](images/Whats-New/0.3.3/serialize-as.png)

![The Deserialize From preview: the records of a file before they replace an array.](images/Whats-New/0.3.3/deserialize-from.png)

Wiki: [Serialize As And Deserialize From](Serialize-As-And-Deserialize-From)  
Issue: [#868](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/868)  
PR: [#906](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/906)

### Localization: Catalogs in the Tables dock

Localization catalogs open in the new Tables dock: one row per key, one column per locale, missing translations marked. **+ Locale...** adds a language. **Save POT...** writes a template for translators.

Open a catalog in the Inspector and switch the dock to Edit Mode.

![A localization catalog in the Tables dock with one column per language and marked missing translations.](images/Whats-New/0.3.3/catalog-tables-dock.png)

Wiki: [Localization Editor](Localization-Editor)  
Issues: [#873](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/873), [#879](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/879)  
PR: [#911](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/911)

### Editor: Truely theme

A third editor style next to Modern and Classic: Modern with a fixed dark, flat palette. Modern stays the default.

Choose **Truely** in Editor Settings > Interface > Theme > Style.

![The editor in the Truely style with the Tables dock open at the bottom.](images/Whats-New/0.3.3/truely-theme.png)

Wiki: [Data Docks](Data-Docks#style-truely-theme)  
Issues: [#893](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/893), [#894](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/894)  
PR: [#906](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/906)

### And more!

- Data files: The readers are about as fast as those of 0.3.2, and a JSON file goes into a `DataTable` in 47 ms instead of 122 ms ([#913](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/913), [#842](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/842), PR [#918](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/918)).
- Core: The engine is based on Godot 4.8 stable ([#892](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/892)).
- Editor: The version label reads `Truely 0.3.3 (Godot 4.8.0-stable-dotnet)` in the .NET build.
- Editor: Large texts without line wrapping open faster, because only the lines that are read are laid out ([#899](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/899), PR [#909](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/909)).
- Core: Project settings that name a `.tres` file load at start without errors, the speakers file included ([#896](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/896), [#902](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/902), PR [#907](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/907)).
- Cutscenes: The preview names the skip input, and an unusable `skip_action` gives a warning ([#897](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/897), PR [#908](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/908)).
- Time: Unscaled physics clocks count full physics steps, and the **Left** column of the Debugger Time tab is no longer cut ([#898](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/898), PR [#910](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/910)).
- Build: CI finds release errors in minutes instead of after the long builds ([#805](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/805), [#806](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/806), PRs [#809](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/809), [#807](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/807)).

![The Time tab of the Debugger with the full values in the Left column.](images/Whats-New/0.3.3/time-debugger.png)

## Breaking changes

The old classes are gone without aliases. [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3) lists every old call with its new one. The most important points:

- `ResourceTextSerializer`, `SerializerOptions`, `RecordReader` and `RecordWriter` are replaced by the classes of each format.
- `JSON` is Godot's class again. `CSV`, `INI`, `XML`, `YAML` and `TOML` hold the text of a file with read-only `data`.
- `DataTableSchema`, its columns and its validation are replaced by `DataLayout`. `DataEdit` is replaced by `JSONEdit`, for JSON only.
- `CFG` and `TextDataFile` are removed. `.cfg` files load as `TextFile`; read their values with `ConfigFile`.
- Most settings under `filesystem/resources/text_formats/` are gone. The new ones are under `data_files/`.

## Known limits

- Files with about 200 different keys per record take 1.4 to 1.6 times as long to read as in 0.3.2. Other formats and sizes are under [Measurements](#measurements).
- The docks show files up to 4 MiB. To raise that, raise both project settings `data_files/docks/max_file_size_mb` and `filesystem/data_tables/document_limit_mb`.
- A `.gd` file with 100,000 lines still takes minutes to open.
- Background loading of large data files moved to [0.4.0](Planned-Version-0.4.0#load-and-save-large-data-files-in-the-background).

## Changelog

**76 issues** were closed with **20 pull requests** for this release. Full range: [truely-0.3.2-godot4.8-rc3...truely-0.3.3-godot4.8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-0.3.2-godot4.8-rc3...truely-0.3.3-godot4.8).

## Downloads

Files are listed in the [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.3-godot4.8); file names are explained on the [Releases](Releases) page.

## Bug reports

Report bugs on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

## Measurements

Windows 11, editor build with Mono. Text of 100,000 lines from PR [#909](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/909), medians.

| Step | Expected | Before | Measured |
|---|---|---|---|
| Extra start time with the text open | about 2 s | 15.1 s | 1.7 s |
| Set the text | about 0.5 s | 4501 ms | 716 ms |
| Change the font size | below 0.5 s | 3964 ms | 279 ms |

### Reading data files

Time to read a file with 100,000 records, shorter is better. – means Godot has no class for the format.

> [!NOTE]
> 0.3.3 has faster readers than the development build 0.3.3-dev: [#913](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/913), PR [#918](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/918). Names, values and the data files they write stay the same. The numbers here were measured with the new code.

#### C++ Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3-dev | Truely 0.3.3 |
|---|---|---|---|---|
| JSON, `JSON::parse_string()` | 419 ms | 446 ms | 450 ms | 470 ms |
| JSON, `JSONReader` | – | 157 ms | 287 ms | 167 ms |
| CSV | 902 ms | 183 ms | 204 ms | 170 ms |
| INI | 903 ms | 198 ms | 560 ms | 216 ms |
| XML | 403 ms | 200 ms | 735 ms | 198 ms |
| YAML | – | 178 ms | 413 ms | 217 ms |
| TOML | – | 186 ms | 259 ms | 201 ms |
| Binary records | 539 ms | 135 ms | 135 ms | 135 ms |
| SQLite | – | 162 ms | 162 ms | 163 ms |

#### GDScript Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3-dev | Truely 0.3.3 |
|---|---|---|---|---|
| JSON, `JSON.parse_string()` | 416 ms | 446 ms | 461 ms | 463 ms |
| JSON, `JSONReader` | – | 156 ms | 291 ms | 166 ms |
| CSV | 916 ms | 182 ms | 205 ms | 164 ms |
| INI | 947 ms | 198 ms | 591 ms | 215 ms |
| XML | 714 ms | 194 ms | 731 ms | 201 ms |
| YAML | – | 179 ms | 415 ms | 218 ms |
| TOML | – | 188 ms | 269 ms | 202 ms |
| Binary records | 551 ms | 139 ms | 140 ms | 133 ms |
| SQLite | – | 164 ms | 163 ms | 164 ms |

#### C# Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3-dev | Truely 0.3.3 |
|---|---|---|---|---|
| JSON, `Json.ParseString()` | 528 ms | 557 ms | 573 ms | 576 ms |
| JSON, `JsonReader` | – | 158 ms | 290 ms | 168 ms |
| CSV | 2036 ms | 184 ms | 204 ms | 163 ms |
| INI | 1560 ms | 201 ms | 557 ms | 209 ms |
| XML | 1745 ms | 193 ms | 731 ms | 195 ms |
| YAML | – | 192 ms | 440 ms | 217 ms |
| TOML | – | 186 ms | 259 ms | 200 ms |
| Binary records | 1035 ms | 192 ms | 137 ms | 134 ms |
| SQLite | – | 165 ms | 163 ms | 165 ms |

#### What the numbers show

- The Truely readers take about the same time in all three languages, because one call reads all records.
- Godot's own classes need one call per line, node or value. In C# each call costs more, so CSV, INI, XML and binary records take longer there.
- The new readers take less time than Godot's own classes in every format that Godot has. `XMLReader` takes half the time of an `XMLParser` loop in C++ and less than a third of one in GDScript.
- They are about as fast as those of 0.3.2. YAML takes 13 to 22 % longer.

### Tables, nested records and many keys

**Table** loads a file with 100,000 records into a `DataTable` in one step. **Nested** reads 10,000 records with lists and objects inside. **Many keys** reads 2,000 records with the same 200 keys each.

| Case | C++ 0.3.2 | C++ 0.3.3 | GDScript 0.3.2 | GDScript 0.3.3 | C# 0.3.2 | C# 0.3.3 |
|---|---|---|---|---|---|---|
| Table, JSON | 120 ms | 48 ms | 122 ms | 47 ms | 122 ms | 50 ms |
| Table, CSV | 209 ms | 167 ms | 208 ms | 163 ms | 209 ms | 166 ms |
| Nested, JSON | 117 ms | 48 ms | 117 ms | 48 ms | 115 ms | 49 ms |
| Nested, INI | 94 ms | 112 ms | 95 ms | 111 ms | 96 ms | 110 ms |
| Nested, XML | 18 ms | 75 ms | 18 ms | 74 ms | 19 ms | 73 ms |
| Nested, YAML | 87 ms | 59 ms | 87 ms | 51 ms | 87 ms | 52 ms |
| Nested, TOML | 90 ms | 63 ms | 91 ms | 63 ms | 92 ms | 64 ms |
| Many keys, JSON | 69 ms | 105 ms | 66 ms | 104 ms | 69 ms | 106 ms |
| Many keys, YAML | 71 ms | 113 ms | 69 ms | 110 ms | 71 ms | 111 ms |
| Many keys, TOML | 75 ms | 106 ms | 76 ms | 108 ms | 76 ms | 112 ms |

- Nested XML is not comparable: 0.3.2 returned the inner parts as text, 0.3.3 returns dictionaries and arrays.
- Files with about 200 different keys take 1.4 to 1.6 times as long as in 0.3.2.

### Writing data files

Time to write 100,000 records, and 10,000 nested records.

| Case | C++ 0.3.2 | C++ 0.3.3 | GDScript 0.3.2 | GDScript 0.3.3 | C# 0.3.2 | C# 0.3.3 |
|---|---|---|---|---|---|---|
| JSON | 650 ms | 395 ms | 632 ms | 363 ms | 651 ms | 399 ms |
| CSV | 240 ms | 259 ms | 190 ms | 236 ms | 237 ms | 255 ms |
| INI | 521 ms | 463 ms | 456 ms | 450 ms | 505 ms | 461 ms |
| XML | 767 ms | 673 ms | 723 ms | 645 ms | 777 ms | 681 ms |
| YAML | 839 ms | 834 ms | 800 ms | 795 ms | 873 ms | 852 ms |
| TOML | 808 ms | 771 ms | 740 ms | 723 ms | 802 ms | 774 ms |
| Binary records | 453 ms | 177 ms | 350 ms | 149 ms | 431 ms | 175 ms |
| SQLite | 265 ms | 275 ms | 261 ms | 274 ms | 932 ms | 898 ms |
| Nested, JSON | 122 ms | 98 ms | 111 ms | 89 ms | 137 ms | 113 ms |
| Nested, INI | 122 ms | 128 ms | 112 ms | 119 ms | 122 ms | 125 ms |
| Nested, XML | 143 ms | 143 ms | 135 ms | 137 ms | 143 ms | 143 ms |
| Nested, YAML | 160 ms | 178 ms | 152 ms | 168 ms | 166 ms | 178 ms |
| Nested, TOML | 139 ms | 156 ms | 129 ms | 147 ms | 143 ms | 157 ms |

The CSV value in GDScript varied between 188 and 279 ms from round to round.

### Memory

Highest memory use while reading, above an empty start of the engine.

| Case | C++ 0.3.2 | C++ 0.3.3 | GDScript 0.3.2 | GDScript 0.3.3 | C# 0.3.2 | C# 0.3.3 |
|---|---|---|---|---|---|---|
| JSON | 151 MiB | 150 MiB | 151 MiB | 151 MiB | 169 MiB | 169 MiB |
| CSV | 196 MiB | 195 MiB | 195 MiB | 195 MiB | 214 MiB | 214 MiB |
| INI | 151 MiB | 208 MiB | 151 MiB | 207 MiB | 170 MiB | 226 MiB |
| XML | 196 MiB | 195 MiB | 196 MiB | 195 MiB | 214 MiB | 214 MiB |
| YAML | 151 MiB | 222 MiB | 151 MiB | 222 MiB | 169 MiB | 240 MiB |
| TOML | 151 MiB | 223 MiB | 151 MiB | 223 MiB | 169 MiB | 241 MiB |
| Binary records | 151 MiB | 150 MiB | 151 MiB | 150 MiB | 206 MiB | 169 MiB |
| SQLite | 154 MiB | 153 MiB | 154 MiB | 153 MiB | 172 MiB | 172 MiB |
| Table, JSON | 57 MiB | 4 MiB | 58 MiB | 5 MiB | 75 MiB | 21 MiB |
| Table, CSV | 57 MiB | 4 MiB | 58 MiB | 4 MiB | 76 MiB | 22 MiB |

- A JSON or CSV file in a `DataTable` needs about 50 MiB less than in 0.3.2.
- Reading INI, YAML and TOML needs 56 to 72 MiB more than in 0.3.2.

### How it was measured

The time covers opening the file and reading all records into an `Array` of `Dictionary`. Median of 5 rounds, the three versions in turn, on Windows 11 with an AMD Ryzen 9 9900X and 64 GB RAM. Memory is the mean of 2 runs, one process per case. Godot 4.8 stable and Truely 0.3.2 are the published .NET editors; 0.3.3 is a local release editor build (.NET) of the branch of #918. All run with `--headless`; all three languages ran in the same editor. A record has 9 fields; the files are 9 to 25 MB.

- **Truely:** the reader of each format (`CSVReader`, `INIReader`, ...), called with `read_records()`. SQLite uses `SQLiteDatabase.query()`.
- **Godot:** `JSON`, `FileAccess.get_csv_line()`, `ConfigFile`, `XMLParser` and the `FileAccess.get_*()` calls. Except for JSON, a loop in the measured language builds the dictionaries, and that loop is part of the time. Godot has no class for YAML, TOML and SQLite.
- **Binary records:** Godot and 0.3.3 read the same file with fixed-size records. 0.3.2 reads its own `.gdtable` format with `DataTableReader`.
- **C#:** the typed classes (`CsvReader`, `JsonReader`, ...) with `Godot.Collections`, in an optimized assembly. .NET's own classes such as `System.Text.Json` were not measured.
- **C++:** a GDExtension built with godot-cpp in release mode. Code in an engine module calls the classes directly and was not measured.
- **Types:** CSV and XML give text in all versions. INI gives text in 0.3.3 and typed values in Godot and 0.3.2.

← [Version 0.3.2](Whats-New-0.3.2) · [Planned: Version 0.4.0](Planned-Version-0.4.0) →

# What's New in Truely 0.3.3

*2026-12-18 · Godot 4.8 stable · commit [`b2aae146fc`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/commit/b2aae146fc) · [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.3-godot4.8)*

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
7\. [Measurements](#measurements)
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

- The new readers are slower than those of 0.3.2, most of all for XML, INI and YAML. The numbers are under [Measurements](#measurements).
- The docks show files up to 4 MiB. To raise that, raise both project settings `data_files/docks/max_file_size_mb` and `filesystem/data_tables/document_limit_mb`.
- A `.gd` file with 100,000 lines still takes minutes to open.
- Background loading of large data files moved to [0.4.0](Planned-Version-0.4.0#load-and-save-large-data-files-in-the-background).

## Changelog

**74 issues** were closed with **19 pull requests** for this release. Full range: [truely-0.3.2-godot4.8-rc3...truely-0.3.3-godot4.8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/compare/truely-0.3.2-godot4.8-rc3...truely-0.3.3-godot4.8).

## Downloads

Files are listed in the [Release post](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases/tag/truely-0.3.3-godot4.8); file names are explained on the [Releases](Releases) page.

## Bug reports

Report bugs on the [issues page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues).

## Measurements

Windows 11, editor build with Mono. Text of 100,000 lines from PR [#909](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/909), medians; JSON file of 100,000 records (about 16 MB) from [JSON](JSON#measurements), median of 3 runs.

| Step | Expected | Before | Measured |
|---|---|---|---|
| Extra start time with the text open | about 2 s | 15.1 s | 1.7 s |
| Set the text | about 0.5 s | 4501 ms | 716 ms |
| Change the font size | below 0.5 s | 3964 ms | 279 ms |
| JSON file into a table, row by row | 78.5 ms | 78.5 ms | 393 to 415 ms |

### Reading data files

Time to read a file with 100,000 records, shorter is better. – means Godot has no class for the format.

> [!NOTE]
> These are the first numbers of the new readers. We plan to optimize the readers and writers considerably in the next versions, with 0.4.0 as the target: [#913](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/913).

#### C++ Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3 |
|---|---|---|---|
| JSON, `JSON::parse_string()` | 456 ms | 486 ms | 472 ms |
| JSON, `JSONReader` | – | 159 ms | 296 ms |
| CSV | 950 ms | 188 ms | 214 ms |
| INI | 955 ms | 205 ms | 584 ms |
| XML | 408 ms | 196 ms | 773 ms |
| YAML | – | 187 ms | 446 ms |
| TOML | – | 194 ms | 269 ms |
| Binary records | 583 ms | 145 ms | 141 ms |
| SQLite | – | 171 ms | 171 ms |

#### GDScript Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3 |
|---|---|---|---|
| JSON, `JSON.parse_string()` | 436 ms | 467 ms | 470 ms |
| JSON, `JSONReader` | – | 157 ms | 298 ms |
| CSV | 999 ms | 187 ms | 213 ms |
| INI | 991 ms | 207 ms | 580 ms |
| XML | 751 ms | 197 ms | 760 ms |
| YAML | – | 185 ms | 433 ms |
| TOML | – | 192 ms | 270 ms |
| Binary records | 602 ms | 143 ms | 140 ms |
| SQLite | – | 167 ms | 172 ms |

#### C# Measurements

| Format | Godot 4.8 | Truely 0.3.2 | Truely 0.3.3 |
|---|---|---|---|
| JSON, `Json.ParseString()` | 562 ms | 586 ms | 591 ms |
| JSON, `JsonReader` | – | 158 ms | 297 ms |
| CSV | 1873 ms | 189 ms | 214 ms |
| INI | 1623 ms | 205 ms | 582 ms |
| XML | 1495 ms | 201 ms | 801 ms |
| YAML | – | 184 ms | 438 ms |
| TOML | – | 194 ms | 270 ms |
| Binary records | 1169 ms | 197 ms | 141 ms |
| SQLite | – | 171 ms | 175 ms |

#### What the numbers show

- The Truely readers take about the same time in all three languages, because one call reads all records.
- Godot's own classes need one call per line, node or value. In C# each call costs more, so CSV, INI, XML and binary records take longer there.
- `XMLReader` of 0.3.3 is as fast as a GDScript loop over `XMLParser`, but takes 1.9 times as long as the same loop in C++.
- The readers of 0.3.3 are new and slower than those of 0.3.2: in GDScript 3.9 times for XML, 2.8 for INI, 2.3 for YAML, 1.9 for JSON, 1.4 for TOML and 1.1 for CSV. Binary records and SQLite are equal.

#### How it was measured

The time covers opening the file and reading all records into an `Array` of `Dictionary`. Median of 7 rounds, the three versions in turn, on Windows 11 with an AMD Ryzen 9 9900X. The builds are the published .NET editors (Godot 4.8 stable, Truely 0.3.2 and 0.3.3), run with `--headless`; all three languages ran in the same editor. A record has 9 fields; the files are 9 to 25 MB.

- **Truely:** the reader of each format (`CSVReader`, `INIReader`, ...), called with `read_records()`. SQLite uses `SQLiteDatabase.query()`.
- **Godot:** `JSON`, `FileAccess.get_csv_line()`, `ConfigFile`, `XMLParser` and the `FileAccess.get_*()` calls. Except for JSON, a loop in the measured language builds the dictionaries, and that loop is part of the time. Godot has no class for YAML, TOML and SQLite.
- **Binary records:** Godot and 0.3.3 read the same file with fixed-size records. 0.3.2 reads its own `.gdtable` format with `DataTableReader`.
- **C#:** the typed classes (`CsvReader`, `JsonReader`, ...) with `Godot.Collections`, in an optimized assembly. .NET's own classes such as `System.Text.Json` were not measured.
- **C++:** a GDExtension built with godot-cpp in release mode. Code in an engine module calls the classes directly and was not measured.
- **Types:** CSV and XML give text in all versions. INI gives text in 0.3.3 and typed values in Godot and 0.3.2.

← [Version 0.3.2](Whats-New-0.3.2) · [Planned: Version 0.4.0](Planned-Version-0.4.0) →

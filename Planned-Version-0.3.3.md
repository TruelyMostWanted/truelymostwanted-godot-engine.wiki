# Planned: Version 0.3.3

![Banner of Truely 0.3.3](images/Whats-New/planned/banner-0.3.3.png)

*Planned for 0.3.3: the data file formats and their docks, built again from a clean start. Each building block below has a concept issue with its decisions; plans can change.*

After [Version 0.3.2](Whats-New-0.3.2) · next: [Version 0.4.0](Planned-Version-0.4.0)

<!-- toc -->
**Contents**

1\. [The idea](#the-idea)<br>
2\. [Rules for every block](#rules-for-every-block)<br>
&emsp;2.1\. [The calls of every format](#the-calls-of-every-format)<br>
3\. [`DataLayout`](#datalayout)<br>
4\. [The five targets](#the-five-targets)<br>
5\. [Formats](#formats)<br>
6\. [Editor: Serialize As and Deserialize From](#editor-serialize-as-and-deserialize-from)<br>
7\. [Editor: View Mode and Edit Mode](#editor-view-mode-and-edit-mode)<br>
8\. [Editor: Tables dock](#editor-tables-dock)<br>
9\. [Editor: Tree dock](#editor-tree-dock)<br>
10\. [Editor: SQLite Database dock](#editor-sqlite-database-dock)<br>
11\. [Editor: Project Settings](#editor-project-settings)<br>
12\. [The Inspector](#the-inspector)<br>
13\. [What goes away](#what-goes-away)<br>
14\. [Platforms](#platforms)<br>
15\. [Review](#review)
<!-- /toc -->

## The idea

Until 0.3.2 one serializer, one options class and one dock served all data formats, and files carried a `$type` marker so that shared code could decide what to build. 0.3.3 treats the engine as if it had none of these formats yet and builds them as separate blocks.

- Feature: [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

```mermaid
flowchart TD
    subgraph Formats[One module per format]
        J[json] --- C[csv] --- I[ini] --- X[xml] --- Y[yaml] --- T[toml] --- B[binary layout] --- S[sqlite]
    end
    H[Shared helpers in core: DataMapper, DataLayout, DataResult] --> Formats
    N[NodeRecords, next to the scene tree] --> H
    Formats -->|each registers an EditorDataFormat| R[EditorDataFormats: the list of formats]
    R --> D[Docks: Tables, Tree]
    R --> M[Menus: Serialize As, Deserialize From]
    S --> Q[SQLite Database dock]
```

## Rules for every block

- **A file is plain content.** JSON, CSV, INI, XML, YAML and TOML are text; a binary layout file is bytes. A file never stores the type of its content: no `$type`, no type header, no schema block.
- **The caller names the type.** Reading a file gives plain values. Whoever wants objects says which class, or hands over a `DataLayout`.
- **One format, one module.** Every format has its own classes, API and resource. A format never depends on another format; shared parts are small helpers a format uses.
- **One job per class.** Reading, writing, serializing and options are separate classes.
- **One shared first step.** `DataMapper` turns objects, arrays and dictionaries into plain values and back; `NodeRecords` does the same for the nodes of a scene. Every format starts from plain values.
- **Docks and menus do not know formats.** In the editor each module registers one `EditorDataFormat`: its name and file endings, whether it nests, how to write and read a file, which tables and which tree a file has, and how to change one value in the text. Docks and menus ask the list of registered formats.
- **Settings on three levels.** Project Settings apply to a call without options, an options object sets one call, a converter sets one class. Reading an enum, a color or a name never depends on them. See [Settings](Planned-0.3.3-Values-And-Rules#settings-three-levels).
- **Names when I want them.** JSON, YAML, TOML, XML and INI take a name for the list they write, XML also for its entries. Without a name, JSON is just the list: `[ ... ]`; with `Items` it is `{ "Items": [ ... ] }`. See [Names in the file](Planned-0.3.3-Values-And-Rules#names-in-the-file).
- **A module can be switched off.** The engine builds without any one format; its classes and its menu entries are then gone, nothing else changes.
- **One source of truth.** A file is edited either as text or in a dock, never both at once.

The class set is the same in each format; JSON is the model.

| Class | Job |
|---|---|
| `JSON` | Godot's resource for a `.json` file. It goes back to the state of Godot: 0.3.2 had put it on a shared base class with its own `serialize()`; that is removed. |
| `JSONReader` | Text to plain values (dictionaries, arrays, numbers, text). Reads record by record. Whole numbers stay whole numbers. |
| `JSONWriter` | Plain values to text, record by record. |
| `JSONSerializer` | Any value to text, through `DataMapper` and the writer. Static calls only. |
| `JSONDeserializer` | Text to objects of the type the caller names. Static calls only. |
| `JSONOptions` | Settings for reading and writing, passed as the last argument of every call. |
| `JSONFormatter` (optional) | Pretty-print or minify existing text. |
| `JSONEdit` (optional) | Text control with highlighting and error marks while typing. |

The docks and the plain values of 0.3.3 always come from the `Reader`, never from the resource. In C# the classes are `JsonSerializer`, `CsvSerializer`, `IniSerializer` and so on, by Godot's naming rule. The binary classes are named `BinaryRecordReader`, `BinaryRecordWriter`, ... because `BinaryReader` and `BinaryWriter` exist in .NET.

### The calls of every format

`serialize()` takes anything: one object, an array, a dictionary or a single value. The way back needs the type, because the file does not hold it. A typed array, a typed dictionary or an existing object already knows its type, so it is filled in place.

| Serializer | Deserializer |
|---|---|
| `serialize(value) -> String` | `deserialize(text, type) -> Variant` |
| `serialize_to_file(path, value) -> Error` | `deserialize_from_file(path, type) -> Variant` |
| `serialize_tables(value) -> Dictionary` (flat formats) | `deserialize_into(text, target) -> Error` |
| `try_serialize(value) -> DataResult` | `deserialize_from_file_into(path, target) -> Error` |
| `try_serialize_to_file(path, value) -> DataResult` | `deserialize_tables_into(tables, target) -> Error` (flat formats) |
| `request_serialize_to_file(path, value) -> LoadRequest` | `try_deserialize(text, type) -> DataResult` |
| | `try_deserialize_into(text, target) -> DataResult` |
| | `try_deserialize_from_file_into(path, target) -> DataResult` |
| | `request_deserialize_from_file_into(path, target) -> LoadRequest` |

Every call takes an options object as an optional last argument. The binary serializer returns bytes instead of text and takes a `BinaryLayout`. SQLite takes a database and a table name instead of a path (`serialize_to_table`, `deserialize_table_into`).

```gdscript
var text := JSONSerializer.serialize(items.entries)

var entries: Array[Item] = []
JSONDeserializer.deserialize_into(text, entries)            # the typed array carries the type
var item: Item = JSONDeserializer.deserialize(one_text, Item)  # one object: the type is an argument
```

```csharp
string text = JsonSerializer.Serialize(items.Entries);
var entries = JsonDeserializer.Deserialize<Godot.Collections.Array<Item>>(text);
Item item = JsonDeserializer.Deserialize<Item>(oneText);
```

The `try_` forms never print an error. They return a `DataResult`, one class for all formats: the value, the error, its message, line, column and variable, and the warnings.

```gdscript
var result := JSONDeserializer.try_deserialize(text, Item)
if result.is_ok():
	var item: Item = result.get_value()
else:
	print(result.get_error_message(), " at line ", result.get_error_line())
```

```csharp
if (JsonDeserializer.TryDeserialize(text, out Item item, out DataResult result))
{
	GD.Print(item.DisplayName);
}
```

- Concept: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811)

## `DataLayout`

A small resource that describes one record: the names of its variables (columns) and their types (`Variant.Type`). It is a helper, never a requirement.

- The docks use it to offer the right cell editor (number field, checkbox, color).
- A deserializer uses it to turn text (`"3"`) into a typed value (`3`) for CSV, INI and XML.
- It is created from a class, from a typed array, from one record or from a SQLite table.
- A column can also say that its value is an enum (with its names), a color, a resource path or a node path, so the docks offer the right editor.
- Saved as a file it is a record set like any other, in the format of its data file: `[{ "name": "id", "type": "string" }, ...]`. The module of that format writes it, so no format needs another one. `BinaryLayout` is its own resource and is saved as `.tres`.
- **Serialize As** writes it next to the data on request: `statistics.json` and `statistics_data_layout.json`. The dialog has two checkboxes, **Data** and **DataLayout**, so each can be exported alone.

- Concept: [#812](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/812)

## The five targets

Five things of a game go into a data file and come back. Each has its own page with the classes, the calls, the result in all eight formats and its requirements.

| | Target | Example | Shape in the file |
|---|---|---|---|
| 1 | [Array of records](Planned-0.3.3-Target-Array-Of-Records) | `Array[Item]`: ten variables of different kinds | one table |
| 2 | [Array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) | `Array[Quest]` with a reward and a list of objectives | nested, or one table per list |
| 3 | [Dictionary](Planned-0.3.3-Target-Dictionary) | `Dictionary[StringName, int]`, `Dictionary[StringName, EnemyStats]` | key/value list, or records with a key |
| 4 | [One resource](Planned-0.3.3-Target-Resource) | `PlayerProfile` | one record |
| 5 | [Node and node tree](Planned-0.3.3-Target-Node) | spawners and chests of a level | one record per node: `node_path`, `type`, `script`, variables |

```mermaid
flowchart LR
    T1[Array of records] --> V
    T2[Array of nested objects] --> V
    T3[Dictionary] --> V
    T4[One resource] --> V
    T5[Node, node tree] --> V
    V[Plain values<br>DataMapper] --> J[JSON] & Y[YAML] & T[TOML] & X[XML] & I[INI]
    V --> C[CSV] & B[Binary layout] & S[SQLite]
```

How a value of each kind is written, what a flat format does with nested objects, how a file is read back and how a class brings its own rules: [Values and rules](Planned-0.3.3-Values-And-Rules). How large files stream, what runs off the main thread and why the readers are our own: [Performance and libraries](Planned-0.3.3-Performance-And-Libraries).

- Concepts: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826) (values and nesting), [#827](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/827) (streaming, requests, libraries)

## Formats

Five formats nest, three are flat. XML and INI nest objects but write a list of simple values as one text. Each is its own module with the class set above.

| Format | Kind | What is special | Concept |
|---|---|---|---|
| JSON | nests | Whole numbers stay whole numbers. The `JSON` resource goes back to Godot's state; the new classes stand next to it. | [#813](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/813) |
| YAML | nests | Block style. No tags, anchors or several documents are written. Optional module. | [#817](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/817) |
| TOML | nests | A file is a table at the top, so a list is written under a name. Optional module. | [#818](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/818) |
| XML | nests | A record is a `record` element, its values are attributes, nested values are child elements. | [#816](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/816) |
| INI | nests | In a list, one record is one section; one record alone is keys without a section. Nested objects are section paths (`[0/reward]`); a value with parts is keys (`grid_size.x`). | [#815](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/815) |
| CSV | flat | The first line holds the column names; all values are text. | [#814](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/814) |
| Binary layout | flat | Records of a fixed size; the layout lives outside of the file; any record is read directly. | [#819](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/819) |
| SQLite | flat | The one file that knows its columns. Tables from a `DataLayout` or a class, rows from any of the five targets, rows back as objects. | [#820](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/820) |

One item of target 1 in three of them, to show the difference:

```json
{ "id": "iron_sword", "price": 120, "grid_size": { "x": 1, "y": 3 }, "tags": ["melee", "metal"] }
```

```ini
[0]
id=iron_sword
price=120
grid_size.x=1
grid_size.y=3
tags=melee,metal
```

```csv
id,price,grid_size.x,grid_size.y,tags
iron_sword,120,1,3,"melee,metal"
```

## Editor: Serialize As and Deserialize From

Every target has the same entries where it lives in the editor. The formats are always listed in this order: JSON, YAML, TOML, XML, INI, CSV, Binary Layout.

| Target | Where | Entries |
|---|---|---|
| Array, dictionary (typed or untyped) | right-click the property in the Inspector | Serialize As, Deserialize From..., Save In SQLite Database |
| Resource | the resource menu at the top of the Inspector dock; right-click the resource file in the FileSystem dock; right-click a property that holds a resource | Serialize As, Deserialize From..., Save In SQLite Database |
| Node, node tree | right-click the node in the Scene dock | Serialize As, Deserialize From..., Save In SQLite Database |

- **Serialize As > format:** always the same dialog. It asks for the path and the name (JSON, YAML, TOML, XML, INI; XML also the entry name, when the source is a list), lists every file it will write (one, or several for a flat format with inner tables), and has two checkboxes, **Data** and **DataLayout** (both ticked at first, remembered per project). Ticking only one exports the data or the layout alone. **Settings...** opens the options of this format for this export, filled with the project values; it has **Reset to Project Settings** and never changes the Project Settings. CSV and binary layout have no name field; binary layout has a picker for its `BinaryLayout`. Nodes get the node and variable picker on top.
- **Deserialize From...:** pick a file. One preview for every target shows what will arrive and what does not fit; a value that does not fit blocks the button. When the file holds several named lists, a **List** picker chooses one. An array or dictionary is replaced; **Append** is the other choice. For a dictionary, Append keeps the existing keys and the value of the file wins on the same key. The change is one undo step.
- **Save In SQLite Database > Create New Table:** the New Table dialog of the SQLite Database dock, filled from the entries: pick or create a database, enter the table name, pick the key column, adjust the columns, create and insert.
- **Save In SQLite Database > Insert Into Table:** lists all tables of the database; those without a column for every variable are greyed, with the missing columns. A row whose key exists is skipped and reported, or replaced (a choice in the dialog). All rows are written in one transaction.
- After writing, the file is selected in the FileSystem dock. No button opens a dock; double-clicking a data file shows it in its dock.

```mermaid
sequenceDiagram
    participant U as Me
    participant E as Editor menu
    participant M as DataMapper or NodeRecords
    participant S as Serializer of the format
    U->>E: right-click > Serialize As > CSV
    E->>M: to plain values (array, dictionary, resource or nodes)
    M-->>E: records
    E->>U: dialog: path, files it will write, checkboxes Data and DataLayout
    U->>E: Save
    E->>S: serialize_to_file(path, records)
    S-->>E: done, or error with the variable name
    E->>U: the files are selected in the FileSystem dock
```

![The right-click menu of a typed array](images/Planned-0.3.3/array-menu.png)

The dialog is the same for every target and format.

![The Serialize As dialog](images/Planned-0.3.3/serialize-dialog.png)

**Settings...** shows the options of the format for this export. Where the values end up:

| Where | What | Shared with the team |
|---|---|---|
| the data file | nothing; a file holds values only | |
| the editor's memory of the project (`.godot/`) | the last settings per format, and per file the ones it was written with, so **Deserialize From...** starts with them | no |
| an options file, for example `items_xml_options.tres` | the settings as a resource, through **Save As...** in the popup; code loads it and passes it to a call | yes |
| Project Settings (`project.godot`) | what a call without options uses; changed only in the Project Settings | yes |

The first row of the popup is **Use Project Defaults**, ticked by default. Ticked: all fields are greyed out and show the current Project Settings `data_files/mapping/*` and `data_files/<format>/*`. Unticked: the fields are editable, and the values are remembered per file and per format through `EditorSettings.set_project_metadata()` (in `.godot/`, not versioned) and prefilled next time; the lookup is per file, then per format, then Project Settings. To share settings with the team, use **Save As...** in the popup: it writes an options resource (`.tres`).

![The settings of one export](images/Planned-0.3.3/serialize-settings-popup.png)

A binary layout has no name, but needs its layout.

![Serialize As for a binary layout](images/Planned-0.3.3/serialize-dialog-binary.png)

A flat format that needs more than one file shows all of them before it writes.

![The dialog lists the files a flat format writes](images/Planned-0.3.3/nested-files-dialog.png)

A resource has the same entries in the resource menu of the Inspector dock, and the same preview before anything changes.

![Serialize As on a resource, and the report after Deserialize From](images/Planned-0.3.3/resource-menu.png)

A node adds a picker for node classes and variables on top of the same dialog. Reading back shows which rows find their node.

![Serialize As for the nodes of a scene](images/Planned-0.3.3/node-serialize-dialog.png)

![The Deserialize From preview for nodes](images/Planned-0.3.3/node-deserialize-preview.png)

**Deserialize From...** shows what will arrive before anything changes.

![The Deserialize From preview](images/Planned-0.3.3/deserialize-preview.png)

![Create New Table dialog](images/Planned-0.3.3/array-create-table.png)

![Insert Into Table dialog](images/Planned-0.3.3/insert-into-table.png)

- Concept: [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821)

## Editor: View Mode and Edit Mode

The Tables dock and the Tree dock share one switch. The mode belongs to the file, so both docks always agree.

- **View Mode** (default): the file is edited as text in the script editor. The dock shows the same content and cannot change it.
- **Edit Mode:** the file is locked in the script editor. The dock is the editor, and the text follows every change.
- **One document per file.** Text editor and docks show the same unsaved state and share one undo history. Ctrl+Z undoes the last change wherever the focus is; Ctrl+S and Save All save the file wherever the focus is.
- **Closing the text tab without saving** throws away the changes of the dock too, after the usual question. The dock then shows the file as it is on disk.
- **Large files** that the script editor does not open as text start in Edit Mode; the switch is disabled with a note.
- **A new editor session** starts every file in View Mode. A locked text tab says why it is locked and has the switch next to the note.

![The script editor and a dock in both modes](images/Planned-0.3.3/modes.png)

- Concept: [#822](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/822)

## Editor: Tables dock

Shows every JSON, CSV, INI, XML, YAML, TOML or binary layout file that holds a table, meaning a list of records. Two lists on the left, **Files** and **Tables**; the table view on the right.

![Tables dock in Edit Mode](images/Planned-0.3.3/tables-dock-edit.png)

In View Mode the table follows the text; sorting, filtering, searching and copying still work.

![Tables dock in View Mode](images/Planned-0.3.3/tables-dock-view.png)

- Concept: [#823](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/823)

## Editor: Tree dock

Shows JSON, INI, XML, YAML and TOML files with a nested structure. CSV has no nesting and stays in the Tables dock. Two lists on the left, **Files** and **Nodes**; the attributes (variables) of the selected node as a table on the right.

![Tree dock in Edit Mode](images/Planned-0.3.3/tree-dock-edit.png)

![Tree dock in View Mode](images/Planned-0.3.3/tree-dock-view.png)

- Concept: [#824](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/824)

## Editor: SQLite Database dock

For SQLite files only. Double-clicking a database in the FileSystem dock, or creating one, shows it in the dock, with or without tables. Two lists on the left, **Databases** and **Tables**; three tabs on the right.

The **Rows** tab edits the content of a table.

![SQLite Database dock, Rows tab](images/Planned-0.3.3/sqlite-dock-rows.png)

A new database offers to create its first table.

![An empty database in the dock](images/Planned-0.3.3/sqlite-dock-empty.png)

![New Table dialog](images/Planned-0.3.3/sqlite-new-table.png)

The **Columns** tab changes the structure of a table.

![SQLite Database dock, Columns tab](images/Planned-0.3.3/sqlite-dock-columns.png)

A change that rebuilds the table says what it costs, and unsaved rows are settled first.

![The rebuild warning and the question about unsaved rows](images/Planned-0.3.3/sqlite-prompts.png)

The **Query** tab runs SQL statements and shows the result.

![SQLite Database dock, Query tab](images/Planned-0.3.3/sqlite-dock-query.png)

- Concept: [#825](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/825)

## Editor: Project Settings

What a call without options uses sits in one section, **Data Files**: the shared mapping settings first, then one group per format.

![Project Settings, section Data Files](images/Planned-0.3.3/project-settings.png)

- Concept: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811)

## The Inspector

A selected data file shows a read-only preview in the Inspector: format, size, number of records, the first records. It has no buttons. Editing happens as text or in a dock.

![The read-only preview of a data file in the Inspector](images/Planned-0.3.3/inspector-data-preview.png)

## What goes away

0.3.3 has no aliases for what 0.3.2 had. Godot's own `ConfigFile` and `XMLParser` stay untouched; `JSON` goes back to Godot's state.

| 0.3.2 | 0.3.3 |
|---|---|
| `TextDataFile`, the shared base of all text resources | removed; each format has its own resource |
| `ResourceTextSerializer`, `SerializerOptions`, `JSON.serialize()` / `deserialize()` | the `Serializer`, `Deserializer` and `Options` of each format |
| `$type`, `$script`, `$format_version` in files | no longer written; in files of 0.3.2 the three entries are ignored on reading |
| `DataTableSchema`, its columns and validation | `DataLayout` |
| `RecordReader`, `RecordWriter` and the readers of the formats | move into the modules as the `Reader` and `Writer` classes, with their fast paths |
| The table codec list that formats register with | `EditorDataFormat` |
| `DataTable` | stays as the table type of the engine (localization catalogs, pack lists, the Subtitles dock use it); it no longer loads or saves data files itself |
| `DataTableLoadTask`, the worker loading of today | the `request_` calls |
| `CFG` class | removed; a file without sections is an INI file |
| `DataEdit` | `JSONEdit` and the edit control of each format |
| C# `LoadList<T>` / `SaveList<T>` and the row generator | `Deserialize<T>` / `Serialize`; plain C# classes that are not Godot objects keep working |
| Data Table dock, Data Tree dock and their shortcuts | Tables dock, Tree dock, SQLite Database dock |
| Project Settings `filesystem/resources/text_formats/*` and `filesystem/data/schema_files` | `data_files/...`; layout files are found next to their data file |

Editor entries:

| 0.3.2 | 0.3.3 |
|---|---|
| Inspector property menu: Create Table, Create Data File | Save In SQLite Database > Create New Table; Serialize As |
| Inspector dock menu: Export Data As..., Import Data From... | Serialize As, Deserialize From... |
| Scene dock: Create Node Table..., Apply Node Table... | Serialize As, Deserialize From... |
| Open in Data Table Dock, Open in Data Tree Dock, Show this container in the Data Table dock | removed; double-click a file or a row |
| Inspector: Generate from Resource... | removed; a `DataLayout` is created in the Tables dock or by Serialize As |

The rules for text formats in `truely/CONVENTIONS.md` and `truely/ARCHITECTURE.md` are rewritten with the first code issue.

## Platforms

| Platform | What differs |
|---|---|
| Windows, Linux, macOS, Android, iOS | nothing; a game writes to `user://` |
| Web export | no threads: requests work in slices on the main thread. Files only in `user://` and the pack. SQLite as in 0.3.2. |
| Exported game, all platforms | `res://` is read-only: reading works, writing returns an error |

## Review

Four independent reviews checked this plan before it was published: formats and round trip, API and architecture, editor and mock-ups, requirements and consistency. They found 18 blocking and about 86 major points. The blocking points and the majors that change a rule are worked into these pages and into the concept issues. A second round of three reviews checked the names, the settings, the dialogs and the agreement between these pages and the issue texts (7 blocking, 42 major points); they are worked in as well.

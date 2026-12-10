# Planned: Version 0.3.3

*Planned for 0.3.3: the data file formats and their docks, built again from a clean start. Each building block below has a concept issue with the open decisions; plans can change.*

After [Version 0.3.2](Whats-New-0.3.2) · next: [Version 0.4.0](Planned-Version-0.4.0)

<!-- toc -->
**Contents**

1\. [The idea](#the-idea)<br>
2\. [Rules for every block](#rules-for-every-block)<br>
3\. [`DataLayout`](#datalayout)<br>
4\. [Formats](#formats)<br>
&emsp;4.1\. [JSON](#json)<br>
&emsp;4.2\. [CSV](#csv)<br>
&emsp;4.3\. [INI](#ini)<br>
&emsp;4.4\. [XML](#xml)<br>
&emsp;4.5\. [YAML](#yaml)<br>
&emsp;4.6\. [TOML](#toml)<br>
&emsp;4.7\. [Binary layout](#binary-layout)<br>
&emsp;4.8\. [SQLite](#sqlite)<br>
5\. [Editor: typed arrays in the Inspector](#editor-typed-arrays-in-the-inspector)<br>
6\. [Editor: View Mode and Edit Mode](#editor-view-mode-and-edit-mode)<br>
7\. [Editor: Tables dock](#editor-tables-dock)<br>
8\. [Editor: Tree dock](#editor-tree-dock)<br>
9\. [Editor: SQLite Database dock](#editor-sqlite-database-dock)<br>
10\. [What goes away](#what-goes-away)
<!-- /toc -->

## The idea

Until 0.3.2 one serializer, one options class and one dock served all data formats, and files carried a `$type` marker so that shared code could decide what to build. 0.3.3 treats the engine as if it had none of these formats yet and builds them as separate blocks.

- Feature: [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

```mermaid
flowchart TD
    subgraph Formats[One module per format]
        J[json] --- C[csv] --- I[ini] --- X[xml] --- Y[yaml] --- T[toml] --- B[binary layout] --- S[sqlite]
    end
    H[Shared helpers: DataLayout, object to plain values] --> Formats
    Formats -->|register: tables, tree, text patches| D[Docks: Tables, Tree]
    S --> Q[SQLite Database dock]
    Formats --> M[Inspector menu: Serialize As, Save In SQLite Database]
```

## Rules for every block

- **A file is plain content.** JSON, CSV, INI, XML, YAML and TOML are text; a binary layout file is bytes. A file never stores the type of its content: no `$type`, no type header, no schema block.
- **The caller names the type.** Reading a file gives plain values. Whoever wants objects says which class, or hands over a `DataLayout`.
- **One format, one module.** Every format has its own classes, API and resource. A format never depends on another format; shared parts are small helpers a format uses.
- **One job per class.** Reading, writing, serializing and options are separate classes.
- **Docks do not know formats.** A module registers what its format can do (list tables, give a tree, change a value in the text); the docks ask for that.
- **One source of truth.** A file is edited either as text or in a dock, never both at once.

The class set is the same in each format; JSON is the model.

| Class | Job |
|---|---|
| `JSON` | The resource: the text of the file and its plain values. |
| `JSONReader` | Text to plain values (dictionaries, arrays, numbers, text). Can read record by record. |
| `JSONWriter` | Plain values to text. |
| `JSONSerializer` | Objects or a typed array to text, through the writer. |
| `JSONDeserializer` | Text to objects of the class the caller names. |
| `JSONOptions` | Settings for reading and writing. |
| `JSONFormatter` (optional) | Pretty-print or minify existing text. |
| `JSONEdit` (optional) | Text control with highlighting and error marks while typing. |

```gdscript
var text := JSONSerializer.serialize(statistics.entries)
var entries: Array[Statistic] = JSONDeserializer.deserialize_array(text, Statistic)
```

- Concept: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811)

## `DataLayout`

A small resource that describes one record: the names of its variables (columns) and their types (`Variant.Type`). It is a helper, never a requirement.

- The docks use it to offer the right cell editor (number field, checkbox, color).
- A deserializer uses it to turn text (`"3"`) into a typed value (`3`) for CSV, INI and XML.
- It is created from a class, from a typed array, from one record or from a SQLite table.
- Saved as a file it is a record set like any other: `[{ "name": "id", "type": "String" }, ...]`.

- Concept: [#812](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/812)

## Formats

A typed array becomes the plain record set of the format, nothing around it. The example in every format: two `Statistic` entries.

### JSON

Arrays and objects are native. Whole numbers stay whole numbers. Godot's `JSON` class stays as it is; the new classes are added next to it.

```json
[
	{ "id": "kills", "value": 3 },
	{ "id": "deaths", "value": 1 }
]
```

- Concept: [#813](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/813)

### CSV

One record per line, one value per column, all text. Tables only; a nested object is flattened into columns (`position/x`).

```csv
id,value
kills,3
deaths,1
```

- Concept: [#814](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/814)

### INI

One object is one section. A nested object is a section path (`[player/position]`), a list is a group of numbered sections. Values are plain text.

```ini
[0]
id=kills
value=3

[1]
id=deaths
value=1
```

- Concept: [#815](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/815)

### XML

A record is an element, its values are attributes; nested objects and lists are child elements. The top element takes the name of the array property.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<entries>
	<item id="kills" value="3"/>
	<item id="deaths" value="1"/>
</entries>
```

- Concept: [#816](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/816)

### YAML

Native nesting and lists, block style. No tags, anchors or several documents are written. Optional module.

```yaml
- id: kills
  value: 3
- id: deaths
  value: 1
```

- Concept: [#817](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/817)

### TOML

A file is always a table at the top, so an array is written under the name of its property. Optional module.

```toml
[[entries]]
id = "kills"
value = 3

[[entries]]
id = "deaths"
value = 1
```

- Concept: [#818](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/818)

### Binary layout

The only binary format: records of a fixed size, field after field. A `BinaryLayout` says which field has which type and size; it lives outside of the file. The record count is the file size divided by the record size, so no header is needed and any record can be read directly.

```text
| id (16 bytes text) | value (int32) |  -> 20 bytes per record
```

- Concept: [#819](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/819)

### SQLite

The one data file that describes itself: a database knows its columns and types. New on top of running SQL: a table from a `DataLayout`, rows from a typed array, and rows back as objects.

```gdscript
db.create_table("statistics", DataLayout.create_from_class(Statistic))
db.insert_records("statistics", statistics.entries)
var entries: Array[Statistic] = db.read_records("statistics", Statistic)
```

- Concept: [#820](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/820)

## Editor: typed arrays in the Inspector

Right-click a typed array of objects in the Inspector:

- **Serialize As > JSON / CSV / INI / XML / YAML / TOML / Binary Layout:** a file dialog asks for the path; the file gets the record set shown above.
- **Save In SQLite Database > Create New Table:** pick a database, enter the table name, check the columns, create and insert.
- **Save In SQLite Database > Insert Into Table:** pick a table whose columns match the variables of the entries; the entries are appended as rows.

![The right-click menu of a typed array](images/Planned-0.3.3/array-menu.png)

![Create New Table dialog](images/Planned-0.3.3/array-create-table.png)

- Concept: [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821)

## Editor: View Mode and Edit Mode

The Tables dock and the Tree dock share one switch. The mode belongs to the file, so both docks always agree.

- **View Mode** (default): the file is edited as text in the script editor. The dock shows the same content and cannot change it.
- **Edit Mode:** the file is locked in the script editor. The dock is the editor, and the text follows every change.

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

For SQLite files only. Selecting or creating a database opens the dock, with or without tables. Two lists on the left, **Databases** and **Tables**; three tabs on the right.

The **Rows** tab edits the content of a table.

![SQLite Database dock, Rows tab](images/Planned-0.3.3/sqlite-dock-rows.png)

A new database offers to create its first table.

![An empty database in the dock](images/Planned-0.3.3/sqlite-dock-empty.png)

![New Table dialog](images/Planned-0.3.3/sqlite-new-table.png)

The **Columns** tab changes the structure of a table.

![SQLite Database dock, Columns tab](images/Planned-0.3.3/sqlite-dock-columns.png)

The **Query** tab runs SQL statements and shows the result.

![SQLite Database dock, Query tab](images/Planned-0.3.3/sqlite-dock-query.png)

- Concept: [#825](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/825)

## What goes away

The classes of 0.3.2 that did several jobs at once are replaced, without aliases: `TextDataFile`, `ResourceTextSerializer`, `SerializerOptions`, `DataTableSchema` (replaced by `DataLayout`), the `CFG` class (a file without sections is an INI file) and the shared Data Table and Data Tree docks. Godot's own `JSON`, `ConfigFile` and `XMLParser` stay untouched.

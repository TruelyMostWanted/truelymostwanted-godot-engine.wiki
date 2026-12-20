# Data formats: tree model

> [!IMPORTANT]
> **VERSION:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#476](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/476)

Every data format of the engine (JSON, YAML, TOML, INI, XML and CSV in path form) is shown and edited in the editor as the same tree: the same node kinds, the same paths and the same edit operations. The data stays the `Variant` tree inside each format resource; the editor reads and edits it through one adapter per format (`DataTreeAdapter`, editor only). The Inspector preview of every data file shows this tree, and the Data Explorer dock (#456) builds on it.

Issues: #476 (this feature), concept #463.

<!-- toc -->
**Contents**

1\. [Node kinds](#node-kinds)<br>
2\. [Paths](#paths)<br>
3\. [Mapping per format](#mapping-per-format)<br>
&emsp;3.1\. [JSON](#json)<br>
&emsp;3.2\. [YAML](#yaml)<br>
&emsp;3.3\. [TOML](#toml)<br>
&emsp;3.4\. [INI](#ini)<br>
&emsp;3.5\. [XML](#xml)<br>
&emsp;3.6\. [CSV (path form)](#csv-path-form)<br>
4\. [Edits](#edits)<br>
5\. [Measurements](#measurements)<br>
&emsp;5.1\. [Text-preserving JSON edits (#577)](#text-preserving-json-edits-577)
<!-- /toc -->

## Node kinds

| Kind | Meaning | Examples |
|---|---|---|
| `NAMED` | Children by key | Dictionary, INI section, XML element, TOML table |
| `INDEXED` | Children by index `0` .. `n-1` | Array of containers, numbered INI sections or CSV paths, same-tag XML children, TOML array of tables |
| `VALUE` | A leaf | `int`, `String`, `Color`, an Array that holds no containers, an XML attribute, an XML element with only text |

An inline Array of scalars (`tags=["a", "b"]` in INI, `[1, 2]` in TOML) is one **value**, not a container. Only arrays that hold containers are tree nodes, except at the root: a file that is an Array (`[1, 2, 3]`) lists its items. A file that is a single scalar (`42`) shows one row.

![Data Tree dock with world.json: File tree with This, player, settings and quests; the player container as a table; JSON text in the Script editor above](images/Data-Formats-Tree-Model/data-tree-nested-json.png)

## Paths

A path is a list of segments: a key, a decimal index, or an XML name (`@attribute`, `Tag[1]`, `#text`). Its text form joins the segments with `/` and escapes, in every format, the same way `YAML.get_value()` does:

| Character in a key | Written as |
|---|---|
| `~` | `~0` |
| `/` | `~1` |

`["This", "a/b", "0"]` is `This/a~1b/0`. A leading `/` (JSON Pointer) is allowed when a path is read; empty segments are skipped.

The tree also shows each path in the syntax of the file (the tooltip of the Key column):

| Format | Path of `Test` in `{"This":{"Is":{"A":{"Test":42}}}}` |
|---|---|
| JSON | `/This/Is/A/Test` |
| YAML | `This/Is/A/Test` (the `YAML.get_value()` path) |
| TOML | `This.Is.A.Test` (keys that are not bare are quoted, array items as `unit[0]`) |
| INI | `[This/Is/A] Test` |
| XML | `This/Is/A/@Test` (attribute) or `This/Is/A/Test` (text element) |
| CSV (path form) | `This/Is/A,Test` |

## Mapping per format

### JSON

| JSON | Node |
|---|---|
| object | `NAMED` (type `Dictionary`) |
| array that holds an object or array | `INDEXED` (type `Array`) |
| array of scalars | `VALUE` |
| string, number, `true`/`false`, `null` | `VALUE` (numbers are `float`) |

Edits keep the text of the file (#577, see [Data docks](Data-Docks#edits-keep-the-text-of-the-file)); a file over 4 MiB or a result that does not read back is written again on save.

### YAML

| YAML | Node |
|---|---|
| mapping | `NAMED` |
| sequence that holds a mapping or sequence | `INDEXED` |
| scalar, sequence of scalars | `VALUE` (typed: `int`, `float`, `bool`, `String`, `null`, ...) |
| several documents (`---`) | one top-level node per document, "Document 1", "Document 2" |

Edits in the first document go through `YAML.set_value()` and `erase_value()`, whose paths are the paths above. Documents are added and removed with `add_document()` and `remove_document()`; a path into another document starts with its index (`1/name`).

### TOML

| TOML | Node |
|---|---|
| table `[server]`, inline table | `NAMED` (type `Table`) |
| array of tables `[[unit]]` | `INDEXED` (type `Array of Tables`) |
| key = value, inline array of scalars | `VALUE` |

Keys in tables are edited through `TOML.set_value()`, `erase_table()` and `erase_table_key()`; keys inside an array of tables through `data`. TOML has no null, so no value is set to null.

### INI

```ini
version=2

[player]
name="knight"

[MyItems/0]
ID=0
Name="Sword"

[MyItems/1]
ID=1
Name="Shield"

[This/Is/A]
Test=42
```

| INI | Node |
|---|---|
| keys before the first section | top-level `VALUE`s (`version`) |
| `[player]` | `NAMED` (type `Section`) |
| `[MyItems/0]`, `[MyItems/1]` | the list `MyItems` (`INDEXED`, type `List`) with the items `0` and `1` |
| `[This/Is/A]` | the containers `This` > `Is` > `A` |
| `name="knight"`, `spawn={"x": 1}` | `VALUE` (the Variant type of the value; a Dictionary in a value stays a value) |

Section names are split at `/` into containers and written back joined with `/`, **verbatim**: `[res://a.gd]` is `res:` > (empty) > `a.gd` and stays `[res://a.gd]`, `[a~b]` stays `[a~b]` (only the path text escapes it as `a~0b`).

A container whose children are exactly `0` .. `n-1` is a list. **No `Length` key is stored**: the count follows from the numbered sections. An empty container is written as a section without keys (`[MyItems/2]`); an empty list is a named container until its first item. A value and a section with the same name: the section is shown. Values are added, set and erased with `INI.set_value()` and `erase_section_key()`; adding, renaming and moving containers writes the sections again.

### XML

```xml
<game version="2">
  <title>Quest</title>
  <units><unit id="knight"/><unit id="archer"/></units>
  <spawn x="1"/><spawn x="2"/>
  <note>Hello <b>world</b></note>
</game>
```

| XML | Segment | Node |
|---|---|---|
| root element `<game>` | `game` | the only top-level node (`NAMED`) |
| attribute `version="2"` | `@version` | `VALUE` |
| `<title>Quest</title>` (only text) | `title` | `VALUE` |
| `<units>` with only `<unit>` children, no attributes, no text | `units`, items `0`, `1` | `INDEXED`; a new item copies the tag of its siblings (`item` without one) |
| repeated tags among other tags | `spawn`, `spawn[1]` | `NAMED` |
| text between child elements | `#text` | `VALUE` |

**List rule:** only an element without attributes and text whose child elements all share one tag can be a list. Then, in this order:

1. **Data schema:** if a `DataTableSchema` is listed for the file (project setting `filesystem/data_tables/schema_files`), it decides when it has a field for the child tag, mapped as XML validation maps it (a field per child tag; an `Array` field's element schema is the schema of each item): an `Array` field makes a list, any other type a named element. `<items><thing/></items>` with `thing: Array` is a list; `<units><unit/><unit/></units>` with `unit: Dictionary` is named (`unit`, `unit[1]`).
2. **Two or more** same-tag children are a list.
3. **One child** is a list when the element's tag is its plural (`<units><unit/></units>`, `<entries><entry/></entries>`: tag + `s`, tag + `es`, `y` -> `ies`, case-insensitive).

So a list keeps the path `units/0` down to its last item, and `<A><Test>42</Test></A>` stays a named element (`A/Test`).

Values are text. Edits go through `XMLElement` (`set_attribute()`, `set_text()`, `set_name()`, `add_child()`, `remove_child()`); new values become attributes. `move()` counts siblings of the same kind: attributes among attributes, elements among elements.

### CSV (path form)

A CSV whose header is `Path,Key,Value` is a tree, one row per value; every other CSV is a table ([Data Tables dock](Data-Docks)).

```csv
Path,Key,Value
,version,2
This/Is/A,Test,42
MyItems/0,Name,Sword
MyItems/1,Name,Shield
spawn,,
```

| Row | Node |
|---|---|
| empty `Path` | a top-level value |
| `This/Is/A,Test,42` | the value `Test` in `This` > `Is` > `A` |
| `MyItems/0`, `MyItems/1` | the list `MyItems` (no count stored) |
| `spawn,,` (no key) | an empty container |

Paths are kept verbatim, as INI section names. Values are text. Values are set with `CSV.set_cell()`, added with `append_row()` and removed with `remove_row()`; other edits write the rows again (the header stays).

## Edits

| Operation | Meaning |
|---|---|
| `set_value(path, value)` | Replaces the value at the path. |
| `add_value(path, key, value)` | Adds a value to the container at the path: under `key`, or at the end of an `INDEXED` container. |
| `add_container(path, key, kind)` | Adds an empty `NAMED` or `INDEXED` container the same way. |
| `rename(path, key)` | Renames a node; the order of its siblings stays. Items of a list have no name. |
| `remove(path)` | Removes a node; the items of a list after it move up. |
| `move(path, index)` | Moves a node among its siblings; a list is numbered again. |

Each edit goes through the format's own API and makes the resource emit `changed`, so every view of the file (Inspector, text editor, docks) updates. JSON edits keep the text of the untouched file (#577, see [Data docks](Data-Docks#edits-keep-the-text-of-the-file)). Keeping comments and formatting in the other formats is the next step (#477); until then their edits encode the file again (INI dock edits keep the text as before).

## Measurements

Unit test "[DataTreeAdapter] Big data: the first page stays cheap" (`tests/editor/data/test_data_tree_adapter.cpp`) prints the times; the numbers come from the first test run of the release build.

| Data set | Operation | Time |
|---|---|---|
| JSON, 20 000 objects nested 10 levels | first page (200 rows) | (from the test run) |
| INI, 10 000 numbered sections | first page of the list, tree built | (from the test run) |
| CSV, 20 000 rows | preview column widths | (from the test run) |

### Text-preserving JSON edits (#577)

Windows 11 dev PC, editor build with tests (mono). Pretty-printed file of items, edit in the middle; whole parse up to 256 KiB, changed part above.

| Operation at 4 MiB | Expected | Measured |
|---|---|---|
| set value | < 100 ms | 13 ms |
| add | < 100 ms | 15.6 ms |
| rename | < 100 ms | 9.6 ms |
| remove (container parsed again) | < 100 ms | 281 ms (missed) |
| move (container parsed again, not in the issue, measured anyway) | < 100 ms | about as remove (missed) |
| encode of the whole data (today's save) | - | 140 ms |

Remove and move miss the target above 1 MiB (67 ms at 1 MiB) because the whole parent container is parsed again; they are slower than an encode. Idea for later: verify by member count plus the neighbours.

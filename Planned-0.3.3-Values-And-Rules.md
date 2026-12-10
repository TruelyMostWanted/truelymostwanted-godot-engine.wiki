# Planned 0.3.3: Values and rules

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). This page defines how any value becomes file content and back. The five targets build on it: [array of records](Planned-0.3.3-Target-Array-Of-Records) · [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) · [dictionary](Planned-0.3.3-Target-Dictionary) · [resource](Planned-0.3.3-Target-Resource) · [node](Planned-0.3.3-Target-Node).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [Two steps, always](#two-steps-always)<br>
3\. [Which variables are written](#which-variables-are-written)<br>
4\. [The three groups of formats](#the-three-groups-of-formats)<br>
5\. [How each kind of value is written](#how-each-kind-of-value-is-written)<br>
6\. [Node paths: new calls on `Node`](#node-paths-new-calls-on-node)<br>
7\. [Nested or flat: one decision per value](#nested-or-flat-one-decision-per-value)<br>
8\. [Linked tables in a flat format](#linked-tables-in-a-flat-format)<br>
9\. [Empty, null and missing](#empty-null-and-missing)<br>
10\. [The top-level name](#the-top-level-name)<br>
11\. [Reading back](#reading-back)<br>
12\. [How it works, as pseudo-code](#how-it-works-as-pseudo-code)<br>
13\. [Own rules for a class](#own-rules-for-a-class)<br>
14\. [Requirements](#requirements)
<!-- /toc -->

## The goal

Whatever I hand to a serializer comes out as a correct file of that format, and comes back as the same objects when I name their type. The file holds values only. The same input gives the same shape in every format, as far as the format can hold it.

## Two steps, always

Every format works in the same two steps. The first step is shared, the second belongs to the format.

```mermaid
flowchart LR
    subgraph Shared[Shared: DataMapper]
        O[Object, array,<br>dictionary] -->|to plain values| V[Plain values]
        V -->|to objects, needs the type| O
    end
    N[Node tree] -->|NodeRecords| V
    subgraph Format[One module per format]
        V -->|Writer| T[Text or bytes]
        T -->|Reader| V
    end
```

**Plain values** are what every format understands: text, whole numbers, numbers, true/false, lists and records. A **record** is a set of named values (a `Dictionary` with text keys).

| Shape | What it is | Comes from |
|---|---|---|
| Record | named values | one resource, one node, one object |
| Record list | records in a fixed order | an array of objects, a node tree |
| Keyed record list | records with a key each | a dictionary whose values are objects |
| Key/value list | keys with one simple value each | a dictionary whose values are simple |

The shape of a variable comes from its **declared type** (`Array[QuestObjective]`, `Dictionary[StringName, int]`), not from what it holds at the moment. So an empty list has the same columns as a full one, and a file can be read record by record. Only an untyped variable takes the shape of its value; an untyped empty array counts as a list of simple values.

## Which variables are written

- Of a resource or another object: every stored variable (the ones Godot saves into a `.tres`), in the order the class declares them. The four variables every resource has (`resource_name`, `resource_path`, `resource_local_to_scene`, `script`) are left out.
- Of a node: the stored variables of its script. Built-in variables such as `position` are written only when a `PropertySelection` names them.
- A `PropertySelection` is a small resource with a list of variable names (and, for node trees, node classes). Every options class holds one. An empty selection means the rule above.
- Variables that hold their default value are written too, so every record has the same names.
- Variable names are written in snake_case: `DisplayName` in a C# class is `display_name` in the file. Keys of a dictionary are data and are written as they are.

## The three groups of formats

| Group | Formats | Nested objects | Lists of simple values |
|---|---|---|---|
| Nests, with lists | JSON, YAML, TOML | inside each other | a list |
| Nests, without lists | XML, INI | inside each other | one text: `melee,metal` |
| Flat | CSV, binary layout, SQLite | columns and linked tables | one text: `melee,metal` |

## How each kind of value is written

| Kind | Godot types | JSON, YAML, TOML | XML, INI | CSV, binary layout, SQLite |
|---|---|---|---|---|
| Text | `String`, `StringName`, `NodePath` | text | text | text |
| Whole number | `int` (64 bits) | number | number | number |
| Number | `float` | number, see below | number | number |
| True/false | `bool` | `true` / `false` | `true` / `false` | `true` / `false` (SQLite, binary: `1` / `0`) |
| Enum | enum variables | name: `weapon` | name | name (binary: its number) |
| Flags | enum variables used as bit flags | list of names | names in one text | names in one text (binary: its number) |
| Color | `Color` | `#rrggbbaa` | `#rrggbbaa` | `#rrggbbaa` (binary: 4 bytes) |
| Value with parts | `Vector2`, `Vector2i`, `Vector3`, `Vector3i`, `Vector4`, `Vector4i`, `Rect2`, `Rect2i`, `Quaternion`, `Plane`, `AABB`, `Basis`, `Transform2D`, `Transform3D`, `Projection` | a record of its parts: `grid_size` with `x`, `y` | XML: child element `<grid_size x="1" y="3"/>`. INI: keys `grid_size.x`, `grid_size.y` | one column per part: `grid_size.x`, `grid_size.y` |
| List of simple values | `PackedStringArray`, `PackedInt32Array`, `PackedInt64Array`, `PackedFloat32Array`, `PackedFloat64Array`, `Array[int]`, `Array[String]`, ... | a list | one text | one text |
| Bytes | `PackedByteArray` | Base64 text | Base64 text | Base64 text (SQLite: BLOB, binary: bytes) |
| Resource with a file | `Texture2D`, `AudioStream`, `PackedScene`, any saved resource | its path: `res://icons/iron_sword.png` | its path | its path |
| Node | `Node` variables | its node path: `Spawners/RatSpawner` | its node path | its node path |
| One object inside | a resource without a file, a `Dictionary` | a record inside the record | a record inside the record | spread into columns: `reward.gold` |
| List of objects inside | `Array[QuestObjective]`, `Array[Dictionary]` | a record list inside the record | a record list inside the record | its own table, linked by `parent` |
| Nothing | `null` | the name is left out | the name is left out | empty cell (SQLite: `NULL`) |
| Never written | `Callable`, `Signal`, `RID` | skipped | skipped | skipped |

The exact rules behind the table:

- **Numbers.** A `float` is written as the shortest text that reads back to the same value, always with a decimal point (`3.5`, `128.0`, `1.0e+20`). A variable declared with 32 bits (C++ `float`, the parts of a `Vector2`) uses the shortest text for 32 bits, so `0.3` stays `0.3`. Infinity and not-a-number: `.inf`, `-.inf`, `.nan` in YAML; `inf`, `-inf`, `nan` in TOML; the texts `"inf"`, `"-inf"`, `"nan"` in JSON, which has no such numbers; `inf`, `-inf`, `nan` in XML, INI and CSV. Whole numbers keep all 64 bits in every format.
- **Enum names** are the names of the class in lower case, without a prefix all values share (`CATEGORY_WEAPON` and `Weapon` both give `weapon`). Two values that give the same name stop the call with an error. Reading accepts the name in any case, or the number.
- **Colors** keep 8 bits per channel as a hex code. A color with a part below 0 or above 1 (HDR) is written as a value with parts `r`, `g`, `b`, `a` instead.
- **Parts** have the names of the type's own variables: `x`, `y`, `z`, `w`; `position` and `size` for `Rect2`; `origin` for transforms. Parts of parts repeat the rule: `area.position.x`.
- **Lists as one text.** Values are joined with `,`. Inside a value, `,` is written `\,` and `\` is written `\\`. An empty list is an empty text; a list that holds exactly one empty text is written `\e`.
- **Lists of values with parts** (`PackedVector2Array`, `PackedColorArray`) are lists of records in JSON, YAML and TOML. Elsewhere the parts of one value are joined with a space and the values with `,`: `0 0,16 0,16 16`.
- **A list inside a list** is a list of records with one variable `value` each, and follows the rule for lists of objects.
- **Names in flat formats** join with `.`: `reward.gold`. SQLite uses the same names and always writes them in quotes (`"reward.gold"`), so no two names can collide and words like `order` work. Inside a name that comes from a dictionary key, `.` is written `\.`, `/` is written `\/` and `\` is written `\\`. An INI key that starts with `#`, `;` or `[` gets a `\` in front.
- **Paths.** A resource path starts with `res://` or `user://`. A node path is relative to the root of the scene when both nodes are in the same scene. Else it is relative to the nearest `Window` above the node, which for most nodes is the root of the tree: `Level/Player`. The scene comes first because in the editor a scene hangs below editor nodes, and those names must never reach a file. The calls for this are new on `Node`, see below.
- **Text in XML attributes** keeps line breaks as `&#10;`.
- **Depth.** An object that contains itself stops the call with an error that names the variable.

## Node paths: new calls on `Node`

Godot has `get_path()` (the full path, `/root/Level/Player`) and `get_path_to(node)`. Both stay. 0.3.3 adds the other direction and helpers for the three usual anchors:

| Call | Returns | Example for `Player` in `/root/Level/Player` |
|---|---|---|
| `get_path_from_node(node)` | the path from `node` down or across to this node | from `Level`: `Player` |
| `get_path_from_root()` | the same, from the root of the tree | `Level/Player` |
| `get_path_from_window()` | the same, from the nearest `Window` above (the node itself counts) | `Level/Player` |
| `get_path_from_viewport()` | the same, from the nearest `Viewport` above (the node itself counts) | `Level/Player` |
| `get_path_to(node)` | Godot's call: the path from this node to `node` | to `Level`: `..` |
| `get_path_to_root()` | the same, to the root of the tree | `../..` |
| `get_path_to_window()` | the same, to the nearest `Window` above | `../..` |
| `get_path_to_viewport()` | the same, to the nearest `Viewport` above | `../..` |

- A file holds a `from` path: `anchor.get_node(path)` finds the node again.
- `get_path_to_node(node)` is not added: it would be a second name for Godot's `get_path_to(node)`.

## Nested or flat: one decision per value

```mermaid
flowchart TD
    A[A variable of the object] --> B{Simple value, enum,<br>color, path?}
    B -->|yes| C[One value]
    B -->|no| D{Value with parts or<br>one object inside?}
    D -->|yes| E{Format is flat?}
    E -->|no| F[Record inside the record<br>INI parts: keys name.part]
    E -->|yes| G[Columns: name.part]
    D -->|no| H{List of simple values?}
    H -->|yes| I{JSON, YAML or TOML?}
    I -->|yes| J[List]
    I -->|no| K[One text: a,b,c]
    H -->|no| L[List of objects]
    L --> M{Format is flat?}
    M -->|no| N[Record list inside the record]
    M -->|yes| O[Own table, linked by parent]
```

## Linked tables in a flat format

A flat format never refuses a nested object and never drops it. It writes one table per list of objects: the main table, and one more for every list inside it, named `<table>.<variable>`.

Each row of an inner table must name its owner. For that, the owner table needs one value per row that stays the same when rows are sorted or deleted:

| The owner is | Its rows are named by | Inner rows hold in `parent` |
|---|---|---|
| a dictionary of objects | the column `key` | the key of the owner |
| an array, and the options name a key variable (`key = "id"`) | that variable | the value of that variable |
| an array without a key | a generated first column `index`, counted from 0 | the index of the owner |

- `index` exists only in tables that own inner tables. It is not a variable of the class and is not read into one.
- Appending to tables that already have rows (**Insert Into Table**) continues `index` after the highest value in the table, so old and new rows never share one.
- An example with all eight formats: [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects).

## Empty, null and missing

| In the object | JSON, YAML, TOML | XML, INI | CSV | SQLite | Binary layout |
|---|---|---|---|---|---|
| Empty text | `""` | empty value | empty cell | `''` | zero bytes |
| Empty list | `[]` | empty value | empty cell | `''` | zero bytes |
| List with one empty text | `[""]` | `\e` | `\e` | `\e` | `\e` |
| `null` path (no texture) | name left out | name left out | empty cell | `NULL` | zero bytes |
| `null` object inside | name left out | no element, no section | all its columns empty | all its columns `NULL` | its presence byte is 0 |

CSV cannot tell an object inside that is `null` from one whose variables are all empty texts; both read back as `null`. This is accepted, as other CSV libraries do; no extra column is written. Every other case reads back as it was written.

## The top-level name

TOML needs a name for a list at the top, XML for its top element, a flat format for its table. The name comes from the first of these that exists:

1. `name` in the options of the call.
2. The name of the property, when the editor menu serializes a property.
3. The name of the file without its ending (`items.toml` gives `items`).
4. `records`.

One record alone needs no name in TOML and is the element `record` in XML. The entries of a list are always `record` elements in XML.

XML can name both levels. `options.name` is the top element and `options.record_name` the element of each entry of the top list:

```xml
<Items>
	<Item id="iron_sword" price="120"/>
	<Item id="health_potion" price="25"/>
</Items>
```

- Both names are written as given. Without them the top element follows the list above and every entry is `record`.
- The engine never writes a class name on its own; `Item` stands there only because I typed it.
- The reader does not use the names: every child element of a list is an entry, whatever it is called. So the file still does not decide the type.
- Lists inside an entry keep `record` for their entries.

INI needs no name: a list is the sections `[0]`, `[1]`, ... A name is written only when the options or the dialog give one. It then stands in front of every section, which also lets one file hold several lists:

```ini
[items/0]
id=iron_sword

[items/0/reward]
gold=50

[items/1]
id=health_potion
```

- The name uses `/`, the separator sections already use for nested objects, so a section path reads the same at every level.
- The name is written as given. The reader accepts files with and without a name; with several lists in one file, the call names the one it wants (`options.name`).

## Reading back

The file holds no types, so the reader gets the type from the caller.

**The type** is one of: a script class (`Item`), the name of an engine class as text (`&"Curve"`), a `Variant.Type` for a simple value (`TYPE_INT`), or a **typed target** that already knows it: an `Array[Item]`, a `Dictionary[StringName, EnemyStats]`, an existing object. Without a type, the reader returns plain values: dictionaries and arrays from JSON, YAML and TOML, and text values from the other formats unless a `DataLayout` names the types.

| Situation | Plain call | `try_` call |
|---|---|---|
| A name in the file that the class does not have | ignored | ignored, listed as a warning |
| A variable of the class that the file does not have | keeps its default | keeps its default, listed as a warning |
| A value that does not convert to the type of its variable (`price=cheap`) | error printed, the call returns `null` or an error code | the result holds the error with line, column and variable name |
| An enum name the enum does not have | the same as a value that does not convert | the same |
| A path to a file that does not exist | the variable is `null`, a warning is printed | the variable is `null`, listed as a warning |
| Text that the format does not allow | error printed, the call returns `null` or an error code | the result holds the error with line and column |

- Nested objects get their class from the declared type of the variable (`reward: QuestReward`, `objectives: Array[QuestObjective]`).
- An `Array[Item]` that held a `Sword` comes back as `Item` objects. A class that needs the difference adds its own variable for it.
- Columns named `reward.gold` are grouped back into the object `reward`; text is converted by the type of each variable.

## How it works, as pseudo-code

Object to plain values, the shared step:

```gdscript
func to_values(value, selection) -> Variant:
	if DataMapper.has_converter(value):          # own rules of a class, see below
		return DataMapper.convert(value)
	match kind_of(value):
		SIMPLE: return value
		ENUM: return enum_name(value)            # "weapon"
		COLOR: return "#" + value.to_html()      # "#c0c0c8ff"
		PARTS: return record_of_parts(value)     # { "x": 1, "y": 3 }
		FILE_RESOURCE: return value.resource_path
		NODE: return path_to(value)
		LIST: return value.map(to_values)
		DICTIONARY:
			var record := {}
			for key in value: record[key] = to_values(value[key], selection)
			return record
		OBJECT:
			var record := {}
			for variable in written_variables(value, selection):
				record[snake_case(variable.name)] = to_values(value.get(variable.name), selection)
			return record
```

Plain values to the tables of a flat format:

```gdscript
func add_rows(tables: Dictionary, table_name: String, records: Array, parent = null) -> void:
	var rows: Array = tables.get_or_add(table_name, [])
	for record in records:
		var row := {}
		var inner := {}                              # variable name -> list of records
		if parent != null: row["parent"] = parent
		for name in record:
			var value = record[name]
			if is_record(value): spread(row, name, value)          # reward.gold, reward.experience
			elif is_record_list(value): inner[name] = value
			elif is_list(value): row[name] = join_with_commas(value)
			else: row[name] = value
		var identity = key_of(record) if has_key(record) else rows.size()
		if not inner.is_empty() and not has_key(record): row["index"] = identity
		rows.append(row)
		for name in inner:
			add_rows(tables, table_name + "." + name, inner[name], identity)
```

## Own rules for a class

The rules above are the default. A class that needs something else registers a converter: one function that turns the object into plain values and one that reads it back. A converter works on plain values, so one converter serves every format.

```gdscript
class_name Item
extends Resource

static func _static_init() -> void:
	DataMapper.register_converter(Item, _to_values, _from_values)

static func _to_values(item: Item) -> Dictionary:
	return { "id": item.id, "price_in_gold": item.price / 100.0 }

static func _from_values(values: Dictionary) -> Item:
	var item := Item.new()
	item.id = values["id"]
	item.price = int(values["price_in_gold"] * 100)
	return item
```

```csharp
DataMapper.RegisterConverter<Item>(ItemToValues, ValuesToItem);
```

- One way for every language: a class registers for itself, or a game registers for a class it cannot change (`Curve`).
- A converter for a parent class also serves its child classes; the closest class wins.
- What a converter returns is written by the rules of this page.
- In the editor a converter counts when it comes from a `@tool` script or a plugin.

## Requirements

| ID | Requirement |
|---|---|
| V-1 | No file contains an entry that tells the reader which class to build: no `$type`, no class name or script path that is used on reading, no format version, no description of the columns. The only entries that are not variables are `key`, `index`, `parent` and `value` as defined on this page, the top-level name, and the three node values `node_path`, `type`, `script` of [target 5](Planned-0.3.3-Target-Node). |
| V-2 | Serializing the same value twice with the same options gives byte-identical output, on every platform. |
| V-3 | For every kind in the table: serialize, then deserialize into the same class, gives values for which `==` is true. Exceptions, and only these: a `Color` within 0 to 1 is equal after rounding each channel to 8 bits; a binary layout field that is narrower than its variable stops the call with an error when a value does not fit. |
| V-4 | A test writes one object with one variable of every kind in the table to all eight formats and compares each result with a stored file. |
| V-5 | A flat format writes a list of objects inside an object as its own table linked by `parent`; it never drops it and never refuses it. |
| V-6 | Variable names are snake_case in every file. The files of target 1 written from the GDScript, the C# and the C++ class are byte-identical. |
| V-7 | Reading follows the table "Reading back". A `try_` call writes nothing to the output or the error log. |
| V-8 | A value that cannot be written (an object that contains itself, two enum values with the same name, a text that is too long for its binary field) stops the call with an error that names the variable. The file on disk is unchanged. |
| V-9 | A converter registered for a class is used by all eight formats without a change to any format module. |
| V-10 | Build check: the engine compiles with any single format module switched off, and no format module includes a header of another format module. |
| V-11 | The type of a call is a script class, an engine class name, a `Variant.Type` or a typed target. A typed array or dictionary that is filled keeps its type; assigning the result to `Array[Item]` does not fail. |

- Concept: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826), class set and calls: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811)

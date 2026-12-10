# Planned: Version 0.3.3

*Planned for 0.3.3: the data file formats and their docks, built again from a clean start. Each building block below has a concept issue with the open decisions; plans can change.*

After [Version 0.3.2](Whats-New-0.3.2) · next: [Version 0.4.0](Planned-Version-0.4.0)

<!-- toc -->
**Contents**

1\. [The idea](#the-idea)<br>
2\. [Rules for every block](#rules-for-every-block)<br>
3\. [`DataLayout`](#datalayout)<br>
4\. [Formats](#formats)<br>
&emsp;4.1\. [The classes](#the-classes)<br>
&emsp;4.2\. [How each kind of value is written](#how-each-kind-of-value-is-written)<br>
&emsp;4.3\. [JSON](#json)<br>
&emsp;4.4\. [CSV](#csv)<br>
&emsp;4.5\. [INI](#ini)<br>
&emsp;4.6\. [XML](#xml)<br>
&emsp;4.7\. [YAML](#yaml)<br>
&emsp;4.8\. [TOML](#toml)<br>
&emsp;4.9\. [Binary layout](#binary-layout)<br>
&emsp;4.10\. [SQLite](#sqlite)<br>
5\. [Records and documents](#records-and-documents)<br>
6\. [Own rules for a class](#own-rules-for-a-class)<br>
7\. [Editor: arrays and dictionaries in the Inspector](#editor-arrays-and-dictionaries-in-the-inspector)<br>
8\. [Editor: View Mode and Edit Mode](#editor-view-mode-and-edit-mode)<br>
9\. [Editor: Tables dock](#editor-tables-dock)<br>
10\. [Editor: Tree dock](#editor-tree-dock)<br>
11\. [Editor: SQLite Database dock](#editor-sqlite-database-dock)<br>
12\. [What goes away](#what-goes-away)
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

`serialize()` takes anything: one object, an array, a dictionary or a single value. The way back needs the type, because the file does not hold it:

```gdscript
var text := JSONSerializer.serialize(items.entries)
var entries: Array[Item] = JSONDeserializer.deserialize_array(text, Item)
```

```csharp
string text = JsonSerializer.Serialize(items.Entries);
Godot.Collections.Array<Item> entries = JsonDeserializer.DeserializeArray<Item>(text);
```

The `try_` forms never print an error; they return what went wrong and where:

```gdscript
var result := JSONDeserializer.try_deserialize(text, Item)
if result.is_ok():
	var item: Item = result.value
else:
	print(result.error_message, " at line ", result.line)
```

```csharp
if (JsonDeserializer.TryDeserialize<Item>(text, out Item item))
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
- Saved as a file it is a record set like any other: `[{ "name": "id", "type": "String" }, ...]`.

- Concept: [#812](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/812)

## Formats

One example runs through every format: an `Item` of a game with ten variables of different kinds, and an `Items` resource that holds the list.

| Variable | Type | Kind |
|---|---|---|
| `id` | `StringName` | text |
| `display_name` | `String` | text |
| `category` | enum | one name out of a fixed set |
| `price` | `int` | whole number |
| `weight` | `float` | number |
| `stackable` | `bool` | true or false |
| `tint` | `Color` | color |
| `grid_size` | `Vector2i` | value with parts (`x`, `y`) |
| `tags` | `PackedStringArray` | list of simple values |
| `icon` | `Texture2D` | another resource with a file |

### The classes

GDScript:

```gdscript
class_name Item
extends Resource

enum Category { WEAPON, ARMOR, CONSUMABLE, MATERIAL }

@export var id: StringName
@export var display_name: String
@export var category: Category
@export var price: int
@export var weight: float
@export var stackable: bool
@export var tint: Color = Color.WHITE
@export var grid_size: Vector2i = Vector2i.ONE
@export var tags: PackedStringArray
@export var icon: Texture2D
```

```gdscript
class_name Items
extends Resource

@export var entries: Array[Item]
```

C#:

```csharp
[GlobalClass]
public partial class Item : Resource
{
	public enum ItemCategory { Weapon, Armor, Consumable, Material }

	[Export] public StringName Id { get; set; }
	[Export] public string DisplayName { get; set; }
	[Export] public ItemCategory Category { get; set; }
	[Export] public int Price { get; set; }
	[Export] public float Weight { get; set; }
	[Export] public bool Stackable { get; set; }
	[Export] public Color Tint { get; set; } = Colors.White;
	[Export] public Vector2I GridSize { get; set; } = Vector2I.One;
	[Export] public string[] Tags { get; set; }
	[Export] public Texture2D Icon { get; set; }
}
```

```csharp
[GlobalClass]
public partial class Items : Resource
{
	[Export] public Godot.Collections.Array<Item> Entries { get; set; }
}
```

C++:

```cpp
class Item : public Resource {
	GDCLASS(Item, Resource);

public:
	enum Category {
		CATEGORY_WEAPON,
		CATEGORY_ARMOR,
		CATEGORY_CONSUMABLE,
		CATEGORY_MATERIAL,
	};

private:
	StringName id;
	String display_name;
	Category category = CATEGORY_WEAPON;
	int price = 0;
	float weight = 0.0;
	bool stackable = false;
	Color tint = Color(1, 1, 1);
	Vector2i grid_size = Vector2i(1, 1);
	PackedStringArray tags;
	Ref<Texture2D> icon;

protected:
	static void _bind_methods();

public:
	void set_price(int p_price) { price = p_price; }
	int get_price() const { return price; }
	// One setter and one getter per variable.
};

VARIANT_ENUM_CAST(Item::Category);
```

```cpp
void Item::_bind_methods() {
	ClassDB::bind_method(D_METHOD("set_price", "price"), &Item::set_price);
	ClassDB::bind_method(D_METHOD("get_price"), &Item::get_price);
	ADD_PROPERTY(PropertyInfo(Variant::INT, "price"), "set_price", "get_price");
	// The same three lines for every other variable.

	BIND_ENUM_CONSTANT(CATEGORY_WEAPON);
	BIND_ENUM_CONSTANT(CATEGORY_ARMOR);
	BIND_ENUM_CONSTANT(CATEGORY_CONSUMABLE);
	BIND_ENUM_CONSTANT(CATEGORY_MATERIAL);
}
```

All three classes give the same files. Variable names are written in snake_case and enum names in lower case without a shared prefix, so `DisplayName` and `CATEGORY_WEAPON` become `display_name` and `weapon`.

### How each kind of value is written

A format either nests (JSON, INI, XML, YAML, TOML) or is flat (CSV, binary layout, SQLite). The same rule decides every value:

| Kind | In a format that nests | In a flat format |
|---|---|---|
| Text, number, true/false | as it is | as it is |
| Enum | its name: `weapon` | its name: `weapon` |
| Color | `#c0c0c8ff` | `#c0c0c8ff` |
| Value with parts | nested: `grid_size` with `x` and `y` (INI: keys `grid_size.x`, `grid_size.y`) | one column per part: `grid_size.x`, `grid_size.y` |
| List of simple values | a list | one cell: `melee,metal` |
| Another resource with a file (texture, audio, scene) | its path: `res://icons/iron_sword.png` | its path |
| A node | its node path: `Player/Inventory` | its node path |
| One object inside the object | nested | spread into columns: `stats.damage` |
| List of objects inside the object | nested | refused, with the name of the variable |

- Concept: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826)

### JSON

Arrays and objects are native. Whole numbers stay whole numbers. Godot's `JSON` class stays as it is; the new classes are added next to it.

```json
[
	{
		"id": "iron_sword",
		"display_name": "Iron Sword",
		"category": "weapon",
		"price": 120,
		"weight": 3.5,
		"stackable": false,
		"tint": "#c0c0c8ff",
		"grid_size": { "x": 1, "y": 3 },
		"tags": ["melee", "metal"],
		"icon": "res://icons/iron_sword.png"
	},
	{
		"id": "health_potion",
		"display_name": "Health Potion",
		"category": "consumable",
		"price": 25,
		"weight": 0.3,
		"stackable": true,
		"tint": "#e03c3cff",
		"grid_size": { "x": 1, "y": 1 },
		"tags": ["healing", "liquid"],
		"icon": "res://icons/health_potion.png"
	}
]
```

- Concept: [#813](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/813)

### CSV

One record per line, one value per column, all text. The first line holds the column names. A value with parts takes one column per part; a list takes one quoted cell.

```csv
id,display_name,category,price,weight,stackable,tint,grid_size.x,grid_size.y,tags,icon
iron_sword,Iron Sword,weapon,120,3.5,false,#c0c0c8ff,1,3,"melee,metal",res://icons/iron_sword.png
health_potion,Health Potion,consumable,25,0.3,true,#e03c3cff,1,1,"healing,liquid",res://icons/health_potion.png
```

- Concept: [#814](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/814)

### INI

One object is one section; a list is a group of numbered sections. A value with parts takes one key per part, as in CSV. Values are plain text.

```ini
[0]
id=iron_sword
display_name=Iron Sword
category=weapon
price=120
weight=3.5
stackable=false
tint=#c0c0c8ff
grid_size.x=1
grid_size.y=3
tags=melee,metal
icon=res://icons/iron_sword.png

[1]
id=health_potion
display_name=Health Potion
category=consumable
price=25
weight=0.3
stackable=true
tint=#e03c3cff
grid_size.x=1
grid_size.y=1
tags=healing,liquid
icon=res://icons/health_potion.png
```

- Concept: [#815](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/815)

### XML

A record is an element, its values are attributes; a value with parts is a child element. The top element takes the name of the array property.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<entries>
	<item id="iron_sword" display_name="Iron Sword" category="weapon" price="120" weight="3.5" stackable="false" tint="#c0c0c8ff" tags="melee,metal" icon="res://icons/iron_sword.png">
		<grid_size x="1" y="3"/>
	</item>
	<item id="health_potion" display_name="Health Potion" category="consumable" price="25" weight="0.3" stackable="true" tint="#e03c3cff" tags="healing,liquid" icon="res://icons/health_potion.png">
		<grid_size x="1" y="1"/>
	</item>
</entries>
```

- Concept: [#816](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/816)

### YAML

Native nesting and lists, block style. No tags, anchors or several documents are written. Optional module.

```yaml
- id: iron_sword
  display_name: Iron Sword
  category: weapon
  price: 120
  weight: 3.5
  stackable: false
  tint: "#c0c0c8ff"
  grid_size:
    x: 1
    y: 3
  tags:
    - melee
    - metal
  icon: res://icons/iron_sword.png
- id: health_potion
  display_name: Health Potion
  category: consumable
  price: 25
  weight: 0.3
  stackable: true
  tint: "#e03c3cff"
  grid_size:
    x: 1
    y: 1
  tags:
    - healing
    - liquid
  icon: res://icons/health_potion.png
```

- Concept: [#817](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/817)

### TOML

A file is always a table at the top, so an array is written under the name of its property. Optional module.

```toml
[[entries]]
id = "iron_sword"
display_name = "Iron Sword"
category = "weapon"
price = 120
weight = 3.5
stackable = false
tint = "#c0c0c8ff"
tags = ["melee", "metal"]
icon = "res://icons/iron_sword.png"

[entries.grid_size]
x = 1
y = 3

[[entries]]
id = "health_potion"
display_name = "Health Potion"
category = "consumable"
price = 25
weight = 0.3
stackable = true
tint = "#e03c3cff"
tags = ["healing", "liquid"]
icon = "res://icons/health_potion.png"

[entries.grid_size]
x = 1
y = 1
```

- Concept: [#818](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/818)

### Binary layout

The only binary format: records of a fixed size, field after field. The file holds the bytes of the records and nothing else. A `BinaryLayout` outside of the file says which field has which type and size:

| Field | Stored as | Bytes |
|---|---|---|
| `id` | text | 24 |
| `display_name` | text | 32 |
| `category` | `uint8` (position in the enum) | 1 |
| `price` | `int32` | 4 |
| `weight` | `float32` | 4 |
| `stackable` | `uint8` | 1 |
| `tint` | 4 x `uint8` (red, green, blue, alpha) | 4 |
| `grid_size.x`, `grid_size.y` | 2 x `int32` | 8 |
| `tags` | text `melee,metal` | 32 |
| `icon` | text (path) | 64 |
| | **one record** | **174** |

Two items are a file of 348 bytes. The record count is the file size divided by 174, so no header is needed and item 5000 is read with one jump.

- Concept: [#819](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/819)

### SQLite

The one data file that describes itself: a database knows its columns and types. New on top of running SQL: a table from a `DataLayout`, rows from a typed array, and rows back as objects.

```gdscript
db.create_table("items", DataLayout.create_from_class(Item))
db.insert_records("items", items.entries)
var entries: Array[Item] = db.read_records("items", Item)
```

The table that `create_table()` builds, and its rows:

```sql
CREATE TABLE items (
	id TEXT PRIMARY KEY,
	display_name TEXT,
	category TEXT,
	price INTEGER,
	weight REAL,
	stackable INTEGER,
	tint TEXT,
	grid_size_x INTEGER,
	grid_size_y INTEGER,
	tags TEXT,
	icon TEXT
);
```

| id | display_name | category | price | weight | stackable | tint | grid_size_x | grid_size_y | tags | icon |
|---|---|---|---|---|---|---|---|---|---|---|
| iron_sword | Iron Sword | weapon | 120 | 3.5 | 0 | #c0c0c8ff | 1 | 3 | melee,metal | res://icons/iron_sword.png |
| health_potion | Health Potion | consumable | 25 | 0.3 | 1 | #e03c3cff | 1 | 1 | healing,liquid | res://icons/health_potion.png |

- Concept: [#820](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/820)

## Records and documents

Two shapes of data, and the engine supports both without forcing one:

- A **record** is flat: every variable is one value, or a value with parts. A list of records is a table. It works in all eight formats, in the Tables dock, in a spreadsheet and in a SQL query.
- A **document** nests: an object holds a list of other objects. It works in JSON, INI, XML, YAML and TOML and is edited in the Tree dock.

One object inside an object still counts as a record, because it can be spread into columns. Say an item gets `stats`, an `ItemStats` with `damage` and `durability`:

```json
{ "id": "iron_sword", "price": 120, "stats": { "damage": 14, "durability": 200 } }
```

```csv
id,price,stats.damage,stats.durability
iron_sword,120,14,200
```

A list of objects inside an object does not fit into one line. Say an item gets `effects`, an `Array[ItemEffect]`. JSON nests it; CSV, a binary layout and SQLite refuse it and name the variable. The way that works everywhere is a second list with a key, which is a second file or table:

```csv
item_id,kind,amount
health_potion,heal,50
health_potion,regeneration,5
```

The type of a nested object comes from the declared type of the variable, so no file needs a type marker. An `Array[Item]` that holds a `Sword` comes back as `Item` objects.

## Own rules for a class

The rules above are the default. A class that needs something else gets a converter: one function that turns the object into plain values and one that reads it back. It works on plain values, so one converter serves every format.

In the class itself:

```gdscript
func _serialize() -> Dictionary:
	return { "id": id, "price_in_gold": price / 100.0 }

func _deserialize(values: Dictionary) -> void:
	id = values["id"]
	price = int(values["price_in_gold"] * 100)
```

Or registered for a class that is not mine to change:

```gdscript
DataConverters.register(Texture2D, texture_to_values, values_to_texture)
```

The serializer asks in this order: a registered converter, the methods of the class, the default rules. This part is a proposal and not decided yet.

- Concept: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811)

## Editor: arrays and dictionaries in the Inspector

Right-click a typed array of objects or a dictionary in the Inspector:

- **Serialize As > JSON / CSV / INI / XML / YAML / TOML / Binary Layout:** a file dialog asks for the path; the file gets the record set shown above.
- **Deserialize From:** pick a file; its records fill the array or the dictionary.
- **Save In SQLite Database > Create New Table:** pick a database, enter the table name, check the columns, create and insert.
- **Save In SQLite Database > Insert Into Table:** pick a table whose columns match the variables of the entries; the entries are appended as rows.

A dictionary is written by what its values are:

- Values are objects (`Dictionary[StringName, Item]`): a list of records with a name each. Formats that nest use the key as the name of the entry (`"iron_sword": { ... }`, `[iron_sword]`); flat formats add a first column `key`.
- Values are simple (`Dictionary[String, int]`): one record in formats that nest (`{ "kills": 3, "deaths": 1 }`); two columns `key` and `value` in flat formats.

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

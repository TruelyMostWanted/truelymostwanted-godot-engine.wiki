# Planned 0.3.3, target 1: Array of records

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules). Other targets: [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) · [dictionary](Planned-0.3.3-Target-Dictionary) · [resource](Planned-0.3.3-Target-Resource) · [node](Planned-0.3.3-Target-Node).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [The classes](#the-classes)<br>
3\. [In code](#in-code)<br>
4\. [In the editor](#in-the-editor)<br>
5\. [The same two items in every format](#the-same-two-items-in-every-format)<br>
&emsp;5.1\. [JSON](#json)<br>
&emsp;5.2\. [YAML](#yaml)<br>
&emsp;5.3\. [TOML](#toml)<br>
&emsp;5.4\. [XML](#xml)<br>
&emsp;5.5\. [INI](#ini)<br>
&emsp;5.6\. [CSV](#csv)<br>
&emsp;5.7\. [SQLite](#sqlite)<br>
&emsp;5.8\. [Binary layout](#binary-layout)<br>
6\. [Requirements](#requirements)
<!-- /toc -->

## The goal

A typed array of flat objects becomes one table in every format and comes back as the same array. This is the most common case: the item list, the enemy list, the list of statistics.

The example: an `Item` with ten variables of different kinds, and an `Items` resource that holds the list.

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

## The classes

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

All three classes give the same files: `DisplayName` and `CATEGORY_WEAPON` become `display_name` and `weapon`.

## In code

The typed array carries the type, so the call that fills it needs no extra argument.

```gdscript
var text := JSONSerializer.serialize(items.entries)
var entries: Array[Item] = []
JSONDeserializer.deserialize_into(text, entries)

CSVSerializer.serialize_to_file("user://items.csv", items.entries)
CSVDeserializer.deserialize_from_file_into("user://items.csv", entries)
```

```csharp
string text = JsonSerializer.Serialize(items.Entries);
var entries = JsonDeserializer.Deserialize<Godot.Collections.Array<Item>>(text);

if (CsvDeserializer.TryDeserializeFromFile("user://items.csv", out Godot.Collections.Array<Item> fromFile, out DataResult result))
{
	GD.Print(fromFile.Count);
}
```

```cpp
String text = JSONSerializer::serialize(items->get_entries());
TypedArray<Item> entries;
Error error = JSONDeserializer::deserialize_into(text, entries);
```

## In the editor

Right-click the array in the Inspector, then **Serialize As** and a format. **Deserialize From** fills the array from a file.

![The right-click menu of a typed array](images/Planned-0.3.3/array-menu.png)

The result opens in the [Tables dock](Planned-Version-0.3.3#editor-tables-dock): one table, one row per item.

## The same two items in every format

### JSON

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

### YAML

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

### TOML

A TOML file is a table at the top, so the list needs a name. Here it is the file name, `items.toml` ([names in the file](Planned-0.3.3-Values-And-Rules#names-in-the-file)).

```toml
[[items]]
id = "iron_sword"
display_name = "Iron Sword"
category = "weapon"
price = 120
weight = 3.5
stackable = false
tint = "#c0c0c8ff"
tags = ["melee", "metal"]
icon = "res://icons/iron_sword.png"

[items.grid_size]
x = 1
y = 3

[[items]]
id = "health_potion"
display_name = "Health Potion"
category = "consumable"
price = 25
weight = 0.3
stackable = true
tint = "#e03c3cff"
tags = ["healing", "liquid"]
icon = "res://icons/health_potion.png"

[items.grid_size]
x = 1
y = 1
```

### XML

The top element takes the top-level name, here from `items.xml`; every record is a `record` element.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<items>
	<record id="iron_sword" display_name="Iron Sword" category="weapon" price="120" weight="3.5" stackable="false" tint="#c0c0c8ff" tags="melee,metal" icon="res://icons/iron_sword.png">
		<grid_size x="1" y="3"/>
	</record>
	<record id="health_potion" display_name="Health Potion" category="consumable" price="25" weight="0.3" stackable="true" tint="#e03c3cff" tags="healing,liquid" icon="res://icons/health_potion.png">
		<grid_size x="1" y="1"/>
	</record>
</items>
```

### INI

One section per record, numbered from 0. A value with parts takes one key per part; a list of simple values is one text.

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

### CSV

The first line holds the column names.

```csv
id,display_name,category,price,weight,stackable,tint,grid_size.x,grid_size.y,tags,icon
iron_sword,Iron Sword,weapon,120,3.5,false,#c0c0c8ff,1,3,"melee,metal",res://icons/iron_sword.png
health_potion,Health Potion,consumable,25,0.3,true,#e03c3cff,1,1,"healing,liquid",res://icons/health_potion.png
```

### SQLite

```gdscript
var options := SQLiteOptions.new()
options.key = "id"
SQLiteSerializer.serialize_to_table(db, "items", items.entries, options)   # creates the table when it is missing
SQLiteDeserializer.deserialize_table_into(db, "items", entries)
```

The key is named in the options or picked in the dialog; without one the table has no primary key. Names are always written in quotes.

```sql
CREATE TABLE "items" (
	"id" TEXT PRIMARY KEY,
	"display_name" TEXT,
	"category" TEXT,
	"price" INTEGER,
	"weight" REAL,
	"stackable" INTEGER,
	"tint" TEXT,
	"grid_size.x" INTEGER,
	"grid_size.y" INTEGER,
	"tags" TEXT,
	"icon" TEXT
);
```

| id | display_name | category | price | weight | stackable | tint | grid_size.x | grid_size.y | tags | icon |
|---|---|---|---|---|---|---|---|---|---|---|
| iron_sword | Iron Sword | weapon | 120 | 3.5 | 0 | #c0c0c8ff | 1 | 3 | melee,metal | res://icons/iron_sword.png |
| health_potion | Health Potion | consumable | 25 | 0.3 | 1 | #e03c3cff | 1 | 1 | healing,liquid | res://icons/health_potion.png |

### Binary layout

The file holds the bytes of the records and nothing else. A `BinaryLayout` outside of the file says which field has which type and size. It is built from the class and saved as a `.tres` next to the data.

```gdscript
var layout := BinaryLayout.create_from_class(Item)    # int: int64, float: float64, bool: uint8, enum: int32, Color: 4 bytes
layout.set_text_size("id", 24)                        # bytes; text has no size of its own
layout.set_text_size("display_name", 32)
layout.set_text_size("tags", 32)
layout.set_text_size("icon", 64)
BinaryRecordSerializer.serialize_to_file("user://items.bin", items.entries, layout)
BinaryRecordDeserializer.deserialize_from_file_into("user://items.bin", entries, layout)
```

- Numbers are little-endian. Text is UTF-8, filled with zero bytes up to its size.
- A text that is longer than its field stops the call with an error. With `layout.truncate = true` it is cut at a character border instead.
- A field can be made narrower in the layout (`int32` instead of `int64`); a value that does not fit stops the call with an error.
- The parts of a `Vector2i` are 32 bits in the engine, so they are `int32` here.

| Field | Stored as | Bytes |
|---|---|---|
| `id` | text (UTF-8) | 24 |
| `display_name` | text (UTF-8) | 32 |
| `category` | `int32` (number of the enum value) | 4 |
| `price` | `int64` | 8 |
| `weight` | `float64` | 8 |
| `stackable` | `uint8` | 1 |
| `tint` | 4 x `uint8` (red, green, blue, alpha) | 4 |
| `grid_size.x` | `int32` | 4 |
| `grid_size.y` | `int32` | 4 |
| `tags` | text (UTF-8) | 32 |
| `icon` | text (UTF-8) | 64 |
| | **one record** | **185** |

2 records are a file of 370 bytes.

The record count is the file size divided by the record size, so item 5000 is read with one jump.

## Requirements

| ID | Requirement |
|---|---|
| T1-1 | The two items of this page, written with `serialize_to_file()` to `items.<ending>` with default options (SQLite: key `id`; binary: the layout shown), give byte for byte the content shown on this page. |
| T1-2 | `deserialize_from_file_into()` of each of these files into an empty `Array[Item]` gives two items; for each of the ten variables `==` with the original is true (`tint` within 8 bits per channel). |
| T1-3 | The order of the records in the file is the order of the array; the order of the names is the order of the class. |
| T1-4 | An empty array gives a valid file: `[]` in JSON and YAML, only the column names in CSV, an empty table in SQLite, an empty file in INI, TOML and binary, an empty top element in XML. |
| T1-5 | Reading and writing 100,000 items by file meets P-3 and P-4 of [Performance and libraries](Planned-0.3.3-Performance-And-Libraries). |
| T1-6 | **Serialize As** in the editor writes the same bytes as `serialize_to_file()` with default options. **Deserialize From** replaces the content of the array and is undone with one Ctrl+Z. |

- Concepts: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826), menu [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821)

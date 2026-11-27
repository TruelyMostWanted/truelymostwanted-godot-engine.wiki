# XML

XML is the format for documents with attributes and for data exchanged with other systems: level files from a level editor, dialogue from a writing tool, feeds. A `.xml` file in your project loads as an `XML` resource, and `XMLElement` reads and changes its element tree. For writing very large files piece by piece, use [XMLWriter](Class-XMLWriter). For the other text formats, see [Text Serialization](Text-Serialization).

To follow along, open the folder [`xml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/xml) of the test project: `resources/level.xml` is the file of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [The data](#the-data)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Spawn the enemies of a level](#spawn-the-enemies-of-a-level)<br>
6\. [Save your own resource as XML](#save-your-own-resource-as-xml)<br>
7\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click `level.xml` in the FileSystem dock: it opens in the script editor with XML highlighting for tags, attributes, values, comments, CDATA and the `<?xml ...?>` declaration.

![level.xml in the script editor: declaration, comment, a level element with two spawn elements and a music element](images/XML/text-xml.png)

The file is checked while you type. Here the `/` of the second `<spawn>` is missing: the line where the parser notices it is marked, and the status line says which tag is not closed.

![level_bad.xml with line 7 marked and the status line "Line 7: </level> does not close <spawn> (line 5)."](images/XML/text-xml-error.png)

Select the file once instead, and the Inspector shows the summary `XML: Root element <level>, 3 child nodes`, the parse status and the document as a tree of elements: the tag is the key, attributes are children named `@name`, text between elements is `#text`, and an element shows its text, or its attributes when it has no text. The stored `data` (the root element as a `Dictionary` with `name`, `attributes`, `children` and `text`) is hidden; **Raw Properties** shows it. More in [Data File Inspector](Data-File-Inspector).

![Inspector of level.xml: summary XML: Root element <level>, 3 child nodes, and a tree with level opened to @name Forest, @time 120, two spawn elements and music forest.ogg](images/XML/insp-xml.png)

## The data

`XML` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is the `Dictionary` of the root element; every element has these keys:

| Key | Value |
|---|---|
| `name` | The tag name. |
| `attributes` | A `Dictionary` of attribute name to value; values are always `String`s. |
| `children` | Child elements (`Dictionary`) and text (`String`) in document order, so `<p>Hello <b>big</b> world</p>` keeps its order. |
| `text` | The direct text of the element, joined. |

You rarely touch these dictionaries. `get_root()` returns an [XMLElement](Class-XMLElement), a light view of an element: reads show the tree, writes (`name`, `text`, `set_attribute()`, `add_child()`, `remove_child()`) change it. `find_first(path)` and `find_all(path)` take element names separated by `/`, relative to the root (`"spawn"`, `"items/item"`). In C#, the classes are `Xml` and `XmlElement`.

## The file

The `level.xml` of this page:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Level 1 of the forest world -->
<level name="Forest" time="120">
	<spawn enemy="goblin" x="4" y="2"/>
	<spawn enemy="orc" x="9" y="5"/>
	<music>forest.ogg</music>
</level>
```

Indentation between elements is not text. Comments, the declaration and processing instructions are not part of `data`; they survive a save only while the file is unchanged.

## Using the API

**GDScript**
```gdscript
var level := load("res://xml/resources/level.xml") as XML
var root := level.get_root()
print(root.get_attribute("name")) # Prints Forest
print(level.find_first("music").text) # Prints forest.ogg
for spawn in level.find_all("spawn"):
	print(spawn.get_attribute("enemy"), " at ", spawn.get_attribute("x"), ",", spawn.get_attribute("y"))
```

**C#**
```csharp
var level = GD.Load<Xml>("res://xml/resources/level.xml");
Godot.XmlElement root = level.GetRoot();
GD.Print(root.GetAttribute("name")); // Prints Forest
GD.Print(level.FindFirst("music").Text); // Prints forest.ogg
foreach (Godot.XmlElement spawn in level.FindAll("spawn"))
    GD.Print(spawn.GetAttribute("enemy"), " at ", spawn.GetAttribute("x"), ",", spawn.GetAttribute("y"));
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/xml.hpp>
#include <godot_cpp/classes/xml_element.hpp>

Ref<XML> level = ResourceLoader::get_singleton()->load("res://xml/resources/level.xml");
Ref<XMLElement> root = level->get_root();
UtilityFunctions::print(root->get_attribute("name")); // Prints Forest
UtilityFunctions::print(level->find_first("music")->get_text()); // Prints forest.ogg
TypedArray<XMLElement> spawns = level->find_all("spawn");
for (int i = 0; i < spawns.size(); i++) {
	Ref<XMLElement> spawn = spawns[i];
	UtilityFunctions::print(spawn->get_attribute("enemy"), " at ", spawn->get_attribute("x"), ",", spawn->get_attribute("y"));
}
```

`XMLElement` clashes with `System.Xml.XmlElement` in C# when both namespaces are imported: write `Godot.XmlElement`, or add `using GodotXmlElement = Godot.XmlElement;`.

Build a document in code with `create_root()`, then save it. Writes drop the kept text, so comments are lost on the next save.

**GDScript**
```gdscript
var save := XML.new()
var root := save.create_root("level")
root.set_attribute("name", "Custom")
var spawn := XMLElement.new()
spawn.name = "spawn"
spawn.set_attribute("enemy", "slime")
root.add_child(spawn)
save.save("user://custom_level.xml")
```

**C#**
```csharp
var save = new Xml();
Godot.XmlElement root = save.CreateRoot("level");
root.SetAttribute("name", "Custom");
var spawn = new Godot.XmlElement { Name = "spawn" };
spawn.SetAttribute("enemy", "slime");
root.AddChild(spawn);
save.Save("user://custom_level.xml");
```

**C++ (GDExtension)**
```cpp
Ref<XML> save;
save.instantiate();
Ref<XMLElement> root = save->create_root("level");
root->set_attribute("name", "Custom");
Ref<XMLElement> spawn;
spawn.instantiate();
spawn->set_name("spawn");
spawn->set_attribute("enemy", "slime");
root->add_child(spawn);
save->save("user://custom_level.xml");
```

`user://custom_level.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<level name="Custom">
  <spawn enemy="slime"/>
</level>
```

`xml_declaration = false` in [SerializerOptions](Class-SerializerOptions) leaves out the first line. `XML.parse_string(text)` and `XML.stringify(data)` convert text and element dictionaries without an instance.

## Spawn the enemies of a level

Attributes are `String`s; convert them where you use them.

**GDScript**
```gdscript
extends Node2D

@export var level: XML # Drag level.xml from the FileSystem dock.
@export var enemy_scenes: Dictionary[String, PackedScene] # "goblin" -> goblin.tscn

func _ready() -> void:
	for spawn in level.find_all("spawn"):
		var enemy := enemy_scenes[spawn.get_attribute("enemy")].instantiate() as Node2D
		enemy.position = Vector2(spawn.get_attribute("x").to_int(), spawn.get_attribute("y").to_int()) * 16
		add_child(enemy)
```

**C#**
```csharp
using Godot;

public partial class Level : Node2D
{
    [Export] public Xml LevelFile { get; set; }
    [Export] public Godot.Collections.Dictionary<string, PackedScene> EnemyScenes { get; set; }

    public override void _Ready()
    {
        foreach (Godot.XmlElement spawn in LevelFile.FindAll("spawn"))
        {
            var enemy = EnemyScenes[spawn.GetAttribute("enemy")].Instantiate<Node2D>();
            enemy.Position = new Vector2(spawn.GetAttribute("x").ToInt(), spawn.GetAttribute("y").ToInt()) * 16;
            AddChild(enemy);
        }
    }
}
```

**C++ (GDExtension)**
```cpp
void Level::_ready() {
	TypedArray<XMLElement> spawns = level->find_all("spawn");
	for (int i = 0; i < spawns.size(); i++) {
		Ref<XMLElement> spawn = spawns[i];
		Ref<PackedScene> scene = enemy_scenes[spawn->get_attribute("enemy")];
		Node2D *enemy = Object::cast_to<Node2D>(scene->instantiate());
		enemy->set_position(Vector2(spawn->get_attribute("x").to_int(), spawn->get_attribute("y").to_int()) * 16);
		add_child(enemy);
	}
}
```

To catch a typo such as `x="four"` before the level runs, check the file with a [data schema](Data-Schemas#validate-xml).

## Save your own resource as XML

Any `Resource` can be saved as XML: `<resource type="Item">` with one child element per stored property. Values that would read back as another type get a `kind` attribute (`<code kind="string">007</code>`). Such a file loads back as your class, not as `XML`.

**GDScript**
```gdscript
ResourceSaver.save(sword, "user://sword.xml") # sword is an Item (class_name Item extends Resource)
var loaded := load("user://sword.xml") as Item
var text := XML.serialize(sword)
```

**C#**
```csharp
ResourceSaver.Save(sword, "user://sword.xml");
var loaded = GD.Load<Item>("user://sword.xml");
string text = Xml.Serialize(sword);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(sword, "user://sword.xml");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.xml");
String text = XML::serialize(sword);
```

`user://sword.xml` (the `Item` class is in [Text Serialization](Text-Serialization#compare-the-formats)):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<resource type="Item" format_version="1">
  <name>Sword</name>
  <count>1</count>
  <weight>0.5</weight>
  <rarity>Epic</rarity>
  <offset kind="array">0.5, -2.0</offset>
  <code kind="string">007</code>
</resource>
```

A nested resource is a child element with its properties, and gets a `type` attribute only when its class differs from the declared type. Arrays are `<items kind="array">` with one `<item>` per element; a dictionary key that is not a valid tag becomes `<entry key="...">`.

## Further

- **Limits:** the whole document is kept in memory as dictionaries; for huge files use [XMLParser](https://docs.godotengine.org/en/stable/classes/class_xmlparser.html) to read and [XMLWriter](Class-XMLWriter) to write. Comments, the declaration and processing instructions are not part of `data`.
- **Platforms:** all, including the Web export: pure parsing code, no threads. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web).
- **Related:** [Data Schemas](Data-Schemas), [Text Serialization](Text-Serialization).
- Class reference: [XML](Class-XML), [XMLElement](Class-XMLElement), [XMLWriter](Class-XMLWriter), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions).
- Test project: [`xml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/xml)

Issues: #5, #73, #268, #278

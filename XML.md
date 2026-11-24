# XML

XML is the format for documents with nested elements, attributes and mixed text: tool configuration, markup, data exchanged with other systems. The class `XML` reads any XML document into plain data and writes it again, and saves any `Resource` as an `.xml` file. Unlike JSON, XML keeps `int`, `float`, `bool` and `String` apart.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a resource as XML](#save-a-resource-as-xml)<br>
3\. [Read an XML document](#read-an-xml-document)<br>
4\. [Write an XML element](#write-an-xml-element)<br>
5\. [Write XML on one line](#write-xml-on-one-line)<br>
6\. [Reference](#reference)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A document becomes a tree of `Dictionary`s. Every element has `"name"` (the tag), `"attributes"` (a `Dictionary` of `String`s), `"children"` (elements and text in document order, so `<p>Hello <b>big</b> world</p>` keeps its order) and `"text"` (its direct text). A resource is written as `<resource type="Item">` with one child element per stored property. Values that would read as another type get a `kind` attribute (`<code kind="string">007</code>`). For writing large documents piece by piece, use [`XMLWriter`](Class-XMLWriter). In C#, the class is called `Xml`.

Full API: [XML](Class-XML), [XMLWriter](Class-XMLWriter), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a resource as XML

**GDScript**
```gdscript
ResourceSaver.save(sword, "user://sword.xml")
var loaded := load("user://sword.xml") as Item

var text := XML.serialize(sword)
var copy := XML.deserialize(text) as Item
```

**C#**
```csharp
ResourceSaver.Save(sword, "user://sword.xml");
var loaded = GD.Load<Item>("user://sword.xml");

string text = Xml.Serialize(sword);
var copy = (Item)Xml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(sword, "user://sword.xml");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.xml");

String text = XML::serialize(sword);
Ref<Item> copy = XML::deserialize(text);
```

`user://sword.xml` (the `Item` class is shown in [Text Serialization](Text-Serialization#compare-the-output-of-the-formats)):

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

A larger resource with a nested `Item`, an `Array[Item]` and dictionaries:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<resource type="Inventory" format_version="1">
  <owner_name>Ada</owner_name>
  <gold>250</gold>
  <tint>#ff0000ff</tint>
  <main_hand>
    <name>Sword</name>
    <count>1</count>
    <weight>0.5</weight>
    <rarity>Epic</rarity>
    <offset kind="array">0.5, -2.0</offset>
    <code kind="string">007</code>
  </main_hand>
  <items kind="array">
    <item>
      <name>Potion</name>
      <count>3</count>
      <weight>0.5</weight>
      <rarity>Common</rarity>
      <offset kind="array">0.0, 0.0</offset>
      <code/>
    </item>
  </items>
  <scores>
    <ann>10</ann>
    <entry key="my key">20</entry>
  </scores>
  <notes>
    <lives>3</lives>
    <ratio>1.0</ratio>
  </notes>
  <anything kind="array">
    <item>1</item>
    <item kind="string">3</item>
    <item kind="null"/>
  </anything>
</resource>
```

A nested resource gets a `type` attribute only when its class differs from the declared type. A dictionary key that is not a valid tag becomes `<entry key="...">`.

## Read an XML document

`parse()` returns `OK` or an error with its line. Indentation between elements is dropped, CDATA becomes text, and comments are skipped.

**GDScript**
```gdscript
var xml := XML.new()
if xml.parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK:
	var root := xml.get_data()
	print(root["attributes"]["width"]) # Prints 1280
	print(root["children"][0]["text"]) # Prints Game
else:
	print(xml.get_error_message())
```

**C#**
```csharp
var xml = new Xml();
if (xml.Parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == Error.Ok)
{
    var root = xml.GetData();
    GD.Print(root["attributes"].AsGodotDictionary()["width"]); // Prints 1280
    GD.Print(root["children"].AsGodotArray()[0].AsGodotDictionary()["text"]); // Prints Game
}
else
{
    GD.Print(xml.GetErrorMessage());
}
```

**C++ (GDExtension)**
```cpp
Ref<XML> xml;
xml.instantiate();
if (xml->parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK) {
	Dictionary root = xml->get_data();
	Dictionary attributes = root["attributes"];
	UtilityFunctions::print(attributes["width"]); // Prints 1280
} else {
	UtilityFunctions::print(xml->get_error_message());
}
```

For `<a>\n<b></a>`, `get_error_message()` returns `Line 2: </a> does not close <b> (line 2).`

## Write an XML element

`stringify()` writes such a tree; special characters are escaped. `xml_declaration = false` leaves out the `<?xml ...?>` line.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.xml_declaration = false
print(XML.stringify({ "name": "note", "attributes": { "to": "Ann" }, "text": "Hi & bye" }, options))
# Prints <note to="Ann">Hi &amp; bye</note>
```

**C#**
```csharp
var note = new Godot.Collections.Dictionary
{
    { "name", "note" },
    { "attributes", new Godot.Collections.Dictionary { { "to", "Ann" } } },
    { "text", "Hi & bye" },
};
GD.Print(Xml.Stringify(note, new SerializerOptions { XmlDeclaration = false }));
// Prints <note to="Ann">Hi &amp; bye</note>
```

**C++ (GDExtension)**
```cpp
Dictionary attributes;
attributes["to"] = "Ann";
Dictionary note;
note["name"] = "note";
note["attributes"] = attributes;
note["text"] = "Hi & bye";
Ref<SerializerOptions> options;
options.instantiate();
options->set_xml_declaration(false);
UtilityFunctions::print(XML::stringify(note, options)); // Prints <note to="Ann">Hi &amp; bye</note>
```

`XML.parse_string(XML.stringify(data))` returns `data` again.

## Write XML on one line

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.xml_declaration = false
print(XML.serialize(sword, options))
```

**C#**
```csharp
GD.Print(Xml.Serialize(sword, new SerializerOptions { Indent = "", XmlDeclaration = false }));
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_xml_declaration(false);
UtilityFunctions::print(XML::serialize(sword, options));
```

Output:

```xml
<resource type="Item" format_version="1"><name>Sword</name><count>1</count><weight>0.5</weight><rarity>Epic</rarity><offset kind="array">0.5, -2.0</offset><code kind="string">007</code></resource>
```

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(text)` | Static: text to element `Dictionary`. |
| `stringify(data, options)` | Static: element `Dictionary` to text. |
| `parse(text)` | Instance: returns `OK` or an error; then `get_data()`, `get_error_line()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK.

## Limitations

- Namespaces, DTDs and schemas are ignored; prefixed names such as `svg:rect` are kept as they are.
- Comments are lost when a file is written again.
- The whole document is held in memory as a tree.

Issues: #68, #73

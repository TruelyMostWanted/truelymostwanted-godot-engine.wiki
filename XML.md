# XML

XML is the format for documents with nested structure, attributes and mixed text: tool configuration, markup, data exchanged with other systems. It keeps `int`, `float`, `bool` and `String` apart and allows comments written by hand. It is built into the engine (class `XML`, writer `XMLWriter`); the enum value is `ResourceTextSerializer.FORMAT_XML`, options are a [`SerializerOptions`](Class-SerializerOptions) resource.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Plain data: parse and stringify](#plain-data-parse-and-stringify)<br>
3\. [Resources: serialize and deserialize](#resources-serialize-and-deserialize)<br>
4\. [The file that is written](#the-file-that-is-written)<br>
5\. [Options](#options)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
ResourceSaver.save(inventory, "user://inventory.xml") # the extension selects XML
var loaded := ResourceLoader.load("user://inventory.xml") as Inventory

var text := XML.serialize(inventory)
var copy := XML.deserialize(text) as Inventory
```

**C#**
```csharp
ResourceSaver.Save(inventory, "user://inventory.xml");
var loaded = ResourceLoader.Load<Inventory>("user://inventory.xml");

string text = Xml.Serialize(inventory);
var copy = (Inventory)Xml.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(inventory, "user://inventory.xml");
Ref<Inventory> loaded = ResourceLoader::get_singleton()->load("user://inventory.xml");

String text = XML::serialize(inventory);
Ref<Inventory> copy = XML::deserialize(text);
```

## Plain data: parse and stringify

Any XML text is read as a tree of `Dictionary`s. Every element has `"name"` (tag), `"attributes"` (`Dictionary` of `String`s), `"children"` (elements and text in document order, so `<p>Hello <b>big</b> world</p>` stays in order) and `"text"` (the direct text joined). Indentation between elements is dropped, CDATA becomes text, comments and the declaration are skipped. `XML.stringify()` writes such a tree again; `XML.parse_string(XML.stringify(data)) == data`.

**GDScript**
```gdscript
var xml := XML.new()
if xml.parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK:
	var root := xml.get_data()
	print(root["attributes"]["width"]) # Prints 1280
	print(root["children"][0]["text"]) # Prints Game
else:
	print(xml.get_error_message()) # "Line 2: ..."; get_error_line() returns the line alone.

var options := SerializerOptions.new()
options.xml_declaration = false
print(XML.stringify({ "name": "note", "attributes": { "to": "Ann" }, "text": "Hi & bye" }, options))
# Prints <note to="Ann">Hi &amp; bye</note>
```

**C#**
```csharp
var xml = new Xml();
if (xml.Parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == Error.Ok)
{
    var root = xml.GetData();
    GD.Print(root["attributes"].AsGodotDictionary()["width"]); // Prints 1280
}
else
{
    GD.Print(xml.GetErrorMessage());
}

var note = new Godot.Collections.Dictionary
{
    { "name", "note" },
    { "attributes", new Godot.Collections.Dictionary { { "to", "Ann" } } },
    { "text", "Hi & bye" },
};
GD.Print(Xml.Stringify(note, new SerializerOptions { XmlDeclaration = false })); // Prints <note to="Ann">Hi &amp; bye</note>
```

**C++ (GDExtension)**
```cpp
Ref<XML> xml;
xml.instantiate();
if (xml->parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK) {
	Dictionary root = xml->get_data();
	Dictionary attributes = root["attributes"];
	UtilityFunctions::print(attributes["width"]); // Prints 1280
}
```

Errors (with line): end tag does not match, element not closed, no or a second root element. For streaming output without building a tree, see [`XMLWriter`](Class-XMLWriter).

## Resources: serialize and deserialize

`XML.serialize(resource, options)` writes `<resource type="Class" format_version="1">` with one child element per stored property; `XML.deserialize(text, type_hint, options)` reads it. Both give exactly what `ResourceSaver`/`ResourceLoader` use for `.xml` files. Other XML files are left to other loaders; with a type hint, any root element is read as that class.

## The file that is written

For an `Inventory` with a nested `Item`, an `Array[Item]`, typed and untyped dictionaries and a `Variant` array:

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

| Value | XML |
|---|---|
| `String` | `<name>Sword</name>`; text that reads as a number or boolean gets `kind="string"`; empty is `<code/>` |
| `int`, `float`, `bool` | `<gold>250</gold>`, `<ratio>1.0</ratio>`, `<flag>true</flag>` |
| enum | the name (`enums_as_names = false` writes `5`) |
| `Color` | `<tint>#ff0000ff</tint>` |
| vectors, rects, packed number arrays | `<offset kind="array">0.5, -2.0</offset>` |
| nested resource, `Dictionary` | one child element per key; a key that is not an XML name: `<entry key="my key">` |
| `null` | `<icon kind="null"/>` |

A nested resource has a `type` attribute only if its class differs from the declared type.

## Options

| Option | Effect on XML |
|---|---|
| `indent` | `"  "` by default; `""` writes one line |
| `xml_declaration` | `false` omits `<?xml version="1.0" encoding="UTF-8"?>` |
| `sort_keys` | attributes in alphabetical order |
| `enums_as_names`, `include_type_marker`, `defaults`, `full_precision_floats` | as for every format; without the marker, reading needs a `type_hint` |

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.xml_declaration = false
options.indent = ""
var text := XML.serialize(inventory, options)
```

**C#**
```csharp
string text = Xml.Serialize(inventory, new SerializerOptions { XmlDeclaration = false, Indent = "" });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_xml_declaration(false);
options->set_indent("");
String text = XML::serialize(inventory, options);
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- Namespaces, DTDs and schemas are ignored; prefixed names such as `svg:rect` are kept as they are.
- Comments and the declaration are skipped when reading and lost when written again.
- The whole document is held in memory as a tree.

Overview of all formats: [Text Serialization](Text-Serialization). Classes: [XML](Class-XML), [XMLWriter](Class-XMLWriter), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #68 (also #73)

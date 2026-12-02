# XML

**Inherits:** [TextDataFormat](Class-TextDataFormat) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes XML as dictionaries, and any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) as XML.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum CellMarkup](#enum-cellmarkup)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [cell_style](#cell_style)<br>
&emsp;6.2\. [declaration](#declaration)<br>
&emsp;6.3\. [indent](#indent)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [create_root](#create_root)<br>
&emsp;7.2\. [deserialize](#deserialize)<br>
&emsp;7.3\. [find_all](#find_all)<br>
&emsp;7.4\. [find_first](#find_first)<br>
&emsp;7.5\. [get_root](#get_root)<br>
&emsp;7.6\. [parse_string](#parse_string)<br>
&emsp;7.7\. [serialize](#serialize)<br>
&emsp;7.8\. [stringify](#stringify)
<!-- /toc -->

## Description

`XML` converts XML documents to [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) trees and back, with [XMLElement](Class-XMLElement) views to read and change the tree. Parsing, errors, [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) come from [TextDataFormat](Class-TextDataFormat); `parse_string()` and `stringify()` work on data without an instance, `serialize()` and `deserialize()` on resources.

A document is read into the [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of its root element. Every element is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with these keys:

- `"name"`: the tag name ([String](https://docs.godotengine.org/en/stable/classes/class_string.html)).
- `"attributes"`: a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of attribute name to value (both [String](https://docs.godotengine.org/en/stable/classes/class_string.html)).
- `"children"`: an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) of child elements ([Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) and text nodes ([String](https://docs.godotengine.org/en/stable/classes/class_string.html)), in document order. This keeps mixed content such as `<p>Hello <b>big</b> world</p>` in order.
- `"text"`: the text of the direct children joined together, for convenience.

**GDScript**
```gdscript
var xml = XML.new()
if xml.parse("<window width=\"1280\"><title>Game</title></window>") == OK:
	var root = xml.get_data()
	print(root["attributes"]["width"]) # Prints 1280
	print(root["children"][0]["text"]) # Prints Game
else:
	print(xml.get_error_message()) # For example "Line 2: ..."; the line alone is xml.get_error_line().

var element = { "name": "note", "attributes": { "to": "Ann" }, "text": "Hi" }
print(XML.stringify(element)) # Prints the declaration and <note to="Ann">Hi</note>
```

**C#**
```csharp
var xml = new Xml();
if (xml.Parse("<window width=\"1280\"><title>Game</title></window>") == Error.Ok)
{
	var root = xml.GetData();
	GD.Print(root["attributes"].AsGodotDictionary()["width"]); // Prints 1280
	GD.Print(root["children"].AsGodotArray()[0].AsGodotDictionary()["text"]); // Prints Game
}
else
{
	GD.Print(xml.GetErrorMessage()); // For example "Line 2: ..."; the line alone is xml.GetErrorLine().
}

var element = new Godot.Collections.Dictionary
{
	{ "name", "note" },
	{ "attributes", new Godot.Collections.Dictionary { { "to", "Ann" } } },
	{ "text", "Hi" },
};
GD.Print(Xml.Stringify(element));
```

**C++ (GDExtension)**
```cpp
Ref<XML> xml;
xml.instantiate();
if (xml->parse("<window width=\"1280\"><title>Game</title></window>") == OK) {
	Dictionary root = xml->get_data();
	Dictionary attributes = root["attributes"];
	UtilityFunctions::print(attributes["width"]); // Prints 1280
} else {
	UtilityFunctions::print(xml->get_error_message());
}

Dictionary element;
element["name"] = "note";
element["text"] = "Hi";
UtilityFunctions::print(XML::stringify(element));
```

**Round trip:** reading drops whitespace-only text between elements (indentation), but keeps CDATA sections as text. Writing puts whitespace-only text into CDATA and writes an element that contains text on one line, so no indentation becomes part of the text. Therefore `XML.parse_string(XML.stringify(data)) == data` for all data returned by `parse_string()`. Adjacent text nodes are joined into one [String](https://docs.godotengine.org/en/stable/classes/class_string.html). Comments, processing instructions and the XML declaration are not kept.

**Resource and files:** `XML` is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) (see [TextDataFormat](Class-TextDataFormat)). `load("res://x.xml")` of a plain file returns an instance, while files with a `$type` marker load as the serialized resource. Plain files load with the project default options. The instance methods [`TextDataFormat.load()`](Class-TextDataFormat#load) and [`TextDataFormat.save()`](Class-TextDataFormat#save) work like `ConfigFile.load()` and `ConfigFile.save()`: they do not use the resource cache and do not set `Resource.resource_path`. In exported games `res://` is read-only, so save to `user://`.

**Changes:** changing the data ([`TextDataFormat.data`](Class-TextDataFormat#data) in the inspector, [`TextDataFormat.data`](Class-TextDataFormat#data), [XMLElement](Class-XMLElement) writes) drops the kept parsed text, so comments and formatting of the file are lost on the next save. The format properties set to `null` use the project settings.

**Tree and elements:** [`TextDataFormat.data`](Class-TextDataFormat#data) is the element [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) tree, stored once. `get_root()` returns an [XMLElement](Class-XMLElement), a lazy view of the root element that is created on first use; writes through an [XMLElement](Class-XMLElement) change the tree. Paths of `find_first()` and `find_all()` are element names separated by `/`, relative to the root element (`"items/item"`; the root's own name is not part of the path).

**GDScript**
```gdscript
var xml = XML.new()
xml.parse("<shop><item id=\"1\">Sword</item><item id=\"2\">Shield</item></shop>")
for item in xml.find_all("item"):
	print(item.get_attribute("id"), " ", item.text) # Prints "1 Sword", then "2 Shield"
xml.find_first("item").text = "Axe" # Changes the tree; comments and formatting are lost on save.
```

**C#**
```csharp
var xml = new Xml();
xml.Parse("<shop><item id=\"1\">Sword</item><item id=\"2\">Shield</item></shop>");
foreach (var item in xml.FindAll("item"))
{
	GD.Print(item.GetAttribute("id"), " ", item.Text); // Prints "1 Sword", then "2 Shield"
}
xml.FindFirst("item").Text = "Axe";
```

**Note:** The whole file is kept in memory as dictionaries. For huge files use [XMLParser](https://docs.godotengine.org/en/stable/classes/class_xmlparser.html) to read and [XMLWriter](Class-XMLWriter) to write.

**Note:** In C# the class is `XmlElement`, which clashes with `System.Xml.XmlElement` when both namespaces are imported. Use the qualified name `Godot.XmlElement`.

**Note:** The static methods can be called from any thread. An `XML` instance should be used by one thread at a time.

## Tutorials

- [Guide: XML](XML)
- [XMLWriter](Class-XMLWriter) for writing large documents piece by piece

## Properties

| Type | Name | Default |
|---|---|---|
| `CellMarkup` | [cell_style](#cell_style) | `0` |
| `bool` | [declaration](#declaration) | `true` |
| `String` | [indent](#indent) | `"  "` |

## Methods

| Return | Signature |
|---|---|
| `XMLElement` | [create_root](#create_root)(name: `String`) |
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static |
| `XMLElement[]` | [find_all](#find_all)(path: `String`) |
| `XMLElement` | [find_first](#find_first)(path: `String`) |
| `XMLElement` | [get_root](#get_root)() |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static |
| `String` | [stringify](#stringify)(data: `Dictionary`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static |

## Enumerations

### enum CellMarkup

| Constant | Value | Description |
|---|---|---|
| `CELL_MARKUP_ELEMENTS` | 0 | One child element per cell. |
| `CELL_MARKUP_ATTRIBUTES` | 1 | One attribute per cell. |
| `CELL_MARKUP_MAX` | 2 | Represents the size of the `CellMarkup` enum. |

## Property Descriptions

### cell_style
`CellMarkup` **cell_style** = `0`
- `void set_cell_style(value: CellMarkup)`
- `CellMarkup get_cell_style()`

How `DataTable.to_text()` writes the cells of a row: `CELL_MARKUP_ELEMENTS` one child element per cell (`<Item><Id>1</Id></Item>`), `CELL_MARKUP_ATTRIBUTES` one attribute per cell (`<Item Id="1"/>`). Readers accept both.

### declaration
`bool` **declaration** = `true`
- `void set_declaration(value: bool)`
- `bool has_declaration()`

If `true`, the text starts with `<?xml version="1.0" encoding="UTF-8"?>`. Both are read.

### indent
`String` **indent** = `"  "`
- `void set_indent(value: String)`
- `String get_indent()`

The indentation of one level. An empty string writes the XML without line breaks.

## Method Descriptions

### create_root
`XMLElement` **create_root**(name: `String`)

Replaces the data with a new, empty root element named `name` and returns it. Drops the kept parsed text.

### deserialize
`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static

Creates a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) from XML `text` written by `serialize()`. The class comes from the attribute `type` of the root element, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_XML, type_hint, options)`.

`format`: A [XML](Class-XML) whose properties set the text, for example `XML.declaration`; `null` uses the project settings.

### find_all
`XMLElement[]` **find_all**(path: `String`)

Returns all elements that match `path`: element names separated by `/`, relative to the root element. Returns an empty array if there is no root or no match.

### find_first
`XMLElement` **find_first**(path: `String`)

Returns the first element that matches `path`: element names separated by `/`, relative to the root element. Returns `null` if there is no root or no match.

### get_root
`XMLElement` **get_root**()

Returns the root element as an [XMLElement](Class-XMLElement) view, or `null` if the document has no root. The view is created on first use and shares the tree: writes through it change [`TextDataFormat.data`](Class-TextDataFormat#data).

### parse_string
`Dictionary` **parse_string**(text: `String`) static

Parses the XML document `text` and returns its root element. Returns an empty [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) and prints the error if the text can't be read. Use [`TextDataFormat.parse()`](Class-TextDataFormat#parse) for the error details.

### serialize
`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static

Returns `resource` as XML text, with its stored properties, sub-resources and the type marker (attribute `type` of the root element `<resource>`). `null` `options` uses the project settings `filesystem/resources/text_formats/*`. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_XML, options)`.

**Note:** `stringify()` writes element dictionaries; use `serialize()` for resources.

`format`: A [XML](Class-XML) whose properties set the text, for example `XML.declaration`; `null` uses the project settings.

### stringify
`String` **stringify**(data: `Dictionary`, options: `SerializerOptions` = `null`, format: `XML` = `null`) static

Writes the element [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) `data` (see the class description) as an XML document. Without `"children"`, the [String](https://docs.godotengine.org/en/stable/classes/class_string.html) in `"text"` is the content. `options` sets the indentation ([`XML.indent`](#indent)), the declaration ([`XML.declaration`](#declaration)) and the attribute order ([`SerializerOptions.sort_keys`](Class-SerializerOptions#sort_keys)); `null` uses the project settings. Attribute values and text that are not [String](https://docs.godotengine.org/en/stable/classes/class_string.html)s are converted with `str()`. Returns an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and prints an error if an element has no valid `"name"`, an attribute name is invalid or a child is neither a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) nor text.

`format`: A [XML](Class-XML) whose properties set the text, for example `XML.declaration`; `null` uses the project settings.

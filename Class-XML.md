# XML

**Inherits:** `RefCounted`

Reads and writes XML as dictionaries, and any `Resource` as XML.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [get_data](#get_data)<br>
&emsp;4.3\. [get_error_line](#get_error_line)<br>
&emsp;4.4\. [get_error_message](#get_error_message)<br>
&emsp;4.5\. [parse](#parse)<br>
&emsp;4.6\. [parse_string](#parse_string)<br>
&emsp;4.7\. [serialize](#serialize)<br>
&emsp;4.8\. [stringify](#stringify)
<!-- /toc -->

## Description

`XML` converts XML documents to `Dictionary` trees and back, with the same API as `JSON` and [TOML](Class-TOML): [parse](#parse) (with error details), [parse_string](#parse_string) and [stringify](#stringify) for data, [serialize](#serialize) and [deserialize](#deserialize) for resources. It is part of core; no module is needed.

A document is read into the `Dictionary` of its root element. Every element is a `Dictionary` with these keys:

| Key | Type | Content |
|---|---|---|
| `"name"` | `String` | the tag name |
| `"attributes"` | `Dictionary` | attribute name to value (both `String`) |
| `"children"` | `Array` | child elements (`Dictionary`) and text nodes (`String`) in document order, so mixed content such as `<p>Hello <b>big</b> world</p>` stays in order |
| `"text"` | `String` | the text of the direct children joined together, for convenience |

In C# the class is called `Xml`.

**GDScript**
```gdscript
var xml := XML.new()
if xml.parse("<window width=\"1280\"><title>Game</title></window>") == OK:
	var root := xml.get_data()
	print(root["attributes"]["width"]) # Prints 1280
	print(root["children"][0]["text"]) # Prints Game
else:
	print(xml.get_error_message()) # For example "Line 2: ..."

var element := { "name": "note", "attributes": { "to": "Ann" }, "text": "Hi" }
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
    GD.Print(xml.GetErrorMessage()); // For example "Line 2: ..."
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

**Round trip:** reading drops whitespace-only text between elements (indentation) but keeps CDATA sections as text. Writing puts whitespace-only text into CDATA and writes an element that contains text on one line, so no indentation becomes part of the text. Therefore `XML.parse_string(XML.stringify(data)) == data` for all data returned by [parse_string](#parse_string). Adjacent text nodes are joined into one `String`. Comments, processing instructions and the XML declaration are not kept.

**Note:** The static methods can be called from any thread. An `XML` instance should be used by one thread at a time.

## Tutorials

- [Guide: Text serialization, format classes](Text-Serialization#read-plain-data-with-the-format-classes)
- [XMLWriter](Class-XMLWriter) for writing large documents piece by piece

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `Dictionary` | [get_data](#get_data)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `Error` | [parse](#parse)(text: `String`) |
| `Dictionary` | [parse_string](#parse_string)(text: `String`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `String` | [stringify](#stringify)(data: `Dictionary`, options: `SerializerOptions` = `null`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a `Resource` from XML `text` written by [serialize](#serialize). The class comes from the attribute `type` of the root element, or from `type_hint`. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_XML, type_hint, options)`.

**GDScript**
```gdscript
var settings := XML.deserialize(text, &"AudioSettings") as AudioSettings
```

**C#**
```csharp
var settings = (AudioSettings)Xml.Deserialize(text, "AudioSettings");
```

**C++ (GDExtension)**
```cpp
Ref<AudioSettings> settings = XML::deserialize(text, "AudioSettings");
```

### get_data

`Dictionary` **get_data**() const

Returns the root element read by the last successful call to [parse](#parse), or an empty `Dictionary`.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last call to [parse](#parse), or `0` if it succeeded.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last call to [parse](#parse), or an empty `String` if it succeeded. The message starts with the position, for example `Line 3: </a> does not close <b> (line 2).`

### parse

`Error` **parse**(text: `String`)

Parses the XML document `text`. Returns `OK` and stores the root element for [get_data](#get_data), or `ERR_PARSE_ERROR` and stores the error for [get_error_line](#get_error_line) and [get_error_message](#get_error_message). Errors are an empty text, a document without or with more than one root element, an element that is not closed and an end tag that does not match.

| Text | Error line |
|---|---|
| `<a>\n<b>\n</a>` | 3 (the end tag `</a>` does not close `<b>`) |
| `<a>\n<b/>` | 1 (`<a>` is not closed) |
| `<a/>\n<b/>` | 2 (second root element) |

### parse_string

`Dictionary` **parse_string**(text: `String`) static

Parses the XML document `text` and returns its root element. Returns an empty `Dictionary` and prints the error if the text can't be read. Use [parse](#parse) for the error details.

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns `resource` as XML text, with its stored properties, sub-resources and the type marker (attribute `type` of the root element `<resource>`). `null` options use the project settings `filesystem/resources/text_formats/*`. Returns an empty `String` and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_XML, options)`. The layout is shown in [Text serialization](XML#the-file-that-is-written).

**Note:** [stringify](#stringify) writes element dictionaries; use [serialize](#serialize) for resources.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
var text := XML.serialize(settings, options)
```

**C#**
```csharp
string text = Xml.Serialize(settings, new SerializerOptions { Indent = "" });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
String text = XML::serialize(settings, options);
```

### stringify

`String` **stringify**(data: `Dictionary`, options: `SerializerOptions` = `null`) static

Writes the element `Dictionary` `data` (see the [description](#description)) as an XML document. Without `"children"`, the `String` in `"text"` is the content. `options` sets the indentation (`SerializerOptions.indent`), the declaration (`SerializerOptions.xml_declaration`) and the attribute order (`SerializerOptions.sort_keys`); `null` uses the project settings. Attribute values and text that are not `String`s are converted with `str()`. Returns an empty `String` and prints an error if an element has no valid `"name"`, an attribute name is invalid or a child is neither a `Dictionary` nor text.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.xml_declaration = false
options.indent = ""
options.sort_keys = true
print(XML.stringify({ "name": "note", "attributes": { "z": 1, "a": "x" }, "text": "Hi <you>" }, options))
# Prints <note a="x" z="1">Hi &lt;you&gt;</note>
```

**C#**
```csharp
var options = new SerializerOptions { XmlDeclaration = false, Indent = "", SortKeys = true };
var note = new Godot.Collections.Dictionary
{
    { "name", "note" },
    { "attributes", new Godot.Collections.Dictionary { { "z", 1 }, { "a", "x" } } },
    { "text", "Hi <you>" },
};
GD.Print(Xml.Stringify(note, options)); // Prints <note a="x" z="1">Hi &lt;you&gt;</note>
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_xml_declaration(false);
Dictionary note;
note["name"] = "note";
note["text"] = "Hi <you>";
String text = XML::stringify(note, options);
```

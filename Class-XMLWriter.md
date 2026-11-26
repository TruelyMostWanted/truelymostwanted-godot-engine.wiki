# XMLWriter

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes XML text element by element.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [indent](#indent)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_attribute](#add_attribute)<br>
&emsp;6.2\. [begin_element](#begin_element)<br>
&emsp;6.3\. [clear](#clear)<br>
&emsp;6.4\. [end_all](#end_all)<br>
&emsp;6.5\. [end_element](#end_element)<br>
&emsp;6.6\. [escape_attribute](#escape_attribute)<br>
&emsp;6.7\. [escape_text](#escape_text)<br>
&emsp;6.8\. [get_depth](#get_depth)<br>
&emsp;6.9\. [get_output](#get_output)<br>
&emsp;6.10\. [get_output_buffer](#get_output_buffer)<br>
&emsp;6.11\. [is_valid_name](#is_valid_name)<br>
&emsp;6.12\. [save](#save)<br>
&emsp;6.13\. [write_cdata](#write_cdata)<br>
&emsp;6.14\. [write_comment](#write_comment)<br>
&emsp;6.15\. [write_declaration](#write_declaration)<br>
&emsp;6.16\. [write_element](#write_element)<br>
&emsp;6.17\. [write_text](#write_text)
<!-- /toc -->

## Description

`XMLWriter` is the counterpart of [XMLParser](https://docs.godotengine.org/en/stable/classes/class_xmlparser.html): it builds an XML document in memory, one element, attribute, text, CDATA section or comment at a time. Names are checked and text and attribute values are escaped (`&`, `<`, `>`, quotes), so the output is always well-formed. Child elements are indented with `indent`; an element that contains text keeps its content on one line. An element without content is written as `<name/>`.

**GDScript**
```gdscript
var writer = XMLWriter.new()
writer.write_declaration()
writer.begin_element("inventory")
writer.add_attribute("owner", "Ann & Bob")
writer.begin_element("item")
writer.add_attribute("id", "sword")
writer.write_text("Sword of <Light>")
writer.end_element()
writer.write_element("gold", "250")
writer.end_element()
writer.save("user://inventory.xml")
# <?xml version="1.0" encoding="UTF-8"?>
# <inventory owner="Ann &amp; Bob">
#   <item id="sword">Sword of &lt;Light&gt;</item>
#   <gold>250</gold>
# </inventory>
```

**C#**
```csharp
var writer = new XmlWriter();
writer.WriteDeclaration();
writer.BeginElement("inventory");
writer.AddAttribute("owner", "Ann & Bob");
writer.BeginElement("item");
writer.AddAttribute("id", "sword");
writer.WriteText("Sword of <Light>");
writer.EndElement();
writer.WriteElement("gold", "250");
writer.EndElement();
writer.Save("user://inventory.xml");
```

The methods return `OK` on success, or an error (and print it) if a call does not fit the document, for example `add_attribute()` after a child element, or a second root element.

## Tutorials

- [Guide: Text-Serialization](Text-Serialization)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [indent](#indent) | `"  "` |

## Methods

| Return | Signature |
|---|---|
| `Error` | [add_attribute](#add_attribute)(name: `String`, value: `String`) |
| `Error` | [begin_element](#begin_element)(name: `String`) |
| `void` | [clear](#clear)() |
| `Error` | [end_all](#end_all)() |
| `Error` | [end_element](#end_element)() |
| `String` | [escape_attribute](#escape_attribute)(value: `String`) static |
| `String` | [escape_text](#escape_text)(text: `String`) static |
| `int` | [get_depth](#get_depth)() const |
| `String` | [get_output](#get_output)() const |
| `PackedByteArray` | [get_output_buffer](#get_output_buffer)() const |
| `bool` | [is_valid_name](#is_valid_name)(name: `String`) static |
| `Error` | [save](#save)(path: `String`) const |
| `Error` | [write_cdata](#write_cdata)(text: `String`) |
| `Error` | [write_comment](#write_comment)(text: `String`) |
| `Error` | [write_declaration](#write_declaration)(version: `String` = `"1.0"`, encoding: `String` = `"UTF-8"`) |
| `Error` | [write_element](#write_element)(name: `String`, text: `String` = `""`) |
| `Error` | [write_text](#write_text)(text: `String`) |

## Property Descriptions

### indent
`String` **indent** = `"  "`
- `void set_indent(value: String)`
- `String get_indent()`

The text used for one level of indentation. With an empty string, the whole document is written on one line.

## Method Descriptions

### add_attribute
`Error` **add_attribute**(name: `String`, value: `String`)

Adds the attribute `name` with `value` to the element started last. Must be called right after `begin_element()`, before any content. Returns `ERR_UNCONFIGURED` if no start tag is open, `ERR_INVALID_PARAMETER` if `name` is not a valid XML name and `ERR_ALREADY_EXISTS` if the attribute is already set.

### begin_element
`Error` **begin_element**(name: `String`)

Starts an element named `name` inside the current element. Close it with `end_element()`. Returns `ERR_INVALID_PARAMETER` if `name` is not a valid XML name (see `is_valid_name()`) and `ERR_ALREADY_EXISTS` if the root element is already closed.

### clear
`void` **clear**()

Discards the output and all open elements, so the writer can start a new document.

### end_all
`Error` **end_all**()

Ends all open elements.

### end_element
`Error` **end_element**()

Ends the element started last. Returns `ERR_DOES_NOT_EXIST` if no element is open.

### escape_attribute
`String` **escape_attribute**(value: `String`) static

Returns `value` escaped for an attribute value in double quotes: `&`, `<`, `>`, `"`, `'`, line breaks and tabs become entities.

### escape_text
`String` **escape_text**(text: `String`) static

Returns `text` escaped for element content: `&`, `<` and `>` become entities.

### get_depth
`int` **get_depth**() const

Returns the number of open elements.

### get_output
`String` **get_output**() const

Returns the XML written so far.

### get_output_buffer
`PackedByteArray` **get_output_buffer**() const

Returns the XML written so far as UTF-8 bytes, for example for `XMLParser.open_buffer()`.

### is_valid_name
`bool` **is_valid_name**(name: `String`) static

Returns `true` if `name` can be used as an element or attribute name: it starts with a letter, `_` or `:`, and contains only letters, digits, `-`, `.`, `_` and `:`. Characters outside ASCII are allowed.

### save
`Error` **save**(path: `String`) const

Writes the output to the file at `path`. Returns `ERR_UNCONFIGURED` if elements are still open (call `end_all()` first).

### write_cdata
`Error` **write_cdata**(text: `String`)

Writes `text` as a CDATA section into the current element, without escaping. A `]]>` inside `text` is split over two sections.

### write_comment
`Error` **write_comment**(text: `String`)

Writes a comment. Returns `ERR_INVALID_PARAMETER` if `text` contains `--` or ends with `-`, which XML does not allow.

### write_declaration
`Error` **write_declaration**(version: `String` = `"1.0"`, encoding: `String` = `"UTF-8"`)

Writes the XML declaration, for example `<?xml version="1.0" encoding="UTF-8"?>`. Must be the first call; returns `ERR_ALREADY_EXISTS` otherwise. An empty `encoding` is left out.

### write_element
`Error` **write_element**(name: `String`, text: `String` = `""`)

Writes a complete element with `text` as its content: the same as `begin_element()`, `write_text()` and `end_element()`. With an empty `text`, writes `<name/>`.

### write_text
`Error` **write_text**(text: `String`)

Writes `text`, escaped, into the current element. Returns `ERR_UNCONFIGURED` if no element is open.

# XMLElement

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A view of one element of an [XML](Class-XML) tree.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [name](#name)<br>
&emsp;4.2\. [text](#text)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_child](#add_child)<br>
&emsp;5.2\. [find_all](#find_all)<br>
&emsp;5.3\. [find_first](#find_first)<br>
&emsp;5.4\. [get_attribute](#get_attribute)<br>
&emsp;5.5\. [get_attributes](#get_attributes)<br>
&emsp;5.6\. [get_children](#get_children)<br>
&emsp;5.7\. [get_children_by_name](#get_children_by_name)<br>
&emsp;5.8\. [has_attribute](#has_attribute)<br>
&emsp;5.9\. [remove_attribute](#remove_attribute)<br>
&emsp;5.10\. [remove_child](#remove_child)<br>
&emsp;5.11\. [set_attribute](#set_attribute)
<!-- /toc -->

## Description

`XMLElement` is a lightweight, lazily created view of one element in the tree of an [XML](Class-XML) resource. It stores no copy: reads show the tree and writes (name, text, attributes, children) change the tree of the [XML](Class-XML) resource. A change drops the text kept by [`TextDataFormat.parse()`](Class-TextDataFormat#parse), so comments and formatting are lost on the next save.

Get the root element with [`XML.get_root()`](Class-XML#get_root) or [`XML.create_root()`](Class-XML#create_root). Create a new element with `XMLElement.new()` and attach it with `add_child()`.

Paths of `find_first()` and `find_all()` are element names separated by `/`, relative to this element (`"items/item"`).

**GDScript**
```gdscript
var xml = XML.new()
xml.parse("<shop><item id=\"1\">Sword</item></shop>")
var item = XMLElement.new()
item.name = "item"
item.set_attribute("id", "2")
item.text = "Shield"
xml.get_root().add_child(item)
print(xml.find_all("item").size()) # Prints 2
```

**C#**
```csharp
var xml = new Xml();
xml.Parse("<shop><item id=\"1\">Sword</item></shop>");
var item = new Godot.XmlElement();
item.Name = "item";
item.SetAttribute("id", "2");
item.Text = "Shield";
xml.GetRoot().AddChild(item);
GD.Print(xml.FindAll("item").Count); // Prints 2
```

**Note:** In C# the class is `XmlElement`, which clashes with `System.Xml.XmlElement` when both namespaces are imported. Use the qualified name `Godot.XmlElement`.

**Note:** The whole tree is kept in memory. For huge files use [XMLParser](https://docs.godotengine.org/en/stable/classes/class_xmlparser.html) and [XMLWriter](Class-XMLWriter).

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [name](#name) | `""` |
| `String` | [text](#text) | `""` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_child](#add_child)(element: `XMLElement`) |
| `XMLElement[]` | [find_all](#find_all)(path: `String`) const |
| `XMLElement` | [find_first](#find_first)(path: `String`) const |
| `String` | [get_attribute](#get_attribute)(name: `String`, default: `String` = `""`) const |
| `Dictionary` | [get_attributes](#get_attributes)() const |
| `XMLElement[]` | [get_children](#get_children)() const |
| `XMLElement[]` | [get_children_by_name](#get_children_by_name)(name: `String`) const |
| `bool` | [has_attribute](#has_attribute)(name: `String`) const |
| `void` | [remove_attribute](#remove_attribute)(name: `String`) |
| `void` | [remove_child](#remove_child)(element: `XMLElement`) |
| `void` | [set_attribute](#set_attribute)(name: `String`, value: `String`) |

## Property Descriptions

### name
`String` **name** = `""`
- `void set_name(value: String)`
- `String get_name()`

The tag name of the element.

### text
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The text of the direct text children of the element, joined together. Setting it replaces all text nodes of the element and keeps its child elements.

## Method Descriptions

### add_child
`void` **add_child**(element: `XMLElement`)

Adds `element` as the last child of this element. The child then belongs to this tree. An element can't be its own child.

### find_all
`XMLElement[]` **find_all**(path: `String`) const

Returns all descendants that match `path`: element names separated by `/`, relative to this element. Returns an empty array if there is no match.

### find_first
`XMLElement` **find_first**(path: `String`) const

Returns the first descendant that matches `path`: element names separated by `/`, relative to this element. Returns `null` if there is no match.

### get_attribute
`String` **get_attribute**(name: `String`, default: `String` = `""`) const

Returns the value of the attribute `name`, or `default` if the element has no such attribute.

### get_attributes
`Dictionary` **get_attributes**() const

Returns a copy of all attributes as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of attribute name to value. Changing the copy does not change the tree; use `set_attribute()`.

### get_children
`XMLElement[]` **get_children**() const

Returns the child elements in document order. Text nodes are not included; see `text`.

### get_children_by_name
`XMLElement[]` **get_children_by_name**(name: `String`) const

Returns the child elements with the tag name `name` in document order.

### has_attribute
`bool` **has_attribute**(name: `String`) const

Returns `true` if the element has the attribute `name`.

### remove_attribute
`void` **remove_attribute**(name: `String`)

Removes the attribute `name`. Does nothing if the element has no such attribute.

### remove_child
`void` **remove_child**(element: `XMLElement`)

Removes `element` from the children of this element. Prints an error if it is not a child.

### set_attribute
`void` **set_attribute**(name: `String`, value: `String`)

Sets the attribute `name` to `value`. Prints an error if `name` is empty.

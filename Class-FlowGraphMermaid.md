# FlowGraphMermaid

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes a [FlowGraph](Class-FlowGraph) as a Mermaid flowchart (`.mmd`).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [get_error_line](#get_error_line)<br>
&emsp;4.3\. [get_error_message](#get_error_message)<br>
&emsp;4.4\. [get_graph](#get_graph)<br>
&emsp;4.5\. [parse](#parse)<br>
&emsp;4.6\. [serialize](#serialize)
<!-- /toc -->

## Description

Mermaid flowcharts render on GitHub and in many tools, and they diff line by line. [FlowGraphMermaid](Class-FlowGraphMermaid) writes the structure of a [FlowGraph](Class-FlowGraph) as plain Mermaid and keeps everything else in `%% flow:` comment lines, which Mermaid ignores. The round trip is lossless: node types, properties, ports, connections, frames, variables and editor data come back unchanged. Files with the extension `.mmd` load and save as [FlowGraph](Class-FlowGraph) through `ResourceLoader` and `ResourceSaver`.

The mapping and the supported Mermaid subset are described in the guide: [Mapping](Flow-Graph-Formats#mapping) and [Hand-written flowcharts](Flow-Graph-Formats#hand-written-flowcharts).

Errors are kept per instance, so graphs can be read on several threads at once.

**GDScript**
```gdscript
var text := FlowGraphMermaid.serialize(graph)

var mermaid := FlowGraphMermaid.new()
if mermaid.parse(text) == OK:
	var loaded := mermaid.get_graph()
else:
	print("Line ", mermaid.get_error_line(), ": ", mermaid.get_error_message())
```

**C#**
```csharp
string text = FlowGraphMermaid.Serialize(graph);

var mermaid = new FlowGraphMermaid();
if (mermaid.Parse(text) == Error.Ok)
{
    FlowGraph loaded = mermaid.GetGraph();
}
else
{
    GD.Print("Line ", mermaid.GetErrorLine(), ": ", mermaid.GetErrorMessage());
}
```

**C++ (GDExtension)**
```cpp
String text = FlowGraphMermaid::serialize(graph);

Ref<FlowGraphMermaid> mermaid;
mermaid.instantiate();
if (mermaid->parse(text) == OK) {
	Ref<FlowGraph> loaded = mermaid->get_graph();
} else {
	UtilityFunctions::print("Line ", mermaid->get_error_line(), ": ", mermaid->get_error_message());
}
```

## Tutorials

- [Guide: Flow Graph Formats](Flow-Graph-Formats)
- [Mermaid flowchart syntax](https://mermaid.js.org/syntax/flowchart.html)

## Methods

| Return | Signature |
|---|---|
| [FlowGraph](Class-FlowGraph) | [deserialize](#deserialize)(text: `String`) static |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| [FlowGraph](Class-FlowGraph) | [get_graph](#get_graph)() const |
| `Error` | [parse](#parse)(text: `String`) |
| `String` | [serialize](#serialize)(graph: [FlowGraph](Class-FlowGraph), options: [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) = null) static |

## Method Descriptions

### deserialize

[FlowGraph](Class-FlowGraph) **deserialize**(text: `String`) static

Creates a [FlowGraph](Class-FlowGraph) from Mermaid `text`. Returns `null` and prints an error with line and message if the text can't be read. Use `parse()` to get the error instead.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last `parse()`, or `0` if it succeeded.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last `parse()`, or an empty string if it succeeded.

### get_graph

[FlowGraph](Class-FlowGraph) **get_graph**() const

Returns the graph read by the last successful `parse()`, or `null`.

### parse

`Error` **parse**(text: `String`)

Reads Mermaid `text` into a new [FlowGraph](Class-FlowGraph) (see `get_graph()`). Returns `OK`, or `ERR_PARSE_ERROR` and keeps the line and message of the error (see `get_error_line()` and `get_error_message()`).

### serialize

`String` **serialize**(graph: [FlowGraph](Class-FlowGraph), options: [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) = null) static

Writes `graph` as a Mermaid flowchart. Without `options`, the defaults of [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) are used (top-down, lossless).

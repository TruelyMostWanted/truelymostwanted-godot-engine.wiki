# FlowGraphMermaid

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/258)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads and writes a [FlowGraph](Class-FlowGraph) as a Mermaid flowchart (`.mmd`).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize](#deserialize)<br>
&emsp;3.2\. [get_error_line](#get_error_line)<br>
&emsp;3.3\. [get_error_message](#get_error_message)<br>
&emsp;3.4\. [get_graph](#get_graph)<br>
&emsp;3.5\. [parse](#parse)<br>
&emsp;3.6\. [serialize](#serialize)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


Mermaid flowcharts render on GitHub and in many tools, and they diff line by line. `FlowGraphMermaid` writes the structure of a [FlowGraph](Class-FlowGraph) as plain Mermaid and keeps everything else in `%% flow:` comment lines, which Mermaid ignores. The round trip is lossless: node types, properties, ports, connections, frames, variables and editor data come back unchanged. Files with the extension `.mmd` load and save as [FlowGraph](Class-FlowGraph) through [ResourceLoader](Class-ResourceLoader) and [ResourceSaver](Class-ResourceSaver).

**Mapping:**

- A node with id `3` is `n3["Title"]` (start and end nodes as stadium `n3(["Title"])`, branch nodes as rhombus `n3{"Title"}`), followed by `%% flow:node n3 {...}` with its type and stored properties as JSON (the tree of the JSON format of ResourceTextSerializer).
- A flow connection is `n3 -->|out| n5`. The label is the output port; `out:enter` if the input port is not `in`.
- A data connection is the dotted `n4 -.->|value:condition| n1`, or `%% flow:edge n4 value n1 condition` if [`FlowGraphMermaidOptions.draw_data_connections`](Class-FlowGraphMermaidOptions#draw_data_connections) is `false`.
- A frame is `subgraph f0["Title"]` listing its nodes, then `end` and `%% flow:frame f0 {...}`.
- The properties of the graph are in `%% flow:graph {...}`.

**Hand-written flowcharts:** a node without `%% flow:node` line gets its type from its shape and edges: a rhombus `{...}` is a [FlowBranchNode](Class-FlowBranchNode), a node without incoming flow edge a [FlowStartNode](Class-FlowStartNode) (the first one becomes [`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id)), a node without outgoing flow edge a [FlowEndNode](Class-FlowEndNode), any other a [FlowEmitEventNode](Class-FlowEmitEventNode) with the label as [`FlowEmitEventNode.event_name`](Class-FlowEmitEventNode#event_name). The label becomes [`FlowNode.title_override`](Class-FlowNode#title_override). Ids other than `n<number>` get new ids in order of appearance. An edge label that names an output port of the source uses it; any other label (such as `yes`/`no`) takes the next unused flow output, so the first edge of a branch leaves `true` and the second `false`. Dotted (data) edges need a label `output:input`.

**Supported subset:** the header `flowchart` or `graph` (any direction), ids of letters, digits and `_`, node shapes with quoted or plain labels, edges `-->`, `---`, `==>`, `-.->`, `-.-` with `|label|` or `-- label -->`, chains such as `a --> b --> c`, `subgraph`/`end` and a trailing `;`. Ignored and lost on load: `classDef`, `class`, `style`, `linkStyle`, `click`, `direction` inside subgraphs, `:::class` suffixes, other comments and hand formatting (saving rewrites the file). Errors with line and message: other diagram types, `&` groups, edge ids, arrow heads `x`/`o`.

Errors are kept per instance, so graphs can be read on several threads at once.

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

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `FlowGraph` | [deserialize](#deserialize)(text: `String`) static |
| 0.1.0 | `int` | [get_error_line](#get_error_line)() const |
| 0.1.0 | `String` | [get_error_message](#get_error_message)() const |
| 0.1.0 | `FlowGraph` | [get_graph](#get_graph)() const |
| 0.1.0 | `Error` | [parse](#parse)(text: `String`) |
| 0.1.0 | `String` | [serialize](#serialize)(graph: `FlowGraph`, options: `FlowGraphMermaidOptions` = `null`) static |

## Method Descriptions


### deserialize
`FlowGraph` **deserialize**(text: `String`) static

Creates a [FlowGraph](Class-FlowGraph) from Mermaid `text`. Returns `null` and prints an error with line and message if the text can't be read. Use `parse()` to get the error instead.

### get_error_line
`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last `parse()`, or `0` if it succeeded.

### get_error_message
`String` **get_error_message**() const

Returns the error message of the last `parse()`, or an empty string if it succeeded.

### get_graph
`FlowGraph` **get_graph**() const

Returns the graph read by the last successful `parse()`, or `null`.

### parse
`Error` **parse**(text: `String`)

Reads Mermaid `text` into a new [FlowGraph](Class-FlowGraph) (see `get_graph()`). Returns `OK`, or `ERR_PARSE_ERROR` and keeps the line and message of the error (see `get_error_line()` and `get_error_message()`).

### serialize
`String` **serialize**(graph: `FlowGraph`, options: `FlowGraphMermaidOptions` = `null`) static

Writes `graph` as a Mermaid flowchart. Without `options`, the defaults of [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) are used (top-down, lossless).

## Example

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

## Guides

- [Guide: Flow Graph Formats](Flow-Graph-Formats)
- [Mermaid flowchart syntax](https://mermaid.js.org/syntax/flowchart.html)

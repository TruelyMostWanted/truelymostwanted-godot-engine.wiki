# Flow graph formats

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/258) [!318](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/318)

Save and load a [FlowGraph](Class-FlowGraph) as readable text: as a Mermaid flowchart (`.mmd`), which renders on GitHub and in many tools, or with the text formats of `ResourceTextSerializer` (JSON, YAML, TOML) for full data. Exported projects get binary `.res` files, so nothing is parsed at load time.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > **Flow Graph Formats** > [Flow Graph Debugger](Flow-Graph-Debugger)

<!-- toc -->
**Contents**

1\. [Mermaid files](#mermaid-files)<br>
2\. [Mapping](#mapping)<br>
3\. [Hand-written flowcharts](#hand-written-flowcharts)<br>
4\. [Options](#options)<br>
5\. [Errors](#errors)<br>
6\. [JSON, YAML and TOML](#json-yaml-and-toml)<br>
7\. [Editor and export](#editor-and-export)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Reference](#reference)<br>
&emsp;8.2\. [Platforms](#platforms)<br>
&emsp;8.3\. [Limitations](#limitations)
<!-- /toc -->

## Mermaid files

A `.mmd` file loads and saves as a `FlowGraph`, like a `.tres`. [FlowGraphMermaid](Class-FlowGraphMermaid) does the same with strings. The examples use `door.mmd` from the folder `flow-graph-formats/resources/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing), the hand-written flowchart shown [below](#hand-written-flowcharts).

**GDScript**
```gdscript
var graph := load("res://flow-graph-formats/resources/door.mmd") as FlowGraph
ResourceSaver.save(graph, "user://door_copy.mmd")

var text := FlowGraphMermaid.serialize(graph)
var copy := FlowGraphMermaid.deserialize(text)
```

**C#**
```csharp
var graph = GD.Load<FlowGraph>("res://flow-graph-formats/resources/door.mmd");
ResourceSaver.Save(graph, "user://door_copy.mmd");

string text = FlowGraphMermaid.Serialize(graph);
FlowGraph copy = FlowGraphMermaid.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraph> graph = ResourceLoader::get_singleton()->load("res://flow-graph-formats/resources/door.mmd");
ResourceSaver::get_singleton()->save(graph, "user://door_copy.mmd");

String text = FlowGraphMermaid::serialize(graph);
Ref<FlowGraph> copy = FlowGraphMermaid::deserialize(text);
```

## Mapping

A written file looks like this (Start → Branch → End, a variable feeding the branch condition):

```mermaid
flowchart TD
%% flow:graph {"$type":"FlowGraph","variables":[...],"start_node_id":0,"next_node_id":4}
	n0(["Start"])
	%% flow:node n0 {"$type":"FlowStartNode","editor_position":"Vector2(0, 0)"}
	n1{"Branch"}
	%% flow:node n1 {"$type":"FlowBranchNode",...}
	n2(["End"])
	n3["Get ready"]
	n0 -->|out| n1
	n1 -->|true| n2
	n3 -.->|value:condition| n1
	subgraph f0["Intro"]
		n0
		n1
	end
	%% flow:frame f0 {"$type":"FlowFrame","color":...}
```

| Graph | Mermaid |
|---|---|
| node id `3` | `n3["Title"]`; start and end nodes as stadium `([...])`, branch nodes as rhombus `{...}` |
| node type and properties | `%% flow:node n3 {...}`: JSON, the same tree as the JSON format of `ResourceTextSerializer` (script node types and sub-resources work) |
| flow connection | `n3 -->\|out\| n5`; label `out:enter` if the input port is not `in` |
| data connection | dotted `n4 -.->\|value:condition\| n1` |
| frame | `subgraph f0["Title"]` with its nodes, `end`, then `%% flow:frame f0 {...}` |
| graph properties | `%% flow:graph {...}` (variables, start node, next id) |

Mermaid ignores `%%` lines, so the file renders as a diagram. Editing a node label in the text renames the node (`title_override`).

## Hand-written flowcharts

Any Mermaid flowchart loads. Nodes without a `%% flow:node` line get a type from their shape and edges:

| Node | Type |
|---|---|
| rhombus `{...}` | [FlowBranchNode](Class-FlowBranchNode) |
| no incoming edge | [FlowStartNode](Class-FlowStartNode); the first one is the start of the graph |
| no outgoing edge | [FlowEndNode](Class-FlowEndNode) |
| any other | [FlowEmitEventNode](Class-FlowEmitEventNode) with the label as `event_name`, so playback emits one event per step |

The label becomes the title. Ids other than `n<number>` get new ids in order of appearance. An edge label that names an output port uses it; any other label (`yes`/`no`) takes the next unused flow output, so the first edge of a branch leaves `true` and the second `false`. Dotted (data) edges need a label `output:input`.

```mermaid
flowchart TD
	start([Start]) --> door{Door open?}
	door -->|yes| walk[Walk in]
	door -- no --> stop((Stop))
	walk --> stop
	subgraph room [The room]
		walk
	end
```

A hand-written chart has no positions, so loading it places the nodes in layers along the edges, in the chart's direction. Double-click `door.mmd` and the FlowGraph dock shows Start, the branch *Door open?*, *Walk in* inside the frame *The room*, and the End node *Stop*:

![FlowGraph dock with door.mmd: Start, the Branch "Door open?", the event node "Walk in" in the frame "The room", and the End node "Stop", laid out from top to bottom](images/Flow-Graph-Formats/door-mmd-dock.png)

Supported: header `flowchart`/`graph` (any direction), ids of letters, digits and `_`, node shapes with quoted or plain labels, edges `-->`, `---`, `==>`, `-.->`, `-.-` with `|label|` or `-- label -->`, chains `a --> b --> c`, `subgraph`/`end`, trailing `;`.

## Options

[FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions) controls the output: `direction` (`TD`, `LR`, `BT`, `RL`), `include_data_comments` (off: a plain diagram for documentation), `include_editor_data` (off: no positions, sizes, comments and frame rectangles), `draw_data_connections` (off: data connections only as `%% flow:edge` lines, so the diagram shows the control flow).

**GDScript**
```gdscript
var options := FlowGraphMermaidOptions.new()
options.direction = FlowGraphMermaidOptions.DIRECTION_LEFT_RIGHT
options.draw_data_connections = false
var text := FlowGraphMermaid.serialize(graph, options)
```

**C#**
```csharp
var options = new FlowGraphMermaidOptions
{
    Direction = FlowGraphMermaidOptions.DirectionEnum.LeftRight,
    DrawDataConnections = false,
};
string text = FlowGraphMermaid.Serialize(graph, options);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraphMermaidOptions> options;
options.instantiate();
options->set_direction(FlowGraphMermaidOptions::DIRECTION_LEFT_RIGHT);
options->set_draw_data_connections(false);
String text = FlowGraphMermaid::serialize(graph, options);
```

## Errors

`parse()` returns `ERR_PARSE_ERROR` and keeps the line and message in the instance, like `JSON`. Two instances never share errors, so graphs can load on several threads. Loading a broken `.mmd` prints `path:line - message`.

**GDScript**
```gdscript
var mermaid := FlowGraphMermaid.new()
if mermaid.parse(text) != OK:
	push_error("Line %d: %s" % [mermaid.get_error_line(), mermaid.get_error_message()])
```

**C#**
```csharp
var mermaid = new FlowGraphMermaid();
if (mermaid.Parse(text) != Error.Ok)
{
    GD.PushError($"Line {mermaid.GetErrorLine()}: {mermaid.GetErrorMessage()}");
}
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraphMermaid> mermaid;
mermaid.instantiate();
if (mermaid->parse(text) != OK) {
	UtilityFunctions::push_error(vformat("Line %d: %s", mermaid->get_error_line(), mermaid->get_error_message()));
}
```

## JSON, YAML and TOML

A `FlowGraph` round-trips through every text format of `ResourceTextSerializer` without extra code.

**GDScript**
```gdscript
var yaml := ResourceTextSerializer.serialize(graph, ResourceTextSerializer.FORMAT_YAML)
var copy := ResourceTextSerializer.deserialize(yaml, ResourceTextSerializer.FORMAT_YAML) as FlowGraph
```

**C#**
```csharp
string yaml = ResourceTextSerializer.Serialize(graph, ResourceTextSerializer.Format.Yaml);
var copy = ResourceTextSerializer.Deserialize(yaml, ResourceTextSerializer.Format.Yaml) as FlowGraph;
```

**C++ (GDExtension)**
```cpp
String yaml = ResourceTextSerializer::get_singleton()->serialize(graph, ResourceTextSerializer::FORMAT_YAML);
Ref<FlowGraph> copy = ResourceTextSerializer::get_singleton()->deserialize(yaml, ResourceTextSerializer::FORMAT_YAML);
```

## Editor and export

- **Open as Text:** double-click on a `.mmd` file opens the graph. The context menu of the FileSystem dock has **Open as Text**, which opens the file in the script editor with Mermaid highlighting. Saving the graph from the graph editor rewrites the file, so hand formatting is lost.
- **Export:** `FlowGraph` files in text formats (`.mmd`, JSON/YAML/TOML with type marker) are exported as binary `<file>.res` with a remap; `load("res://door.mmd")` keeps working in the exported game. Project setting `editor/export/convert_flow_graphs_to_binary` (default `true`). `.tres` files follow `editor/export/convert_text_resources_to_binary`.

## Further

### Reference

- [FlowGraphMermaid](Class-FlowGraphMermaid): parse a string with line errors, or `serialize()` and `deserialize()` in one call.
- [FlowGraphMermaidOptions](Class-FlowGraphMermaidOptions): direction and what the output includes.
- Project setting `editor/export/convert_flow_graphs_to_binary`: export text graphs as binary `.res` (default `true`).

### Platforms

Loading and saving work on Windows, Linux, macOS, Android, iOS and Web. On the Web, exported graphs are binary `.res`, and `.mmd` files from `user://` (mods, downloads) still load at runtime; no threads are needed. The editor parts (Open as Text, highlighting, the export plugin) are in the desktop editors.

### Limitations

- Lost on load: `classDef`, `class`, `style`, `linkStyle`, `click`, `direction` inside subgraphs, `:::class` suffixes, other `%%` comments and hand formatting.
- Not supported (error with line): other diagram types, `&` groups, edge ids, arrow heads `x`/`o`.
- A hand-written node with more outgoing edges than flow outputs is an error (a flow output leads to one node); use a rhombus for two ways.
- The direction is not read back; it only affects the rendering.

- Test project: `flow-graph-formats/` (`door.mmd`, Example and Test scenes in GDScript and C#).

- Previous: [Dialogue Graphs](Dialogue-Graphs) · Next: [Flow Graph Debugger](Flow-Graph-Debugger)

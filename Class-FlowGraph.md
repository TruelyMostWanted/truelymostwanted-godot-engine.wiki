# FlowGraph

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A graph of [FlowNode](Class-FlowNode)s with typed ports and connections.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [connections_changed()](#connections_changed)<br>
&emsp;5.2\. [node_added(id: `int`)](#node_addedid-int)<br>
&emsp;5.3\. [node_removed(id: `int`)](#node_removedid-int)<br>
6\. [Constants](#constants)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [connections](#connections)<br>
&emsp;7.2\. [frames](#frames)<br>
&emsp;7.3\. [next_node_id](#next_node_id)<br>
&emsp;7.4\. [node_ids](#node_ids)<br>
&emsp;7.5\. [nodes](#nodes)<br>
&emsp;7.6\. [start_node_id](#start_node_id)<br>
&emsp;7.7\. [variables](#variables)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [add_node](#add_node)<br>
&emsp;8.2\. [can_connect_nodes](#can_connect_nodes)<br>
&emsp;8.3\. [connect_nodes](#connect_nodes)<br>
&emsp;8.4\. [disconnect_nodes](#disconnect_nodes)<br>
&emsp;8.5\. [find_flow_path](#find_flow_path)<br>
&emsp;8.6\. [find_node_id](#find_node_id)<br>
&emsp;8.7\. [get_connections](#get_connections)<br>
&emsp;8.8\. [get_input_connections](#get_input_connections)<br>
&emsp;8.9\. [get_node](#get_node)<br>
&emsp;8.10\. [get_output_connections](#get_output_connections)<br>
&emsp;8.11\. [get_translatable_strings](#get_translatable_strings)<br>
&emsp;8.12\. [has_node](#has_node)<br>
&emsp;8.13\. [is_nodes_connected](#is_nodes_connected)<br>
&emsp;8.14\. [remove_node](#remove_node)<br>
&emsp;8.15\. [validate](#validate)
<!-- /toc -->

## Description

A [FlowGraph](Class-FlowGraph) is a resource that describes a flow: nodes ([FlowNode](Class-FlowNode)) with named input and output ports ([FlowPort](Class-FlowPort)), and connections between them. **Flow** connections carry the execution from node to node, **data** connections carry values. Typical uses are dialogues, quests, tutorials and scripted sequences. The graph is plain data: it needs no scene tree and no threads, and works on every platform including Web. The built-in node types and their ports are listed at [FlowNode](Class-FlowNode); running a graph is the job of the playback, which is a later feature.

**Node ids.** The graph owns the node ids. `add_node()` returns the id of the new node, and ids are never reused, not even after `remove_node()`; saved ids stay valid for the lifetime of the graph. A node belongs to one graph at a time. The first [FlowStartNode](Class-FlowStartNode) that is added becomes the start of the graph (`start_node_id`).

**Connections.** Create them with `connect_nodes()`, which checks the nodes, the ports, the kinds and the types (see there). A flow output has one connection at most; a data input has one connection at most. A data output can feed many inputs, and a flow input can have many incoming connections. `validate()` checks a whole graph again, which also catches hand-edited files.

**Storage.** The properties `node_ids`, `nodes`, `connections`, `frames` and `next_node_id` are the saved form of the graph. They are hidden in the inspector and are not meant to be set directly; edit the graph with the methods of this class. Only `variables` and `start_node_id` are shown in the inspector.

**Saving and copying.** A graph is saved like any resource, for example as `.tres` or `.res`, and also as JSON with the resource text serializer. When a graph is loaded or duplicated, it only claims the nodes that do not belong to a graph yet. A shallow `duplicate()` therefore shares the node objects with the original and leaves them in the original. To copy a graph, use `duplicate(true)`, which duplicates the nodes too.

**GDScript**
```gdscript
var graph := FlowGraph.new()
var start := graph.add_node(FlowStartNode.new(), Vector2(0, 0))
var wait := FlowWaitNode.new()
wait.seconds = 2.0
var wait_id := graph.add_node(wait, Vector2(200, 0))
var end := graph.add_node(FlowEndNode.new(), Vector2(400, 0))
graph.connect_nodes(start, "out", wait_id, "in")
graph.connect_nodes(wait_id, "out", end, "in")
print(graph.validate().is_valid()) # true
```

**C#**
```csharp
var graph = new FlowGraph();
int start = graph.AddNode(new FlowStartNode(), new Vector2(0, 0));
var wait = new FlowWaitNode { Seconds = 2.0 };
int waitId = graph.AddNode(wait, new Vector2(200, 0));
int end = graph.AddNode(new FlowEndNode(), new Vector2(400, 0));
graph.ConnectNodes(start, "out", waitId, "in");
graph.ConnectNodes(waitId, "out", end, "in");
GD.Print(graph.Validate().IsValid()); // True
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraph> graph;
graph.instantiate();
Ref<FlowStartNode> start_node;
start_node.instantiate();
int start = graph->add_node(start_node, Vector2(0, 0));
Ref<FlowWaitNode> wait;
wait.instantiate();
wait->set_seconds(2.0);
int wait_id = graph->add_node(wait, Vector2(200, 0));
Ref<FlowEndNode> end_node;
end_node.instantiate();
int end = graph->add_node(end_node, Vector2(400, 0));
graph->connect_nodes(start, "out", wait_id, "in");
graph->connect_nodes(wait_id, "out", end, "in");
UtilityFunctions::print(graph->validate()->is_valid()); // true
```

**GDScript**
```gdscript
var copy: FlowGraph = graph.duplicate(true)
```

**C#**
```csharp
var copy = (FlowGraph)graph.Duplicate(true);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraph> copy = graph->duplicate(true);
```

**GDScript**
```gdscript
ResourceSaver.save(graph, "res://graphs/intro.tres")
var loaded := load("res://graphs/intro.tres") as FlowGraph
```

**C#**
```csharp
ResourceSaver.Save(graph, "res://graphs/intro.tres");
var loaded = GD.Load<FlowGraph>("res://graphs/intro.tres");
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(graph, "res://graphs/intro.tres");
Ref<FlowGraph> loaded = ResourceLoader::get_singleton()->load("res://graphs/intro.tres");
```

## Tutorials

- [Guide: 255-feature-flow-graph](Flow-Graphs)

## Properties

| Type | Name | Default |
|---|---|---|
| `Array` | [connections](#connections) | `[]` |
| `FlowFrame[]` | [frames](#frames) | `[]` |
| `int` | [next_node_id](#next_node_id) | `0` |
| `PackedInt32Array` | [node_ids](#node_ids) | `PackedInt32Array()` |
| `FlowNode[]` | [nodes](#nodes) | `[]` |
| `int` | [start_node_id](#start_node_id) | `-1` |
| `FlowVariable[]` | [variables](#variables) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `int` | [add_node](#add_node)(node: `FlowNode`, position: `Vector2` = `Vector2(0, 0)`) |
| `bool` | [can_connect_nodes](#can_connect_nodes)(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) const |
| `Error` | [connect_nodes](#connect_nodes)(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) |
| `void` | [disconnect_nodes](#disconnect_nodes)(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) |
| `PackedInt32Array` | [find_flow_path](#find_flow_path)(from_id: `int`, to_id: `int`) const |
| `int` | [find_node_id](#find_node_id)(node: `FlowNode`) const |
| `FlowConnection[]` | [get_connections](#get_connections)() const |
| `FlowConnection[]` | [get_input_connections](#get_input_connections)(id: `int`) const |
| `FlowNode` | [get_node](#get_node)(id: `int`) const |
| `FlowConnection[]` | [get_output_connections](#get_output_connections)(id: `int`) const |
| `PackedStringArray[]` | [get_translatable_strings](#get_translatable_strings)() const |
| `bool` | [has_node](#has_node)(id: `int`) const |
| `bool` | [is_nodes_connected](#is_nodes_connected)(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) const |
| `void` | [remove_node](#remove_node)(id: `int`) |
| `FlowGraphValidation` | [validate](#validate)() const |

## Signals

### connections_changed()

Emitted when a connection was added or removed, including connections removed together with a node by `remove_node()`.

### node_added(id: `int`)

Emitted when `add_node()` added a node. `id` is its new id.

### node_removed(id: `int`)

Emitted when `remove_node()` removed a node. `id` is the id it had.

## Constants

| Constant | Value | Description |
|---|---|---|
| `NODE_ID_NONE` | `-1` | The id that means no node. Returned by `add_node()` and `find_node_id()` on failure, and the value of `start_node_id` when there is no start node. |

## Property Descriptions

### connections

`Array` **connections** = `[]`

**Storage, do not set directly.** The connections as one flat array of four values per connection: from node id, from port, to node id, to port. Hidden in the inspector. Use `connect_nodes()` and `disconnect_nodes()`. The array must have a multiple of four entries.

### frames

`FlowFrame[]` **frames** = `[]`
- `void set_frames(value: FlowFrame[])`
- `FlowFrame[] get_frames()`

The [FlowFrame](Class-FlowFrame)s of the graph editor. Hidden in the inspector. Frames are ignored at runtime.

### next_node_id

`int` **next_node_id** = `0`

**Storage, do not set directly.** The id the next node gets, which is what makes ids unique over time. Hidden in the inspector. It is saved, so ids stay unique after loading. Negative values are set to `0`, and `add_node()` skips ids that are in use.

### node_ids

`PackedInt32Array` **node_ids** = `PackedInt32Array()`
- `PackedInt32Array get_node_ids()`

**Storage, do not set directly.** The ids of the nodes, in the same order as `nodes`. Hidden in the inspector. Read it to iterate over all nodes; use `add_node()` and `remove_node()` to change the graph.

### nodes

`FlowNode[]` **nodes** = `[]`

**Storage, do not set directly.** The nodes, in the same order as `node_ids`. Hidden in the inspector. Use `get_node()` to get a node by id.

### start_node_id

`int` **start_node_id** = `-1`
- `void set_start_node_id(value: int)`
- `int get_start_node_id()`

The id of the node where the execution starts, or `NODE_ID_NONE`. `add_node()` sets it to the first [FlowStartNode](Class-FlowStartNode) if it is not set. `remove_node()` clears it when that node is removed. `validate()` reports an id that is not a node of the graph as `FlowGraphValidation.ISSUE_KIND_MISSING_START`; this is not checked when the property is set.

### variables

`FlowVariable[]` **variables** = `[]`
- `void set_variables(value: FlowVariable[])`
- `FlowVariable[] get_variables()`

The [FlowVariable](Class-FlowVariable)s that the graph declares. Variable nodes ([FlowVariableNode](Class-FlowVariableNode)) may only use names declared here.

## Method Descriptions

### add_node

`int` **add_node**(node: `FlowNode`, position: `Vector2` = `Vector2(0, 0)`)

Adds `node` to the graph at `position` (stored in [`FlowNode.editor_position`](Class-FlowNode#editor_position)) and returns its new node id. Emits `node_added`.

Returns `NODE_ID_NONE` and prints an error if `node` is `null` or already belongs to a graph, this one included (the error text mentions `ERR_ALREADY_IN_USE`). Remove the node from its graph first, or add a `duplicate()` of it. If `start_node_id` is `NODE_ID_NONE` and `node` is a [FlowStartNode](Class-FlowStartNode), it becomes the start node.

### can_connect_nodes

`bool` **can_connect_nodes**(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) const

Returns `true` if `connect_nodes()` would succeed with these arguments. Does not print errors, so it is the right call to highlight valid targets while a user drags a connection.

### connect_nodes

`Error` **connect_nodes**(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`)

Connects the output port `from_port` of the node `from_id` with the input port `to_port` of the node `to_id`. Emits `connections_changed` and returns `OK` on success. On failure nothing changes, an error is printed and one of these is returned:

`ERR_DOES_NOT_EXIST` if one of the nodes does not exist, or the output port does not exist on the source node, or the input port does not exist on the target node.

`ERR_INVALID_PARAMETER` if both ends are the same node, if a flow port would be connected to a data port (or the other way round), or if both are data ports and the type of the output does not fit the type of the input. Types fit if they are equal, if either is `TYPE_NIL` (any), or if an `int` output goes into a `float` input.

`ERR_ALREADY_IN_USE` if the flow output already has a connection, or if the data input already has a connection. Disconnect the old one first. This also applies to connecting the same two ports twice.

### disconnect_nodes

`void` **disconnect_nodes**(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`)

Removes the connection between the given ports and emits `connections_changed`. Does nothing if there is no such connection.

### find_flow_path

`PackedInt32Array` **find_flow_path**(from_id: `int`, to_id: `int`) const

Returns the ids of the nodes on the shortest path of flow connections from `from_id` to `to_id`, including both. Data connections are not followed. Returns an empty array if there is no path, and prints an error and returns an empty array if one of the nodes does not exist. If both ids are the same, the result is that single id.

### find_node_id

`int` **find_node_id**(node: `FlowNode`) const

Returns the id of `node` in this graph, or `NODE_ID_NONE` if the node is not part of the graph.

### get_connections

`FlowConnection[]` **get_connections**() const

Returns all connections of the graph as [FlowConnection](Class-FlowConnection) snapshots, in the order they were made.

### get_input_connections

`FlowConnection[]` **get_input_connections**(id: `int`) const

Returns the connections that end at the node `id`. The array is empty if there are none or the node does not exist.

### get_node

`FlowNode` **get_node**(id: `int`) const

Returns the node with the id `id`. Prints an error and returns `null` if there is no such node; use `has_node()` to check first.

### get_output_connections

`FlowConnection[]` **get_output_connections**(id: `int`) const

Returns the connections that start at the node `id`. The array is empty if there are none or the node does not exist.

### get_translatable_strings

`PackedStringArray[]` **get_translatable_strings**() const

Returns the translatable strings of all nodes, see [`FlowNode.get_translatable_strings()`](Class-FlowNode#get_translatable_strings). Use it to extract the texts of a graph for translation.

### has_node

`bool` **has_node**(id: `int`) const

Returns `true` if the graph has a node with the id `id`.

### is_nodes_connected

`bool` **is_nodes_connected**(from_id: `int`, from_port: `StringName`, to_id: `int`, to_port: `StringName`) const

Returns `true` if the given output port is connected to the given input port.

### remove_node

`void` **remove_node**(id: `int`)

Removes the node `id` together with all of its connections, removes its id from all [FlowFrame](Class-FlowFrame)s, and clears `start_node_id` if it was the start node. The node is then free to be added to a graph again. The id is not reused. Emits `node_removed`, and also `connections_changed` if connections were removed. Prints an error if the node does not exist.

### validate

`FlowGraphValidation` **validate**() const

Checks the graph and returns a [FlowGraphValidation](Class-FlowGraphValidation) with all issues found: a missing start node, unreachable nodes, unknown ports, type mismatches, flow outputs with more than one connection, undeclared variables, cycles of data connections and warnings of nodes (see `FlowGraphValidation.IssueKind`). [`FlowGraphValidation.is_valid()`](Class-FlowGraphValidation#is_valid) is `true` if there is nothing to report.

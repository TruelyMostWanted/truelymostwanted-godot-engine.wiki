# FlowGraphState

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The saved state of a [FlowGraphPlayback](Class-FlowGraphPlayback), for savegames.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Constants](#constants)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [graph_path](#graph_path)<br>
&emsp;5.2\. [history](#history)<br>
&emsp;5.3\. [layout_version](#layout_version)<br>
&emsp;5.4\. [node_memory](#node_memory)<br>
&emsp;5.5\. [node_stack](#node_stack)<br>
&emsp;5.6\. [variables](#variables)<br>
&emsp;5.7\. [waiting](#waiting)
<!-- /toc -->

## Description

[`FlowGraphPlayback.get_state()`](Class-FlowGraphPlayback#get_state) returns a [FlowGraphState](Class-FlowGraphState) and [`FlowGraphPlayback.set_state()`](Class-FlowGraphPlayback#set_state) restores it. The state is a `Resource`: save it with `ResourceSaver` (`.tres` or `.res`) or `ResourceTextSerializer`. It holds ids and values, not the graph itself; the graph is loaded again from [`graph_path`](#graph_path).

The state stores one node id per graph level in [`node_stack`](#node_stack). The inner graphs follow from the subgraph nodes, so no list of graphs is needed. [`node_memory`](#node_memory) has one dictionary per level with the runtime values of the nodes that stored something (for example the elapsed time of a [FlowWaitNode](Class-FlowWaitNode)).

**GDScript**
```gdscript
var state := player.get_playback().get_state()
ResourceSaver.save(state, "user://flow_state.tres")

# Later:
var loaded := load("user://flow_state.tres") as FlowGraphState
player.get_playback().set_state(loaded)
```

**C#**
```csharp
FlowGraphState state = player.GetPlayback().GetState();
ResourceSaver.Save(state, "user://flow_state.tres");

// Later:
var loaded = GD.Load<FlowGraphState>("user://flow_state.tres");
player.GetPlayback().SetState(loaded);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraphState> state = player->get_playback()->get_state();
ResourceSaver::get_singleton()->save(state, "user://flow_state.tres");

// Later:
Ref<FlowGraphState> loaded = ResourceLoader::get_singleton()->load("user://flow_state.tres");
player->get_playback()->set_state(loaded);
```

## Tutorials

- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [graph_path](#graph_path) | `""` |
| `PackedInt32Array` | [history](#history) | `[]` |
| `int` | [layout_version](#layout_version) | `1` |
| `Array` | [node_memory](#node_memory) | `[]` |
| `PackedInt32Array` | [node_stack](#node_stack) | `[]` |
| `Dictionary` | [variables](#variables) | `{}` |
| `bool` | [waiting](#waiting) | `false` |

## Constants

| Constant | Value | Description |
|---|---|---|
| `STATE_LAYOUT_VERSION` | 1 | The layout version that this engine writes. A state with a higher `layout_version` is refused by `set_state()`. |

## Property Descriptions

### graph_path

`String` **graph_path** = `""`
- `void set_graph_path(value: String)`
- `String get_graph_path()`

The path of the played graph, a `uid://` path if the graph has a UID. Empty for a graph built in code; such a state is restored onto the graph the playback already has.

### history

`PackedInt32Array` **history** = `[]`
- `void set_history(value: PackedInt32Array)`
- `PackedInt32Array get_history()`

The ids of the entered nodes, capped at the last 256. See [`FlowGraphPlayback.get_history()`](Class-FlowGraphPlayback#get_history).

### layout_version

`int` **layout_version** = `1`
- `void set_layout_version(value: int)`
- `int get_layout_version()`

The version of the layout of this resource, so later engine versions can read old savegames.

### node_memory

`Array` **node_memory** = `[]`
- `void set_node_memory(value: Array)`
- `Array get_node_memory()`

One `Dictionary` per graph level (same order as [`node_stack`](#node_stack)) that maps node ids to the value the node stored with [`FlowGraphPlayback.set_node_memory()`](Class-FlowGraphPlayback#set_node_memory). Only nodes that stored something appear.

### node_stack

`PackedInt32Array` **node_stack** = `[]`
- `void set_node_stack(value: PackedInt32Array)`
- `PackedInt32Array get_node_stack()`

The current node id of every graph level, outermost first. The last entry is the current node. Empty if the playback was not playing.

### variables

`Dictionary` **variables** = `{}`
- `void set_variables(value: Dictionary)`
- `Dictionary get_variables()`

A copy of the values of the blackboard.

### waiting

`bool` **waiting** = `false`
- `void set_waiting(value: bool)`
- `bool is_waiting()`

`true` if the current node waited when the state was taken. A restored waiting playback does not enter the node again; it emits [`node_waiting`](Class-FlowGraphPlayback#node_waiting) and waits.

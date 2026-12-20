# FlowGraphState

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#256](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/256)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Saved state of a [FlowGraphPlayback](Class-FlowGraphPlayback), for savegames.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Constants](#constants)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [graph_path](#graph_path)<br>
&emsp;4.2\. [history](#history)<br>
&emsp;4.3\. [layout_version](#layout_version)<br>
&emsp;4.4\. [node_memory](#node_memory)<br>
&emsp;4.5\. [node_stack](#node_stack)<br>
&emsp;4.6\. [variables](#variables)<br>
&emsp;4.7\. [waiting](#waiting)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


[`FlowGraphPlayback.get_state()`](Class-FlowGraphPlayback#get_state) fills a `FlowGraphState`; [`FlowGraphPlayback.set_state()`](Class-FlowGraphPlayback#set_state) restores it. Save it like any resource, or store it inside your own savegame resource.

The state names the node on every graph level; the graphs of inner levels follow from the [FlowSubgraphNode](Class-FlowSubgraphNode)s of the outer levels, so only the main graph is stored (`graph_path`). If the graph changed since the state was saved (nodes removed), [`FlowGraphPlayback.set_state()`](Class-FlowGraphPlayback#set_state) fails with `ERR_INVALID_DATA`.

**C++ (GDExtension)**
```cpp
Ref<FlowGraphState> state = player->get_playback()->get_state();
ResourceSaver::get_singleton()->save(state, "user://flow_state.tres");

// Later:
Ref<FlowGraphState> loaded = ResourceLoader::get_singleton()->load("user://flow_state.tres");
player->get_playback()->set_state(loaded);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [graph_path](#graph_path) | `""` |
| 0.1.0 | `PackedInt32Array` | [history](#history) | `PackedInt32Array()` |
| 0.1.0 | `int` | [layout_version](#layout_version) | `1` |
| 0.1.0 | `Array` | [node_memory](#node_memory) | `[]` |
| 0.1.0 | `PackedInt32Array` | [node_stack](#node_stack) | `PackedInt32Array()` |
| 0.1.0 | `Dictionary` | [variables](#variables) | `{}` |
| 0.1.0 | `bool` | [waiting](#waiting) | `false` |

## Constants


| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `STATE_LAYOUT_VERSION` | 1 | The layout version this engine writes. |

## Property Descriptions


### graph_path
`String` **graph_path** = `""`
- `void set_graph_path(value: String)`
- `String get_graph_path()`

The main graph, as `uid://` text when the graph has a UID, else as path. Empty for a graph built in code.

### history
`PackedInt32Array` **history** = `PackedInt32Array()`
- `void set_history(value: PackedInt32Array)`
- `PackedInt32Array get_history()`

See [`FlowGraphPlayback.get_history()`](Class-FlowGraphPlayback#get_history).

### layout_version
`int` **layout_version** = `1`
- `void set_layout_version(value: int)`
- `int get_layout_version()`

The version of this layout, `STATE_LAYOUT_VERSION` when saved. A newer version is refused by [`FlowGraphPlayback.set_state()`](Class-FlowGraphPlayback#set_state).

### node_memory
`Array` **node_memory** = `[]`
- `void set_node_memory(value: Array)`
- `Array get_node_memory()`

One [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) per graph level: node id to the value stored with [`FlowGraphPlayback.set_node_memory()`](Class-FlowGraphPlayback#set_node_memory). Only nodes that stored a value are listed.

### node_stack
`PackedInt32Array` **node_stack** = `PackedInt32Array()`
- `void set_node_stack(value: PackedInt32Array)`
- `PackedInt32Array get_node_stack()`

The current node id on every graph level, main graph first. Empty when the playback did not play.

### variables
`Dictionary` **variables** = `{}`
- `void set_variables(value: Dictionary)`
- `Dictionary get_variables()`

A copy of the variables of the blackboard.

### waiting
`bool` **waiting** = `false`
- `void set_waiting(value: bool)`
- `bool is_waiting()`

If `true`, the current node was waiting.

## Example

**GDScript**
```gdscript
ResourceSaver.save(player.get_playback().get_state(), "user://quest_state.tres")
# Later:
var state := load("user://quest_state.tres") as FlowGraphState
player.get_playback().set_state(state)
```

**C#**
```csharp
ResourceSaver.Save(player.GetPlayback().GetState(), "user://quest_state.tres");
// Later:
var state = GD.Load<FlowGraphState>("user://quest_state.tres");
player.GetPlayback().SetState(state);
```

## Guides

- [Dialogue and cutscenes](Dialogue-And-Cutscenes)
- [Dialogue graphs](Dialogue-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

# FlowGraphPlayback

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#256](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/256)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Walks a [FlowGraph](Class-FlowGraph) like a state machine.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [event_emitted(name: `StringName`, arguments: `Array`)](#event_emittedname-stringname-arguments-array)<br>
&emsp;4.2\. [finished(end_node_id: `int`)](#finishedend_node_id-int)<br>
&emsp;4.3\. [node_entered(node_id: `int`, node: `FlowNode`)](#node_enterednode_id-int-node-flownode)<br>
&emsp;4.4\. [node_exited(node_id: `int`, node: `FlowNode`)](#node_exitednode_id-int-node-flownode)<br>
&emsp;4.5\. [node_waiting(node_id: `int`, node: `FlowNode`)](#node_waitingnode_id-int-node-flownode)<br>
&emsp;4.6\. [started()](#started)<br>
&emsp;4.7\. [stopped()](#stopped)<br>
&emsp;4.8\. [variable_changed(name: `StringName`, value: `Variant`)](#variable_changedname-stringname-value-variant)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum EnterResult](#enum-enterresult)<br>
&emsp;5.2\. [enum TravelMode](#enum-travelmode)<br>
6\. [Constants](#constants)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [blackboard](#blackboard)<br>
&emsp;7.2\. [max_data_depth](#max_data_depth)<br>
&emsp;7.3\. [max_steps_per_advance](#max_steps_per_advance)<br>
&emsp;7.4\. [max_subgraph_depth](#max_subgraph_depth)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [advance](#advance)<br>
&emsp;8.2\. [advance_to_exit](#advance_to_exit)<br>
&emsp;8.3\. [choose](#choose)<br>
&emsp;8.4\. [emit_event](#emit_event)<br>
&emsp;8.5\. [get_available_exits](#get_available_exits)<br>
&emsp;8.6\. [get_current_graph](#get_current_graph)<br>
&emsp;8.7\. [get_current_node](#get_current_node)<br>
&emsp;8.8\. [get_current_node_id](#get_current_node_id)<br>
&emsp;8.9\. [get_graph](#get_graph)<br>
&emsp;8.10\. [get_graph_stack_depth](#get_graph_stack_depth)<br>
&emsp;8.11\. [get_history](#get_history)<br>
&emsp;8.12\. [get_input_value](#get_input_value)<br>
&emsp;8.13\. [get_node_input_value](#get_node_input_value)<br>
&emsp;8.14\. [get_node_memory](#get_node_memory)<br>
&emsp;8.15\. [get_state](#get_state)<br>
&emsp;8.16\. [get_travel_path](#get_travel_path)<br>
&emsp;8.17\. [get_variable](#get_variable)<br>
&emsp;8.18\. [has_variable](#has_variable)<br>
&emsp;8.19\. [is_playing](#is_playing)<br>
&emsp;8.20\. [is_waiting](#is_waiting)<br>
&emsp;8.21\. [process](#process)<br>
&emsp;8.22\. [set_node_memory](#set_node_memory)<br>
&emsp;8.23\. [set_state](#set_state)<br>
&emsp;8.24\. [set_variable](#set_variable)<br>
&emsp;8.25\. [start](#start)<br>
&emsp;8.26\. [stop](#stop)<br>
&emsp;8.27\. [travel](#travel)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowGraphPlayback` runs a [FlowGraph](Class-FlowGraph): it knows the current node, moves along flow connections, reads data inputs on demand, enters subgraphs, keeps variables in a [FlowBlackboard](Class-FlowBlackboard), and tells the game what happens through signals. Its state can be saved into a [FlowGraphState](Class-FlowGraphState) and restored later (savegames). [FlowGraphPlayer](Class-FlowGraphPlayer) plays it in the scene tree; you can also use a playback on its own.

**Steps.** `start()` enters the start node. Each entered node runs its [`FlowNode._enter()`](Class-FlowNode#_enter); a node that continues leaves through the flow output from [`FlowNode._choose_exit()`](Class-FlowNode#_choose_exit), and the playback enters the connected node in the same call. This repeats until a node waits (`ENTER_RESULT_WAIT`), the graph ends ([FlowEndNode](Class-FlowEndNode) or a flow output without a connection), or the playback is stopped. Everything runs synchronously on the calling thread.

**Waiting.** A waiting node holds the playback (`is_waiting()`). Continue with `advance()`, `advance_to_exit()` or `choose()`. Nodes that wait for time implement [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting), driven by `process()`. To wait for a signal, connect the signal to `advance()` (one-shot) in [`FlowNode._enter()`](Class-FlowNode#_enter).

**Data.** Data nodes are not entered. When a node reads `get_input_value()`, the playback evaluates the connected output ([`FlowNode._evaluate_output()`](Class-FlowNode#_evaluate_output)) and, recursively, its inputs. An unconnected input reads the default value of its [FlowPort](Class-FlowPort); an unconnected input of a [FlowExpressionNode](Class-FlowExpressionNode) reads the variable of the same name, if there is one.

**Subgraphs.** A [FlowSubgraphNode](Class-FlowSubgraphNode) pushes its graph and starts it; when that graph ends, the playback returns to the subgraph node and continues through the output named like the end name (see [`FlowSubgraphNode.exit_names`](Class-FlowSubgraphNode#exit_names)) or `out`. Node ids in signals and methods belong to the graph on top of the stack (`get_current_graph()`).

**Control from signal handlers.** Signal handlers and nodes may call `stop()`, `start()`, `advance()` or `travel()`; the step that emitted the signal then returns without touching the state.

**Guards.** `max_steps_per_advance`, `max_data_depth` and `max_subgraph_depth` stop endless loops and runaway recursion (the Web build has a small stack): the playback prints an error, stops and returns `ERR_CYCLIC_LINK`.

**Debugging.** When the game runs from the editor with a debugger attached (debug builds only), every playback reports its current node to the editor, and the FlowGraph dock highlights that node. Pick the playback in the dock's menu bar when several run; **Follow** opens subgraphs and centers the view. Release exports send nothing. Graphs are matched by resource path, so graphs created in code or made local to a scene cannot be shown.

**C++ (GDExtension)**
```cpp
Ref<FlowGraphPlayback> playback;
playback.instantiate();
playback->connect("event_emitted", callable_mp(this, &MyNode::_on_event));
playback->connect("finished", callable_mp(this, &MyNode::_on_finished));
Error err = playback->start(graph); // graph: Ref<FlowGraph>
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `FlowBlackboard` | [blackboard](#blackboard) |  |
| 0.1.0 | `int` | [max_data_depth](#max_data_depth) | `256` |
| 0.1.0 | `int` | [max_steps_per_advance](#max_steps_per_advance) | `1024` |
| 0.1.0 | `int` | [max_subgraph_depth](#max_subgraph_depth) | `64` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [advance](#advance)() |
| 0.1.0 | `Error` | [advance_to_exit](#advance_to_exit)(port: `StringName`) |
| 0.1.0 | `Error` | [choose](#choose)(exit_index: `int`) |
| 0.1.0 | `void` | [emit_event](#emit_event)(name: `StringName`, arguments: `Array` = `[]`) |
| 0.1.0 | `FlowExit[]` | [get_available_exits](#get_available_exits)() |
| 0.1.0 | `FlowGraph` | [get_current_graph](#get_current_graph)() const |
| 0.1.0 | `FlowNode` | [get_current_node](#get_current_node)() const |
| 0.1.0 | `int` | [get_current_node_id](#get_current_node_id)() const |
| 0.1.0 | `FlowGraph` | [get_graph](#get_graph)() const |
| 0.1.0 | `int` | [get_graph_stack_depth](#get_graph_stack_depth)() const |
| 0.1.0 | `PackedInt32Array` | [get_history](#get_history)() const |
| 0.1.0 | `Variant` | [get_input_value](#get_input_value)(port: `StringName`) |
| 0.1.0 | `Variant` | [get_node_input_value](#get_node_input_value)(node_id: `int`, port: `StringName`) |
| 0.1.0 | `Variant` | [get_node_memory](#get_node_memory)() const |
| 0.1.0 | `FlowGraphState` | [get_state](#get_state)() const |
| 0.1.0 | `PackedInt32Array` | [get_travel_path](#get_travel_path)(to_id: `int`) const |
| 0.1.0 | `Variant` | [get_variable](#get_variable)(name: `StringName`) const |
| 0.1.0 | `bool` | [has_variable](#has_variable)(name: `StringName`) const |
| 0.1.0 | `bool` | [is_playing](#is_playing)() const |
| 0.1.0 | `bool` | [is_waiting](#is_waiting)() const |
| 0.1.0 | `void` | [process](#process)(delta: `float`) |
| 0.1.0 | `void` | [set_node_memory](#set_node_memory)(value: `Variant`) |
| 0.1.0 | `Error` | [set_state](#set_state)(state: `FlowGraphState`) |
| 0.1.0 | `void` | [set_variable](#set_variable)(name: `StringName`, value: `Variant`) |
| 0.1.0 | `Error` | [start](#start)(graph: `FlowGraph`, from_id: `int` = `-1`) |
| 0.1.0 | `void` | [stop](#stop)() |
| 0.1.0 | `Error` | [travel](#travel)(to_id: `int`, mode: `TravelMode` = `0`) |

## Signals


### event_emitted(name: `StringName`, arguments: `Array`)

Emitted by a [FlowEmitEventNode](Class-FlowEmitEventNode) or by `emit_event()`.

### finished(end_node_id: `int`)

Emitted when the main graph ends, with the id of the end node (or of the node whose flow output had no connection).

### node_entered(node_id: `int`, node: `FlowNode`)

Emitted when a node becomes the current node, before it runs.

### node_exited(node_id: `int`, node: `FlowNode`)

Emitted when the playback leaves a node.

### node_waiting(node_id: `int`, node: `FlowNode`)

Emitted when the current node waits, and by `set_state()` when it restores a waiting node. Show dialog lines or choices here.

### started()

Emitted by `start()` before the first node is entered.

### stopped()

Emitted by `stop()`, also when a guard stopped the playback.

### variable_changed(name: `StringName`, value: `Variant`)

Emitted when a variable of the `blackboard` changes, also when another playback changed a shared blackboard.

## Enumerations


### enum EnterResult

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `ENTER_RESULT_CONTINUE` | 0 | The node is done; the playback leaves it through [`FlowNode._choose_exit()`](Class-FlowNode#_choose_exit). |
| 0.1.0 | `ENTER_RESULT_WAIT` | 1 | The node waits until `advance()`, `advance_to_exit()`, `choose()` or its [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting) continues. |
| 0.1.0 | `ENTER_RESULT_END` | 2 | The node ends its graph, like a [FlowEndNode](Class-FlowEndNode). |
| 0.1.0 | `ENTER_RESULT_MAX` | 3 | Represents the size of the `EnterResult` enum. |

### enum TravelMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `TRAVEL_MODE_WALK` | 0 | Walk along the shortest flow path and run the nodes on the way. |
| 0.1.0 | `TRAVEL_MODE_TELEPORT` | 1 | Jump to the target node directly. |
| 0.1.0 | `TRAVEL_MODE_MAX` | 2 | Represents the size of the `TravelMode` enum. |

## Constants


| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `START_NODE_DEFAULT` | -1 | Starts at [`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id). |

## Property Descriptions


### blackboard
`FlowBlackboard` **blackboard**
- `void set_blackboard(value: FlowBlackboard)`
- `FlowBlackboard get_blackboard()`

The variables of the playback. A new empty blackboard by default; share one between playbacks for common state (quests, dialogs). Setting `null` creates a new empty one. `variable_changed` repeats its changes.

### max_data_depth
`int` **max_data_depth** = `256`
- `void set_max_data_depth(value: int)`
- `int get_max_data_depth()`

The deepest chain of data pulls (a node reading an input that reads an input ...). Deeper chains, usually data cycles, stop the playback with an error.

### max_steps_per_advance
`int` **max_steps_per_advance** = `1024`
- `void set_max_steps_per_advance(value: int)`
- `int get_max_steps_per_advance()`

The most nodes entered in one call (`start()`, `advance()`, `travel()` ...). More, usually a flow loop without a waiting node, stops the playback with an error.

### max_subgraph_depth
`int` **max_subgraph_depth** = `64`
- `void set_max_subgraph_depth(value: int)`
- `int get_max_subgraph_depth()`

The most nested graph levels. More, usually a graph that contains itself, stops the playback with an error.

## Method Descriptions


### advance
`Error` **advance**()

Continues from the waiting node through the exit its [`FlowNode._choose_exit()`](Class-FlowNode#_choose_exit) returns. Returns `ERR_UNAVAILABLE` if no node is waiting.

### advance_to_exit
`Error` **advance_to_exit**(port: `StringName`)

Continues from the waiting node through its flow output `port`. Returns `ERR_UNAVAILABLE` if no node is waiting and `ERR_INVALID_PARAMETER` if the node has no such flow output.

### choose
`Error` **choose**(exit_index: `int`)

Continues from the waiting node through the exit at `exit_index` of `get_available_exits()`. Returns `ERR_UNAVAILABLE` for a disabled exit.

### emit_event
`void` **emit_event**(name: `StringName`, arguments: `Array` = `[]`)

Emits `event_emitted`. Used by [FlowEmitEventNode](Class-FlowEmitEventNode) and by custom node types.

### get_available_exits
`FlowExit[]` **get_available_exits**()

Returns the ways to leave the current node, from [`FlowNode._get_available_exits()`](Class-FlowNode#_get_available_exits): by default one [FlowExit](Class-FlowExit) per flow output. [`FlowExit.node_id`](Class-FlowExit#node_id) is filled with the connected node. Use it to build choice menus, then call `choose()`.

### get_current_graph
`FlowGraph` **get_current_graph**() const

Returns the graph on top of the stack: the graph of a running subgraph, else the graph passed to `start()`.

### get_current_node
`FlowNode` **get_current_node**() const

Returns the current node of `get_current_graph()`, or `null` when the playback does not play.

### get_current_node_id
`int` **get_current_node_id**() const

Returns the id of the current node in `get_current_graph()`, or `-1` when the playback does not play.

### get_graph
`FlowGraph` **get_graph**() const

Returns the graph passed to `start()` (or restored by `set_state()`). It stays set after the playback finished.

### get_graph_stack_depth
`int` **get_graph_stack_depth**() const

Returns the number of graph levels: `1` in the main graph, one more per running subgraph, `0` when the playback does not play.

### get_history
`PackedInt32Array` **get_history**() const

Returns the ids of the entered nodes since `start()`, oldest first, on all graph levels. Only the last 256 entries are kept.

### get_input_value
`Variant` **get_input_value**(port: `StringName`)

Returns the value of the data input `port` of the node that is being entered, processed or evaluated. Call it from the runtime virtual methods of [FlowNode](Class-FlowNode). A connected input evaluates its source node; an unconnected input reads the port's default value.

### get_node_input_value
`Variant` **get_node_input_value**(node_id: `int`, port: `StringName`)

Returns the value of the data input `port` of the node `node_id` in `get_current_graph()`, at any time. For tools and debugging.

### get_node_memory
`Variant` **get_node_memory**() const

Returns the runtime value that the node that is being entered, processed or evaluated stored with `set_node_memory()`, or `null`.

### get_state
`FlowGraphState` **get_state**() const

Returns the current state: graph, node on every graph level, node memory, history, variables and the waiting flag. Save it with [ResourceSaver](Class-ResourceSaver) and restore it with `set_state()`.

### get_travel_path
`PackedInt32Array` **get_travel_path**(to_id: `int`) const

Returns the shortest flow path from the current node to `to_id` in `get_current_graph()`, both included, or an empty array.

### get_variable
`Variant` **get_variable**(name: `StringName`) const

Returns the value of a variable of the `blackboard`, or `null`.

### has_variable
`bool` **has_variable**(name: `StringName`) const

Returns `true` if the `blackboard` has the variable.

### is_playing
`bool` **is_playing**() const

Returns `true` between `start()` and the end of the graph or `stop()`.

### is_waiting
`bool` **is_waiting**() const

Returns `true` while the current node waits (`ENTER_RESULT_WAIT`).

### process
`void` **process**(delta: `float`)

Calls [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting) of the waiting node and continues when it returns `true`. Does nothing when no node waits through [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting). [FlowGraphPlayer](Class-FlowGraphPlayer) calls it for you.

### set_node_memory
`void` **set_node_memory**(value: `Variant`)

Stores a runtime value for the node that is being entered, processed or evaluated, for example the elapsed time of a wait. Node memory belongs to the graph level and is part of `get_state()`; resources are shared between graphs, so keep runtime data here and not in node properties.

### set_state
`Error` **set_state**(state: `FlowGraphState`)

Restores a state from `get_state()`. The graph is loaded from [`FlowGraphState.graph_path`](Class-FlowGraphState#graph_path) unless the playback already has it; a graph without a path (built in code) is restored onto the current graph, so call `start()` first. A waiting state emits `node_waiting` again; a state saved between two nodes enters the current node again.

### set_variable
`void` **set_variable**(name: `StringName`, value: `Variant`)

Sets a variable of the `blackboard`.

### start
`Error` **start**(graph: `FlowGraph`, from_id: `int` = `-1`)

Starts `graph` at `from_id`, or at [`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id) for `START_NODE_DEFAULT`, and runs until a node waits or the graph ends. Declared variables that the `blackboard` does not have yet are added with their default values; existing values are kept. The first start of a graph validates it and prints its issues as warnings. Returns `ERR_INVALID_DATA` if the start node does not exist.

### stop
`void` **stop**()

Stops the playback and emits `stopped`.

### travel
`Error` **travel**(to_id: `int`, mode: `TravelMode` = `0`)

Moves to the node `to_id` of `get_current_graph()`. `TRAVEL_MODE_WALK` follows `get_travel_path()`: every node on the way is entered and exited (their effects run, waits are skipped, subgraphs are not entered); returns `ERR_CANT_RESOLVE` without a path. `TRAVEL_MODE_TELEPORT` leaves the current node and enters `to_id` directly.

## Example

**GDScript**
```gdscript
var playback := FlowGraphPlayback.new()
playback.node_waiting.connect(func(id, node): print("Waiting at ", node.get_title()))
playback.finished.connect(func(end_id): print("Done"))
playback.start(preload("res://quests/intro.tres"))
# Later, for example when the player presses a button:
if playback.is_waiting():
    playback.advance()
```

**C#**
```csharp
var playback = new FlowGraphPlayback();
playback.NodeWaiting += (id, node) => GD.Print("Waiting at ", node.GetTitle());
playback.Finished += endId => GD.Print("Done");
playback.Start(GD.Load<FlowGraph>("res://quests/intro.tres"));
// Later, for example when the player presses a button:
if (playback.IsWaiting())
{
    playback.Advance();
}
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph debugger](Flow-Graph-Debugger)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

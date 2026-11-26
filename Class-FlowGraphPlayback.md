# FlowGraphPlayback

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [FlowGraph](Class-FlowGraph): current node, exits, travel, data pulls, subgraphs, variables, save and restore.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [event_emitted(name: `StringName`, arguments: `Array`)](#event_emittedname-stringname-arguments-array)<br>
&emsp;5.2\. [finished(end_node_id: `int`)](#finishedend_node_id-int)<br>
&emsp;5.3\. [node_entered(node_id: `int`, node: `FlowNode`)](#node_enterednode_id-int-node-flownode)<br>
&emsp;5.4\. [node_exited(node_id: `int`, node: `FlowNode`)](#node_exitednode_id-int-node-flownode)<br>
&emsp;5.5\. [node_waiting(node_id: `int`, node: `FlowNode`)](#node_waitingnode_id-int-node-flownode)<br>
&emsp;5.6\. [started](#started)<br>
&emsp;5.7\. [stopped](#stopped)<br>
&emsp;5.8\. [variable_changed(name: `StringName`, value: `Variant`)](#variable_changedname-stringname-value-variant)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum EnterResult](#enum-enterresult)<br>
&emsp;6.2\. [enum TravelMode](#enum-travelmode)<br>
7\. [Constants](#constants)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [blackboard](#blackboard)<br>
&emsp;8.2\. [max_data_depth](#max_data_depth)<br>
&emsp;8.3\. [max_steps_per_advance](#max_steps_per_advance)<br>
&emsp;8.4\. [max_subgraph_depth](#max_subgraph_depth)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [advance](#advance)<br>
&emsp;9.2\. [advance_to_exit](#advance_to_exit)<br>
&emsp;9.3\. [choose](#choose)<br>
&emsp;9.4\. [emit_event](#emit_event)<br>
&emsp;9.5\. [get_available_exits](#get_available_exits)<br>
&emsp;9.6\. [get_current_graph](#get_current_graph)<br>
&emsp;9.7\. [get_current_node](#get_current_node)<br>
&emsp;9.8\. [get_current_node_id](#get_current_node_id)<br>
&emsp;9.9\. [get_graph](#get_graph)<br>
&emsp;9.10\. [get_graph_stack_depth](#get_graph_stack_depth)<br>
&emsp;9.11\. [get_history](#get_history)<br>
&emsp;9.12\. [get_input_value](#get_input_value)<br>
&emsp;9.13\. [get_node_input_value](#get_node_input_value)<br>
&emsp;9.14\. [get_node_memory](#get_node_memory)<br>
&emsp;9.15\. [get_state](#get_state)<br>
&emsp;9.16\. [get_travel_path](#get_travel_path)<br>
&emsp;9.17\. [get_variable](#get_variable)<br>
&emsp;9.18\. [has_variable](#has_variable)<br>
&emsp;9.19\. [is_playing](#is_playing)<br>
&emsp;9.20\. [is_waiting](#is_waiting)<br>
&emsp;9.21\. [process](#process)<br>
&emsp;9.22\. [set_node_memory](#set_node_memory)<br>
&emsp;9.23\. [set_state](#set_state)<br>
&emsp;9.24\. [set_variable](#set_variable)<br>
&emsp;9.25\. [start](#start)<br>
&emsp;9.26\. [stop](#stop)<br>
&emsp;9.27\. [travel](#travel)
<!-- /toc -->

## Description

A [FlowGraphPlayback](Class-FlowGraphPlayback) walks a [FlowGraph](Class-FlowGraph) like a state machine. [`start()`](#start) enters the start node; from there the playback follows flow connections node by node until a node waits ([`is_waiting()`](#is_waiting)), the graph ends ([`finished`](#finished)) or you call [`stop()`](#stop). Everything is synchronous and single-threaded; there is no file access except [`set_state()`](#set_state) loading the graph. Use [FlowGraphPlayer](Class-FlowGraphPlayer) to play a graph in the scene tree, or create a playback yourself (for example for a dialogue that has no node).

**Entering a node.** For every node the playback emits [`node_entered`](#node_entered), calls the node's `_enter()` ([`FlowNode._enter()`](Class-FlowNode#_enter)), and then acts on the [`EnterResult`](#enum-enterresult): `ENTER_RESULT_CONTINUE` asks the node for its exit (`_choose_exit()`), calls `_exit()`, emits [`node_exited`](#node_exited) and enters the node behind that exit. `ENTER_RESULT_WAIT` holds the playback at the node and emits [`node_waiting`](#node_waiting). `ENTER_RESULT_END` ends the graph (or returns from a subgraph).

**Waiting.** A waiting playback continues with [`advance()`](#advance), [`advance_to_exit()`](#advance_to_exit) or [`choose()`](#choose). A node can wait for time ([`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting), driven by [`process()`](#process)) or for anything else: connect a signal to [`advance`](#advance) with `CONNECT_ONE_SHOT` in `_enter()`.

**Dead ends.** A flow output without a connection ends the graph like a [FlowEndNode](Class-FlowEndNode), without an error. [`finished`](#finished) then reports the id of that node.

**Re-entrancy.** Every call that moves the playback ([`start()`](#start), [`advance()`](#advance), [`advance_to_exit()`](#advance_to_exit), [`choose()`](#choose), [`travel()`](#travel), [`stop()`](#stop), [`set_state()`](#set_state)) starts a new run. A run that notices a newer one, because a signal handler or a node called one of these methods, returns without touching the state. So signal handlers may control the playback.

**Guards.** [`max_steps_per_advance`](#max_steps_per_advance), [`max_data_depth`](#max_data_depth) and [`max_subgraph_depth`](#max_subgraph_depth) stop endless loops. Exceeding one prints an error, stops the playback ([`stopped`](#stopped)) and returns `ERR_CYCLIC_LINK`.

**Validation.** At the first [`start()`](#start) of a graph per playback, [`FlowGraph.validate()`](Class-FlowGraph#validate) runs and its issues are printed as warnings. The playback still starts. A missing start node fails [`start()`](#start) with `ERR_INVALID_DATA`.

**GDScript**
```gdscript
var graph := FlowGraph.new()
var start := graph.add_node(FlowStartNode.new())
var say := FlowEmitEventNode.new()
say.event_name = &"say"
say.arguments = ["Hello"]
var say_id := graph.add_node(say)
var end := graph.add_node(FlowEndNode.new())
graph.connect_nodes(start, "out", say_id, "in")
graph.connect_nodes(say_id, "out", end, "in")

var playback := FlowGraphPlayback.new()
playback.event_emitted.connect(func(name, args): print(name, " ", args))
playback.finished.connect(func(end_id): print("finished at ", end_id))
playback.start(graph) # prints "say ["Hello"]", then "finished at 3"
```

**C#**
```csharp
var graph = new FlowGraph();
int start = graph.AddNode(new FlowStartNode());
var say = new FlowEmitEventNode { EventName = "say", Arguments = ["Hello"] };
int sayId = graph.AddNode(say);
int end = graph.AddNode(new FlowEndNode());
graph.ConnectNodes(start, "out", sayId, "in");
graph.ConnectNodes(sayId, "out", end, "in");

var playback = new FlowGraphPlayback();
playback.EventEmitted += (name, args) => GD.Print(name, " ", args);
playback.Finished += endId => GD.Print("finished at ", endId);
playback.Start(graph);
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraphPlayback> playback;
playback.instantiate();
playback->connect("event_emitted", callable_mp(this, &MyNode::_on_event));
playback->connect("finished", callable_mp(this, &MyNode::_on_finished));
Error err = playback->start(graph); // graph: Ref<FlowGraph>
```

## Tutorials

- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `FlowBlackboard` | [blackboard](#blackboard) | a new empty blackboard |
| `int` | [max_data_depth](#max_data_depth) | `256` |
| `int` | [max_steps_per_advance](#max_steps_per_advance) | `1024` |
| `int` | [max_subgraph_depth](#max_subgraph_depth) | `64` |

## Methods

| Return | Signature |
|---|---|
| `Error` | [advance](#advance)() |
| `Error` | [advance_to_exit](#advance_to_exit)(port: `StringName`) |
| `Error` | [choose](#choose)(exit_index: `int`) |
| `void` | [emit_event](#emit_event)(name: `StringName`, arguments: `Array` = `[]`) |
| `FlowExit[]` | [get_available_exits](#get_available_exits)() |
| `FlowGraph` | [get_current_graph](#get_current_graph)() const |
| `FlowNode` | [get_current_node](#get_current_node)() const |
| `int` | [get_current_node_id](#get_current_node_id)() const |
| `FlowGraph` | [get_graph](#get_graph)() const |
| `int` | [get_graph_stack_depth](#get_graph_stack_depth)() const |
| `PackedInt32Array` | [get_history](#get_history)() const |
| `Variant` | [get_input_value](#get_input_value)(port: `StringName`) |
| `Variant` | [get_node_input_value](#get_node_input_value)(node_id: `int`, port: `StringName`) |
| `Variant` | [get_node_memory](#get_node_memory)() const |
| `FlowGraphState` | [get_state](#get_state)() const |
| `PackedInt32Array` | [get_travel_path](#get_travel_path)(to_id: `int`) const |
| `Variant` | [get_variable](#get_variable)(name: `StringName`) const |
| `bool` | [has_variable](#has_variable)(name: `StringName`) const |
| `bool` | [is_playing](#is_playing)() const |
| `bool` | [is_waiting](#is_waiting)() const |
| `void` | [process](#process)(delta: `float`) |
| `void` | [set_node_memory](#set_node_memory)(value: `Variant`) |
| `Error` | [set_state](#set_state)(state: `FlowGraphState`) |
| `void` | [set_variable](#set_variable)(name: `StringName`, value: `Variant`) |
| `Error` | [start](#start)(graph: `FlowGraph`, from_id: `int` = `-1`) |
| `void` | [stop](#stop)() |
| `Error` | [travel](#travel)(to_id: `int`, mode: `FlowGraphPlayback.TravelMode` = `TRAVEL_MODE_WALK`) |

## Signals

### event_emitted(name: `StringName`, arguments: `Array`)

Emitted by a [FlowEmitEventNode](Class-FlowEmitEventNode) when it is entered, and by [`emit_event()`](#emit_event). This is how a graph talks to the game.

### finished(end_node_id: `int`)

Emitted when the graph ends: at a [FlowEndNode](Class-FlowEndNode), or at a node whose flow output has no connection. `end_node_id` is the id of that node. The playback is no longer playing afterwards. A subgraph that ends does not emit this; only the outermost graph does.

### node_entered(node_id: `int`, node: `FlowNode`)

Emitted when a node is entered, before its `_enter()` runs. For a [FlowSubgraphNode](Class-FlowSubgraphNode) it is emitted first, and then again for the nodes of the inner graph (ids of the inner graph). Also emitted for the nodes passed by [`travel()`](#travel) in walk mode.

### node_exited(node_id: `int`, node: `FlowNode`)

Emitted when a node was left, after its `_exit()`. A subgraph node is left when the inner graph has ended.

### node_waiting(node_id: `int`, node: `FlowNode`)

Emitted when a node returned `ENTER_RESULT_WAIT`, and when [`set_state()`](#set_state) restores a waiting playback. [FlowGraphPlayer](Class-FlowGraphPlayer) uses it to switch its processing on. Use it to show a dialogue line or choices.

### started

Emitted by [`start()`](#start) before the first node is entered.

### stopped

Emitted by [`stop()`](#stop), and when a guard stopped the playback. Not emitted when the graph ended normally ([`finished`](#finished)).

### variable_changed(name: `StringName`, value: `Variant`)

Emitted when a variable of the blackboard changes (it re-emits [`FlowBlackboard.variable_changed`](Class-FlowBlackboard#variable_changed)).

## Enumerations

### enum EnterResult

What a node tells the playback after `_enter()`.

| Constant | Value | Description |
|---|---|---|
| `ENTER_RESULT_CONTINUE` | 0 | Continue at the exit returned by `_choose_exit()`. |
| `ENTER_RESULT_WAIT` | 1 | Hold the playback at this node until [`advance()`](#advance), [`advance_to_exit()`](#advance_to_exit) or [`choose()`](#choose) (or `_process_waiting()` returns `true`). |
| `ENTER_RESULT_END` | 2 | End the graph here. In a subgraph this returns to the subgraph node. |
| `ENTER_RESULT_MAX` | 3 | Represents the size of the `EnterResult` enum. |

### enum TravelMode

| Constant | Value | Description |
|---|---|---|
| `TRAVEL_MODE_WALK` | 0 | Follow the shortest flow path ([`get_travel_path()`](#get_travel_path)): every node on the way is entered and exited, so side effects (variables, events) happen. Waits are skipped and subgraphs are not entered. The target is then entered normally. |
| `TRAVEL_MODE_TELEPORT` | 1 | Leave the current node and enter the target directly. No node in between runs. |
| `TRAVEL_MODE_MAX` | 2 | Represents the size of the `TravelMode` enum. |

## Constants

| Constant | Value | Description |
|---|---|---|
| `START_NODE_DEFAULT` | -1 | Value of `from_id` that means "start at the start node of the graph". |

## Property Descriptions

### blackboard

`FlowBlackboard` **blackboard** = a new empty blackboard
- `void set_blackboard(value: FlowBlackboard)`
- `FlowBlackboard get_blackboard()`

The variable values of the graph. A playback always has a blackboard: a new empty one by default, and assigning `null` creates a fresh one. Assign a shared blackboard to let several playbacks exchange state. [`start()`](#start) and the entry of a subgraph add the variables the graph declares ([`FlowGraph.variables`](Class-FlowGraph#variables)) that are missing, with their default value; existing values are kept.

### max_data_depth

`int` **max_data_depth** = `256`
- `void set_max_data_depth(value: int)`
- `int get_max_data_depth()`

How deep data pulls may nest (an expression reading a variable reading ...). It is the C++ recursion depth, so it protects the stack, especially on Web. Exceeding it fails the run with `ERR_CYCLIC_LINK`. Values below 1 are set to 1.

### max_steps_per_advance

`int` **max_steps_per_advance** = `1024`
- `void set_max_steps_per_advance(value: int)`
- `int get_max_steps_per_advance()`

The most nodes one call ([`start()`](#start), [`advance()`](#advance), ...) may enter before it fails with `ERR_CYCLIC_LINK`. This catches a flow loop without a waiting node. Values below 1 are set to 1.

### max_subgraph_depth

`int` **max_subgraph_depth** = `64`
- `void set_max_subgraph_depth(value: int)`
- `int get_max_subgraph_depth()`

How deep subgraphs may nest. Exceeding it (for example a graph that contains itself) fails the run with `ERR_CYCLIC_LINK`. Values below 1 are set to 1.

## Method Descriptions

### advance

`Error` **advance**()

Continues a waiting playback through the exit that the waiting node's `_choose_exit()` returns (by default its first flow output). Returns `ERR_UNAVAILABLE` if the playback is not waiting. Returns `ERR_CYCLIC_LINK` if a guard stopped the run.

### advance_to_exit

`Error` **advance_to_exit**(port: `StringName`)

Continues a waiting playback through the flow output `port` of the waiting node. Returns `ERR_UNAVAILABLE` if the playback is not waiting, and `ERR_INVALID_PARAMETER` if the node has no flow output of that name.

### choose

`Error` **choose**(exit_index: `int`)

Continues a waiting playback through the exit at `exit_index` of [`get_available_exits()`](#get_available_exits). Returns `ERR_PARAMETER_RANGE_ERROR` for a bad index and `ERR_UNAVAILABLE` if the exit is disabled or the playback is not waiting.

### emit_event

`void` **emit_event**(name: `StringName`, arguments: `Array` = `[]`)

Emits [`event_emitted`](#event_emitted). Nodes use it to talk to the game; [FlowEmitEventNode](Class-FlowEmitEventNode) calls it.

### get_available_exits

`FlowExit[]` **get_available_exits**()

Returns the exits of the current node as [FlowExit](Class-FlowExit)s, for a choice menu. By default there is one exit per flow output; a node overrides `_get_available_exits()` to add labels or disable entries. The `node_id` of each exit is the node behind it, or `-1` if the output has no connection. Prints an error and returns an empty array when not playing.

### get_current_graph

`FlowGraph` **get_current_graph**() const

Returns the graph the current node belongs to: the played graph, or the inner graph while a subgraph runs. Returns the graph passed to [`start()`](#start) when the playback is not playing.

### get_current_node

`FlowNode` **get_current_node**() const

Returns the current node, or `null` when not playing.

### get_current_node_id

`int` **get_current_node_id**() const

Returns the id of the current node in [`get_current_graph()`](#get_current_graph), or `-1` when not playing.

### get_graph

`FlowGraph` **get_graph**() const

Returns the graph passed to [`start()`](#start) (the outermost graph), or `null`.

### get_graph_stack_depth

`int` **get_graph_stack_depth**() const

Returns how many graphs are running: `1` for the played graph, `2` inside a subgraph, and so on. `0` when not playing.

### get_history

`PackedInt32Array` **get_history**() const

Returns the ids of the nodes that were entered, oldest first, across all graph levels. Capped at the last 256. Cleared by [`start()`](#start).

### get_input_value

`Variant` **get_input_value**(port: `StringName`)

For node implementations: returns the value of the data input `port` of the node that is being entered, processed or evaluated. A connected input pulls the value from the source node (calling its `_evaluate_output()`); an unconnected input returns the default value of the port. An unconnected input of a [FlowExpressionNode](Class-FlowExpressionNode) reads the blackboard variable of the same name if it exists (else `null`). Prints an error outside of a node call; use [`get_node_input_value()`](#get_node_input_value) then.

### get_node_input_value

`Variant` **get_node_input_value**(node_id: `int`, port: `StringName`)

Returns the value of the data input `port` of the node `node_id` in the current graph, like [`get_input_value()`](#get_input_value) but from outside a node call. For example to show the current value of a node in a debug panel.

### get_node_memory

`Variant` **get_node_memory**() const

For node implementations: returns the runtime value that the node being entered, processed or evaluated stored with [`set_node_memory()`](#set_node_memory), or `null`. The memory is kept per graph level and is part of [`get_state()`](#get_state).

### get_state

`FlowGraphState` **get_state**() const

Returns the state of the playback as a [FlowGraphState](Class-FlowGraphState) for a savegame: graph path, current node per graph level, node memory, history, variables and whether a node waits.

### get_travel_path

`PackedInt32Array` **get_travel_path**(to_id: `int`) const

Returns the ids of the nodes on the shortest flow path from the current node to `to_id` in the current graph, both ends included. Empty if there is no path. See [`FlowGraph.find_flow_path()`](Class-FlowGraph#find_flow_path).

### get_variable

`Variant` **get_variable**(name: `StringName`) const

Returns the value of the blackboard variable `name`, or `null` if it has none.

### has_variable

`bool` **has_variable**(name: `StringName`) const

Returns `true` if the blackboard has a value for `name`.

### is_playing

`bool` **is_playing**() const

Returns `true` between [`start()`](#start) (or a restored state) and the end or [`stop()`](#stop). A waiting playback is playing.

### is_waiting

`bool` **is_waiting**() const

Returns `true` if the current node returned `ENTER_RESULT_WAIT` and no `advance()` came yet.

### process

`void` **process**(delta: `float`)

Gives the waiting node time: calls its `_process_waiting()` and, if that returns `true`, continues like [`advance()`](#advance). Does nothing when no node waits through `_process_waiting()` (for example when it waits for a signal). [FlowGraphPlayer](Class-FlowGraphPlayer) calls this for you; with a bare playback call it every frame (or only while the waiting node needs it).

### set_node_memory

`void` **set_node_memory**(value: `Variant`)

For node implementations: stores a runtime value for the node that is being entered, processed or evaluated (for example the elapsed time of a wait). Node resources are shared and must not hold runtime state; this is the place for it. The value is saved by [`get_state()`](#get_state), so use types that can be saved.

### set_state

`Error` **set_state**(state: `FlowGraphState`)

Restores a saved state. The graph is loaded from `state.graph_path` unless the playback already plays it; a state without a path (a graph built in code) is restored onto the graph the playback has. The graph stack, node memory, history and variables are restored. If the state was waiting, [`node_waiting`](#node_waiting) is emitted and the playback waits again; otherwise the current node is entered again. Returns `ERR_CANT_OPEN` if the graph can't be loaded, `ERR_INVALID_DATA` if the state names a node the graph does not have, and `ERR_FILE_UNRECOGNIZED` if the state was saved by a newer engine version.

Connections that a waiting node made in `_enter()` (for example a signal connected to [`advance()`](#advance)) are not part of the state. Make them again in a handler of [`node_waiting`](#node_waiting).

### set_variable

`void` **set_variable**(name: `StringName`, value: `Variant`)

Sets a blackboard variable. Emits [`variable_changed`](#variable_changed).

### start

`Error` **start**(graph: `FlowGraph`, from_id: `int` = `-1`)

Plays `graph` from the node `from_id`, or from the start node of the graph if `from_id` is `-1`. Replaces a running playback without emitting [`stopped`](#stopped); emits [`started`](#started), then runs until a node waits or the graph ends. Returns `ERR_INVALID_PARAMETER` for a `null` graph, `ERR_INVALID_DATA` if the start node (or `from_id`) does not exist, and `ERR_CYCLIC_LINK` if a guard stopped the run.

### stop

`void` **stop**()

Stops the playback, forgets the current node and emits [`stopped`](#stopped). Does nothing when not playing. A pending `advance()` call (for example from a one-shot signal) then prints an error and returns `ERR_UNAVAILABLE`.

### travel

`Error` **travel**(to_id: `int`, mode: `FlowGraphPlayback.TravelMode` = `TRAVEL_MODE_WALK`)

Moves the playback to the node `to_id` of the current graph, for example to jump to a quest stage. The current node is left first, and a wait ends. See [`TravelMode`](#enum-travelmode). Returns `ERR_UNCONFIGURED` when not playing, `ERR_DOES_NOT_EXIST` for an unknown node and `ERR_CANT_RESOLVE` if walking finds no flow path.

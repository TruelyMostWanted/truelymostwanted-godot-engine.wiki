# FlowGraphPlayer

**Inherits:** [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays a [FlowGraph](Class-FlowGraph) in the scene tree.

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
&emsp;5.6\. [started()](#started)<br>
&emsp;5.7\. [stopped()](#stopped)<br>
&emsp;5.8\. [variable_changed(name: `StringName`, value: `Variant`)](#variable_changedname-stringname-value-variant)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum CallbackModeProcess](#enum-callbackmodeprocess)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [autostart](#autostart)<br>
&emsp;7.2\. [blackboard](#blackboard)<br>
&emsp;7.3\. [callback_mode_process](#callback_mode_process)<br>
&emsp;7.4\. [graph](#graph)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_playback](#get_playback)<br>
&emsp;8.2\. [is_playing](#is_playing)<br>
&emsp;8.3\. [play](#play)<br>
&emsp;8.4\. [stop](#stop)
<!-- /toc -->

## Description

A `FlowGraphPlayer` is a thin node around a [FlowGraphPlayback](Class-FlowGraphPlayback) (like [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) around its animations): it plays `graph`, optionally when it is ready (`autostart`), drives waiting nodes from the scene tree and repeats all signals of the playback. Use `get_playback()` for everything else (choices, travel, variables, save and restore).

**Processing.** The player processes only while the current node waits through [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting) (for example a [FlowWaitNode](Class-FlowWaitNode)); an idle player, or one that waits for the game (a dialog line, a signal), costs nothing per frame. `callback_mode_process` chooses the physics or the idle frame; in `CALLBACK_MODE_PROCESS_MANUAL`, call [`FlowGraphPlayback.process()`](Class-FlowGraphPlayback#process) yourself. Pausing follows [`Node.process_mode`](Class-Node#process_mode).

**GDScript**
```gdscript
@onready var player: FlowGraphPlayer = $FlowGraphPlayer
@onready var label: Label = $Label

func _ready():
    player.node_entered.connect(func(id, node): label.text = node.get_title())
    player.finished.connect(func(end_id): label.text = "Done")
    player.play()
```

**C#**
```csharp
public override void _Ready()
{
    var player = GetNode<FlowGraphPlayer>("FlowGraphPlayer");
    var label = GetNode<Label>("Label");
    player.NodeEntered += (id, node) => label.Text = node.GetTitle();
    player.Finished += endId => label.Text = "Done";
    player.Play();
}
```

**C++ (GDExtension)**
```cpp
void Dialogue::_ready() {
	player = get_node<FlowGraphPlayer>("FlowGraphPlayer");
	player->connect("event_emitted", Callable(this, "_on_event"));
	player->play();
}

void Dialogue::_on_event(const StringName &p_name, const Array &p_arguments) {
	if (p_name == StringName("say")) {
		label->set_text(p_arguments[0]);
	}
}
```

## Tutorials

- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [autostart](#autostart) | `false` |
| `FlowBlackboard` | [blackboard](#blackboard) |  |
| `CallbackModeProcess` | [callback_mode_process](#callback_mode_process) | `1` |
| `FlowGraph` | [graph](#graph) |  |

## Methods

| Return | Signature |
|---|---|
| `FlowGraphPlayback` | [get_playback](#get_playback)() const |
| `bool` | [is_playing](#is_playing)() const |
| `Error` | [play](#play)(from_id: `int` = `-1`) |
| `void` | [stop](#stop)() |

## Signals

### event_emitted(name: `StringName`, arguments: `Array`)

Repeats [`FlowGraphPlayback.event_emitted`](Class-FlowGraphPlayback#event_emitted).

### finished(end_node_id: `int`)

Repeats [`FlowGraphPlayback.finished`](Class-FlowGraphPlayback#finished).

### node_entered(node_id: `int`, node: `FlowNode`)

Repeats [`FlowGraphPlayback.node_entered`](Class-FlowGraphPlayback#node_entered).

### node_exited(node_id: `int`, node: `FlowNode`)

Repeats [`FlowGraphPlayback.node_exited`](Class-FlowGraphPlayback#node_exited).

### node_waiting(node_id: `int`, node: `FlowNode`)

Repeats [`FlowGraphPlayback.node_waiting`](Class-FlowGraphPlayback#node_waiting).

### started()

Repeats [`FlowGraphPlayback.started`](Class-FlowGraphPlayback#started).

### stopped()

Repeats [`FlowGraphPlayback.stopped`](Class-FlowGraphPlayback#stopped).

### variable_changed(name: `StringName`, value: `Variant`)

Repeats [`FlowGraphPlayback.variable_changed`](Class-FlowGraphPlayback#variable_changed).

## Enumerations

### enum CallbackModeProcess

| Constant | Value | Description |
|---|---|---|
| `CALLBACK_MODE_PROCESS_PHYSICS` | 0 | Process waiting nodes during physics frames (`Node.NOTIFICATION_INTERNAL_PHYSICS_PROCESS`). |
| `CALLBACK_MODE_PROCESS_IDLE` | 1 | Process waiting nodes during process frames (`Node.NOTIFICATION_INTERNAL_PROCESS`). |
| `CALLBACK_MODE_PROCESS_MANUAL` | 2 | Do not process; call [`FlowGraphPlayback.process()`](Class-FlowGraphPlayback#process) yourself. |
| `CALLBACK_MODE_PROCESS_MAX` | 3 | Represents the size of the `CallbackModeProcess` enum. |

## Property Descriptions

### autostart
`bool` **autostart** = `false`
- `void set_autostart(value: bool)`
- `bool is_autostart()`

If `true`, the player plays `graph` when it is ready (not in the editor).

### blackboard
`FlowBlackboard` **blackboard**
- `void set_blackboard(value: FlowBlackboard)`
- `FlowBlackboard get_blackboard()`

An optional blackboard for the variables, for example one shared by several players. If `null`, the playback uses its own blackboard.

### callback_mode_process
`CallbackModeProcess` **callback_mode_process** = `1`
- `void set_callback_mode_process(value: CallbackModeProcess)`
- `CallbackModeProcess get_callback_mode_process()`

When waiting nodes are processed.

### graph
`FlowGraph` **graph**
- `void set_graph(value: FlowGraph)`
- `FlowGraph get_graph()`

The graph to play.

## Method Descriptions

### get_playback
`FlowGraphPlayback` **get_playback**() const

Returns the playback of this player.

### is_playing
`bool` **is_playing**() const

Returns `true` while the graph plays. See [`FlowGraphPlayback.is_playing()`](Class-FlowGraphPlayback#is_playing).

### play
`Error` **play**(from_id: `int` = `-1`)

Starts `graph` at `from_id`, or at its start node for `-1`. See [`FlowGraphPlayback.start()`](Class-FlowGraphPlayback#start). Returns `ERR_UNCONFIGURED` without a graph.

### stop
`void` **stop**()

Stops the playback.

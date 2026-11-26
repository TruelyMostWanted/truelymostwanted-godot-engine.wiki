# FlowGraphPlayer

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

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
&emsp;5.6\. [started](#started)<br>
&emsp;5.7\. [stopped](#stopped)<br>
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

A [FlowGraphPlayer](Class-FlowGraphPlayer) is a thin front end for a [FlowGraphPlayback](Class-FlowGraphPlayback), like an `AnimationPlayer` is for an animation. Set [`graph`](#graph), call [`play()`](#play) (or enable [`autostart`](#autostart)) and connect the signals. The node forwards all signals of the playback, so you can connect them here instead of on the playback. [`get_playback()`](#get_playback) returns the playback for everything else: waiting, choices, travel, variables, save and restore.

**Processing.** The player processes only while the current node waits through `_process_waiting()` (for example a [FlowWaitNode](Class-FlowWaitNode)). A stopped, finished or signal-waiting player costs nothing per frame. [`callback_mode_process`](#callback_mode_process) selects idle or physics frames, or none: in manual mode you call `get_playback().process(delta)` yourself. Pausing follows `process_mode` of the node like any node. Processing is off in the editor.

**GDScript**
```gdscript
extends Control

@onready var label: Label = $Label
@onready var player: FlowGraphPlayer = $FlowGraphPlayer

func _ready() -> void:
	player.event_emitted.connect(_on_event)
	player.finished.connect(func(_end_id): label.text = "The end")
	player.play()

func _on_event(name: StringName, arguments: Array) -> void:
	if name == &"say":
		label.text = arguments[0]
```

**C#**
```csharp
public partial class Dialogue : Control
{
    public override void _Ready()
    {
        var label = GetNode<Label>("Label");
        var player = GetNode<FlowGraphPlayer>("FlowGraphPlayer");
        player.EventEmitted += (name, arguments) =>
        {
            if (name == "say")
            {
                label.Text = (string)arguments[0];
            }
        };
        player.Finished += endId => label.Text = "The end";
        player.Play();
    }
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
| `FlowBlackboard` | [blackboard](#blackboard) | `null` |
| `FlowGraphPlayer.CallbackModeProcess` | [callback_mode_process](#callback_mode_process) | `1` (`CALLBACK_MODE_PROCESS_IDLE`) |
| `FlowGraph` | [graph](#graph) | `null` |

## Methods

| Return | Signature |
|---|---|
| `FlowGraphPlayback` | [get_playback](#get_playback)() const |
| `bool` | [is_playing](#is_playing)() const |
| `Error` | [play](#play)(from_id: `int` = `-1`) |
| `void` | [stop](#stop)() |

## Signals

The signals are forwarded from the playback; see [FlowGraphPlayback](Class-FlowGraphPlayback#signals) for when they are emitted.

### event_emitted(name: `StringName`, arguments: `Array`)

### finished(end_node_id: `int`)

### node_entered(node_id: `int`, node: `FlowNode`)

### node_exited(node_id: `int`, node: `FlowNode`)

### node_waiting(node_id: `int`, node: `FlowNode`)

### started

### stopped

### variable_changed(name: `StringName`, value: `Variant`)

## Enumerations

### enum CallbackModeProcess

| Constant | Value | Description |
|---|---|---|
| `CALLBACK_MODE_PROCESS_PHYSICS` | 0 | The playback is processed in the physics frame (`NOTIFICATION_INTERNAL_PHYSICS_PROCESS`). |
| `CALLBACK_MODE_PROCESS_IDLE` | 1 | The playback is processed in the idle frame (`NOTIFICATION_INTERNAL_PROCESS`). |
| `CALLBACK_MODE_PROCESS_MANUAL` | 2 | The player does not process. Call `get_playback().process(delta)` yourself. |
| `CALLBACK_MODE_PROCESS_MAX` | 3 | Represents the size of the `CallbackModeProcess` enum. |

## Property Descriptions

### autostart

`bool` **autostart** = `false`
- `void set_autostart(value: bool)`
- `bool is_autostart()`

If `true`, the player calls [`play()`](#play) when the node is ready, if a graph is set. Not in the editor.

### blackboard

`FlowBlackboard` **blackboard** = `null`
- `void set_blackboard(value: FlowBlackboard)`
- `FlowBlackboard get_blackboard()`

An optional blackboard to share with other players or the game. It is given to the playback; with `null` the playback uses its own. See [`FlowGraphPlayback.blackboard`](Class-FlowGraphPlayback#blackboard).

### callback_mode_process

`FlowGraphPlayer.CallbackModeProcess` **callback_mode_process** = `1`
- `void set_callback_mode_process(value: FlowGraphPlayer.CallbackModeProcess)`
- `FlowGraphPlayer.CallbackModeProcess get_callback_mode_process()`

When the playback is processed, see [`CallbackModeProcess`](#enum-callbackmodeprocess).

### graph

`FlowGraph` **graph** = `null`
- `void set_graph(value: FlowGraph)`
- `FlowGraph get_graph()`

The graph that [`play()`](#play) plays. Changing it does not restart a running playback.

## Method Descriptions

### get_playback

`FlowGraphPlayback` **get_playback**() const

Returns the playback of this player. It exists as long as the player; use it for [`advance()`](Class-FlowGraphPlayback#advance), [`choose()`](Class-FlowGraphPlayback#choose), [`travel()`](Class-FlowGraphPlayback#travel), variables, [`get_state()`](Class-FlowGraphPlayback#get_state) and [`set_state()`](Class-FlowGraphPlayback#set_state).

### is_playing

`bool` **is_playing**() const

Returns `true` while a graph plays, also while a node waits. Same as [`FlowGraphPlayback.is_playing()`](Class-FlowGraphPlayback#is_playing).

### play

`Error` **play**(from_id: `int` = `-1`)

Plays [`graph`](#graph) from the node `from_id`, or from its start node. Same as [`FlowGraphPlayback.start()`](Class-FlowGraphPlayback#start). Returns `ERR_UNCONFIGURED` if no graph is set.

### stop

`void` **stop**()

Stops the playback. Same as [`FlowGraphPlayback.stop()`](Class-FlowGraphPlayback#stop).

# FlowGraphPlayer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#256](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/256)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Plays a [FlowGraph](https://docs.godotengine.org/en/stable/classes/class_flowgraph.html) in the scene tree.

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
&emsp;5.1\. [enum CallbackModeProcess](#enum-callbackmodeprocess)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [autostart](#autostart)<br>
&emsp;6.2\. [blackboard](#blackboard)<br>
&emsp;6.3\. [callback_mode_process](#callback_mode_process)<br>
&emsp;6.4\. [graph](#graph)<br>
&emsp;6.5\. [subtitle_player](#subtitle_player)<br>
&emsp;6.6\. [voice_player](#voice_player)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_playback](#get_playback)<br>
&emsp;7.2\. [is_playing](#is_playing)<br>
&emsp;7.3\. [is_voicing](#is_voicing)<br>
&emsp;7.4\. [play](#play)<br>
&emsp;7.5\. [process](#process)<br>
&emsp;7.6\. [stop](#stop)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowGraphPlayer` is a thin node around a [FlowGraphPlayback](https://docs.godotengine.org/en/stable/classes/class_flowgraphplayback.html) (like [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) around its animations): it plays `graph`, optionally when it is ready (`autostart`), drives waiting nodes from the scene tree and repeats all signals of the playback. Use `get_playback()` for everything else (choices, travel, variables, save and restore).

**Processing.** The player processes only while the current node waits through `FlowNode._process_waiting()` (for example a [FlowWaitNode](https://docs.godotengine.org/en/stable/classes/class_flowwaitnode.html)); an idle player, or one that waits for the game (a dialog line, a signal), costs nothing per frame. `callback_mode_process` chooses the physics or the idle frame; in `CALLBACK_MODE_PROCESS_MANUAL`, call `process()` yourself. Pausing follows `Node.process_mode`.

**Voices.** The player voices every waiting [DialogueLineNode](https://docs.godotengine.org/en/stable/classes/class_dialoguelinenode.html) by its `DialogueLineNode.get_voice_source()`: the recorded stream on `voice_player`, or text to speech with the speaker's persona. The voice stops when the line is left. Without a voice player, recorded voices are left to the game (`node_waiting`).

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

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [autostart](#autostart) | `false` |
| 0.1.0 | `FlowBlackboard` | [blackboard](#blackboard) |  |
| 0.1.0 | `CallbackModeProcess` | [callback_mode_process](#callback_mode_process) | `1` |
| 0.1.0 | `FlowGraph` | [graph](#graph) |  |
| 0.1.0 | `NodePath` | [subtitle_player](#subtitle_player) | `NodePath("")` |
| 0.1.0 | `NodePath` | [voice_player](#voice_player) | `NodePath("")` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `FlowGraphPlayback` | [get_playback](#get_playback)() const |
| 0.1.0 | `bool` | [is_playing](#is_playing)() const |
| 0.1.0 | `bool` | [is_voicing](#is_voicing)() const |
| 0.1.0 | `Error` | [play](#play)(from_id: `int` = `-1`) |
| 0.1.0 | `void` | [process](#process)(delta: `float`) |
| 0.1.0 | `void` | [stop](#stop)() |

## Signals


### event_emitted(name: `StringName`, arguments: `Array`)

Repeats `FlowGraphPlayback.event_emitted`.

### finished(end_node_id: `int`)

Repeats `FlowGraphPlayback.finished`.

### node_entered(node_id: `int`, node: `FlowNode`)

Repeats `FlowGraphPlayback.node_entered`.

### node_exited(node_id: `int`, node: `FlowNode`)

Repeats `FlowGraphPlayback.node_exited`.

### node_waiting(node_id: `int`, node: `FlowNode`)

Repeats `FlowGraphPlayback.node_waiting`.

### started()

Repeats `FlowGraphPlayback.started`.

### stopped()

Repeats `FlowGraphPlayback.stopped`.

### variable_changed(name: `StringName`, value: `Variant`)

Repeats `FlowGraphPlayback.variable_changed`.

## Enumerations


### enum CallbackModeProcess

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `CALLBACK_MODE_PROCESS_PHYSICS` | 0 | Process waiting nodes during physics frames (`Node.NOTIFICATION_INTERNAL_PHYSICS_PROCESS`). |
| 0.1.0 | `CALLBACK_MODE_PROCESS_IDLE` | 1 | Process waiting nodes during process frames (`Node.NOTIFICATION_INTERNAL_PROCESS`). |
| 0.1.0 | `CALLBACK_MODE_PROCESS_MANUAL` | 2 | Do not process; call `process()` yourself. |
| 0.1.0 | `CALLBACK_MODE_PROCESS_MAX` | 3 | Represents the size of the `CallbackModeProcess` enum. |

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

### subtitle_player
`NodePath` **subtitle_player** = `NodePath("")`
- `void set_subtitle_player(value: NodePath)`
- `NodePath get_subtitle_player()`

A [SubtitlePlayer](https://docs.godotengine.org/en/stable/classes/class_subtitleplayer.html) that shows the segments of a `DialogueLineNode` with a `DialogueLineNode.subtitle_path` and no recorded voice. The player must not have a `SubtitlePlayer.sync_node` (if it has one, a warning is printed once and nothing is shown); this node keeps the clock, so a segment that is still spoken delays the next one. If empty, the line is still timed and spoken, but nothing is shown.

### voice_player
`NodePath` **voice_player** = `NodePath("")`
- `void set_voice_player(value: NodePath)`
- `NodePath get_voice_player()`

An [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html), [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) or [AudioStreamPlayer3D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer3d.html) for the recorded voices of dialogue lines. A waiting [DialogueLineNode](https://docs.godotengine.org/en/stable/classes/class_dialoguelinenode.html) is voiced before `node_waiting` is emitted:

- `DialogueLineNode.VOICE_SOURCE_STREAM`: `DialogueLineNode.load_voice()` is played on this player. If `voice_player` is empty, the line is not voiced. The stream is released when the voice ends or the line is left.
- `DialogueLineNode.VOICE_SOURCE_TTS`: `TTSServer.speak_with_persona()` speaks `DialogueLineNode.get_translated_text()` with the speaker's persona, with or without `voice_player`. Without a speech engine the line stays text only.

The voice stops when the line is left (`FlowGraphPlayback.advance()`, a choice, travel or `stop()`) or the player leaves the tree. Text to speech stops with `TTSServer.stop()`, which also ends other speech of the game. For `DialogueLineNode.ADVANCE_MODE_AFTER_VOICE` the `DialogueLineNode.advance_delay` counts from the real end of the voice. On the Web, audio starts only after the first user input: before it a recorded voice may never finish, and an `DialogueLineNode.ADVANCE_MODE_AFTER_VOICE` line waits for `FlowGraphPlayback.advance()`.

## Method Descriptions


### get_playback
`FlowGraphPlayback` **get_playback**() const

Returns the playback of this player.

### is_playing
`bool` **is_playing**() const

Returns `true` while the graph plays. See `FlowGraphPlayback.is_playing()`.

### is_voicing
`bool` **is_voicing**() const

Returns `true` while the player voices the waiting line (see `voice_player`): from the start of the voice until the stream finishes, the utterance ends, or the line is left.

### play
`Error` **play**(from_id: `int` = `-1`)

Starts `graph` at `from_id`, or at its start node for `-1`. See `FlowGraphPlayback.start()`. Returns `ERR_UNCONFIGURED` without a graph.

### process
`void` **process**(delta: `float`)

Processes the waiting node by `delta` seconds, like `FlowGraphPlayback.process()`, but holds the time back while the line is voiced (see `is_voicing()`), so a `DialogueLineNode.ADVANCE_MODE_AFTER_VOICE` line waits for the end of its voice. Called by the player itself, except in `CALLBACK_MODE_PROCESS_MANUAL`.

### stop
`void` **stop**()

Stops the playback.

## Example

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

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

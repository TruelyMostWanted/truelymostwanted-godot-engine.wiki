# CutscenePlayer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486) [!517](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/517) [!516](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/516)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays, skips and subtitles a [Cutscene](Class-Cutscene).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [finished()](#finished)<br>
&emsp;4.2\. [skip_progress(ratio: `float`)](#skip_progressratio-float)<br>
&emsp;4.3\. [skipped()](#skipped)<br>
&emsp;4.4\. [started()](#started)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [animation_player](#animation_player)<br>
&emsp;5.2\. [cutscene](#cutscene)<br>
&emsp;5.3\. [scene_parent](#scene_parent)<br>
&emsp;5.4\. [skip_action](#skip_action)<br>
&emsp;5.5\. [subtitle_player](#subtitle_player)<br>
&emsp;5.6\. [video_player](#video_player)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [is_playing](#is_playing)<br>
&emsp;6.2\. [play](#play)<br>
&emsp;6.3\. [prepare](#prepare)<br>
&emsp;6.4\. [skip](#skip)<br>
&emsp;6.5\. [stop](#stop)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

A thin node, set up once per game in the cutscene layer: nothing is wired per cutscene. It plays a [Cutscene](Class-Cutscene) on `animation_player` (an animation of the current scene), on the first [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) of a scene it instances under `scene_parent`, or on `video_player`. While it plays, `subtitle_player` follows the clock (its `SubtitlePlayer.sync_node` is set and restored afterwards), so subtitles come from the audio keys of the animation or the subtitle path of the video. There is no own clock or state: they belong to the player that is driven, and pausing follows its `Node.process_mode`.

**Skipping** (`skip_action` or `skip()`): a scene animation seeks to its end with update, so value tracks get their end values and each method track calls its last key at or before the end once; method keys in between are not called. Put an action that must always happen on the last key of its track, or into the graph after the cutscene. Audio keys stop. A video stops. Then `skipped` and `finished` are emitted, and an instanced scene is freed.

With a [FlowGraphPlayer](Class-FlowGraphPlayer), set `FlowGraphPlayer.cutscene_player` and use [FlowCutsceneNode](Class-FlowCutsceneNode)s.




**Note:** On the Web, loading runs on the main thread over the following frames: call `prepare()` during a fade. Video decoding is software-only there; 720p is recommended.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `NodePath` | [animation_player](#animation_player) | `NodePath("")` |
| 0.3.0 | `Cutscene` | [cutscene](#cutscene) | |
| 0.3.0 | `NodePath` | [scene_parent](#scene_parent) | `NodePath("")` |
| 0.3.0 | `StringName` | [skip_action](#skip_action) | `&"ui_cancel"` |
| 0.3.0 | `NodePath` | [subtitle_player](#subtitle_player) | `NodePath("")` |
| 0.3.0 | `NodePath` | [video_player](#video_player) | `NodePath("")` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `bool` | [is_playing](#is_playing)() const |
| 0.3.0 | `void` | [play](#play)() |
| 0.3.0 | `void` | [prepare](#prepare)() |
| 0.3.0 | `void` | [skip](#skip)() |
| 0.3.0 | `void` | [stop](#stop)() |

## Signals

### finished()

Emitted when the cutscene ended: played to its end, skipped (after `skipped`) or failed to start. Not emitted by `stop()`.

### skip_progress(ratio: `float`)

Emitted every frame while `skip_action` is held for a cutscene with `Cutscene.skip_hold_time`, with the ratio from `0.0` to `1.0`, and with `0.0` when it is released or the cutscene ends.

### skipped()

Emitted when the cutscene was skipped, right before `finished`.

### started()

Emitted when the cutscene starts playing, after its scene or video is loaded.

## Property Descriptions

### animation_player
`NodePath` **animation_player** = `NodePath("")`
- `void set_animation_player(value: NodePath)`
- `NodePath get_animation_player()`

The [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) of the current scene that plays `Cutscene.SOURCE_ANIMATION` cutscenes.

### cutscene
`Cutscene` **cutscene**
- `void set_cutscene(value: Cutscene)`
- `Cutscene get_cutscene()`

The cutscene that `prepare()` and `play()` use.

### scene_parent
`NodePath` **scene_parent** = `NodePath("")`
- `void set_scene_parent(value: NodePath)`
- `NodePath get_scene_parent()`

The node the scene of a `Cutscene.SOURCE_SCENE` cutscene is added to while it plays. Empty means this node.

### skip_action
`StringName` **skip_action** = `&"ui_cancel"`
- `void set_skip_action(value: StringName)`
- `StringName get_skip_action()`

The input action that skips a skippable cutscene, read in `Node._unhandled_input()` only while one plays. With `Cutscene.skip_hold_time` it must be held that long. Empty means no input skips.

### subtitle_player
`NodePath` **subtitle_player** = `NodePath("")`
- `void set_subtitle_player(value: NodePath)`
- `NodePath get_subtitle_player()`

The [SubtitlePlayer](Class-SubtitlePlayer) that shows the subtitles of the cutscene. Its `SubtitlePlayer.sync_node` points at the playing [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) or [VideoStreamPlayer](Class-VideoStreamPlayer) while the cutscene plays and is restored afterwards.

### video_player
`NodePath` **video_player** = `NodePath("")`
- `void set_video_player(value: NodePath)`
- `NodePath get_video_player()`

The [VideoStreamPlayer](Class-VideoStreamPlayer) that plays `Cutscene.SOURCE_VIDEO` cutscenes, usually full-screen and styled by the game. Its stream is set for the cutscene and cleared afterwards; its `VideoStreamPlayer.audio_track` follows `Cutscene.get_video_audio_track()`.

## Method Descriptions

### is_playing
`bool` **is_playing**() const

Returns `true` from `play()` until the cutscene finished, was skipped or stopped, also while `play()` still waits for the loading.

### play
`void` **play**()

Plays `cutscene`, after `stop()` of the one that plays. Calls `prepare()` first if needed: a scene or video cutscene then starts when it is loaded, and `started` is emitted at that moment. If the cutscene cannot play (no player, a missing animation, a file that does not load), an error is printed and `finished` is emitted, so a graph that waits for it goes on. Does nothing in the editor.

### prepare
`void` **prepare**()

Loads `cutscene` ahead with a [LoadRequest](Class-LoadRequest): a scene is built in slices and stays outside the tree until `play()`, a video is loaded as a resource. Does nothing for an animation of the current scene, or if this cutscene is already prepared. A prepared cutscene that is never played is released when another one is prepared or this node is freed.

### skip
`void` **skip**()

Skips the playing cutscene to its end (see the description) and emits `skipped`, then `finished`. While the cutscene still loads, the load is canceled and both signals are emitted. Does nothing if nothing plays or the cutscene is not `Cutscene.skippable`.

### stop
`void` **stop**()

Ends the playing cutscene without its end state and without signals, like `AnimationPlayer.stop()`: the values of an animation stay where they are, a video stops, an instanced scene is freed and the subtitles stop.

## Example

**GDScript**
```gdscript
@onready var cutscenes: CutscenePlayer = $CutscenePlayer
@onready var skip_ring: TextureProgressBar = $SkipRing

func _ready() -> void:
	cutscenes.skip_progress.connect(func(ratio: float) -> void: skip_ring.value = ratio)
	cutscenes.finished.connect(_on_cutscene_finished)

func show_intro() -> void:
	cutscenes.cutscene = preload("res://cutscenes/intro_door.tres")
	cutscenes.prepare() # Loads the scene during the fade.
	await fade_out()
	cutscenes.play()
```

**C#**
```csharp
private CutscenePlayer _cutscenes;

public override void _Ready()
{
    _cutscenes = GetNode<CutscenePlayer>("CutscenePlayer");
    _cutscenes.SkipProgress += ratio => GetNode<TextureProgressBar>("SkipRing").Value = ratio;
    _cutscenes.Finished += OnCutsceneFinished;
}

public async void ShowIntro()
{
    _cutscenes.Cutscene = GD.Load<Cutscene>("res://cutscenes/intro_door.tres");
    _cutscenes.Prepare(); // Loads the scene during the fade.
    await FadeOut();
    _cutscenes.Play();
}
```

**C++ (GDExtension)**
```cpp
void Game::_ready() {
	cutscenes = get_node<CutscenePlayer>("CutscenePlayer");
	cutscenes->connect("skip_progress", callable_mp(this, &Game::_on_skip_progress));
	cutscenes->connect("finished", callable_mp(this, &Game::_on_cutscene_finished));
}

void Game::show_intro() {
	cutscenes->set_cutscene(ResourceLoader::get_singleton()->load("res://cutscenes/intro_door.tres"));
	cutscenes->prepare(); // Loads the scene during the fade.
	// ... fade out, then:
	cutscenes->play();
}
```

## Guides

- [Guide: Dialogue and Cutscenes](Dialogue-And-Cutscenes)
- [How to add a Node](How-To-Add-A-Node)

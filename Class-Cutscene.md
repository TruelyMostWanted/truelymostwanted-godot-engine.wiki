# Cutscene

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486) [!517](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/517) [!516](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/516)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Describes a linear, skippable sequence: an animation of the current scene, an animation of a scene instanced for it, or a pre-rendered video.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Source](#enum-source)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [animation](#animation)<br>
&emsp;5.2\. [scene_path](#scene_path)<br>
&emsp;5.3\. [skip_hold_time](#skip_hold_time)<br>
&emsp;5.4\. [skippable](#skippable)<br>
&emsp;5.5\. [video_audio_locales](#video_audio_locales)<br>
&emsp;5.6\. [video_path](#video_path)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [get_length](#get_length)<br>
&emsp;6.2\. [get_source](#get_source)<br>
&emsp;6.3\. [get_video_audio_track](#get_video_audio_track)<br>
&emsp;6.4\. [validate](#validate)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

A cutscene takes over the screen, plays a linear sequence and then returns control. This resource only describes what to play; the timeline stays in the [Animation](https://docs.godotengine.org/en/stable/classes/class_animation.html) or the [VideoStream](Class-VideoStream), and a [CutscenePlayer](Class-CutscenePlayer) plays it, skips it and points its [SubtitlePlayer](Class-SubtitlePlayer) at the clock. Voices of a scene animation are audio keys (their subtitles come from the audio streams), actions are method and value tracks. Branching belongs in a [FlowGraph](Class-FlowGraph): graph, cutscene, choice, cutscene.

The source follows from the properties (see `get_source()`): `video_path` plays a video, else `scene_path` instances a scene and plays `animation` on its first [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html), else `animation` plays on `CutscenePlayer.animation_player` in the current scene.

In the Inspector a cutscene shows a read-only preview: the source, the length, where the subtitles come from, the audio tracks per locale and the skip rule, plus the problems of `validate()`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `StringName` | [animation](#animation) | `&""` |
| 0.3.0 | `String` | [scene_path](#scene_path) | `""` |
| 0.3.0 | `float` | [skip_hold_time](#skip_hold_time) | `0.0` |
| 0.3.0 | `bool` | [skippable](#skippable) | `true` |
| 0.3.0 | `PackedStringArray` | [video_audio_locales](#video_audio_locales) | `PackedStringArray()` |
| 0.3.0 | `String` | [video_path](#video_path) | `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `float` | [get_length](#get_length)() const |
| 0.3.0 | `Source` | [get_source](#get_source)() const |
| 0.3.0 | `int` | [get_video_audio_track](#get_video_audio_track)() const |
| 0.3.0 | `PackedStringArray` | [validate](#validate)() const |

## Enumerations

### enum Source

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `SOURCE_NONE` | 0 | Nothing to play. |
| 0.3.0 | `SOURCE_ANIMATION` | 1 | An animation of the current scene, on `CutscenePlayer.animation_player`. |
| 0.3.0 | `SOURCE_SCENE` | 2 | An animation of a scene that is instanced under `CutscenePlayer.scene_parent` for the cutscene. |
| 0.3.0 | `SOURCE_VIDEO` | 3 | A pre-rendered video, on `CutscenePlayer.video_player`. |
| 0.3.0 | `SOURCE_MAX` | 4 | Represents the size of the `Source` enum. |

## Property Descriptions

### animation
`StringName` **animation** = `&""`
- `void set_animation(value: StringName)`
- `StringName get_animation()`

The animation to play: on `CutscenePlayer.animation_player` for `SOURCE_ANIMATION`, or on the first [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) of the instanced scene for `SOURCE_SCENE` (empty: its `AnimationPlayer.autoplay` animation).

### scene_path
`String` **scene_path** = `""`
- `void set_scene_path(value: String)`
- `String get_scene_path()`

The path of a [PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html) (`uid://` or `res://`) that is instanced for the cutscene and freed after it. `CutscenePlayer.prepare()` builds it in slices with `LoadRequest.add_scene()`.

### skip_hold_time
`float` **skip_hold_time** = `0.0`
- `void set_skip_hold_time(value: float)`
- `float get_skip_hold_time()`

The seconds `CutscenePlayer.skip_action` must be held to skip; `0.0` skips on press. While it is held, `CutscenePlayer.skip_progress` reports the ratio for a "hold to skip" ring. Negative values are set to `0.0`.

### skippable
`bool` **skippable** = `true`
- `void set_skippable(value: bool)`
- `bool is_skippable()`

If `false`, neither `CutscenePlayer.skip_action` nor `CutscenePlayer.skip()` skips this cutscene.

### video_audio_locales
`PackedStringArray` **video_audio_locales** = `PackedStringArray()`
- `void set_video_audio_locales(value: PackedStringArray)`
- `PackedStringArray get_video_audio_locales()`

The locale of each audio track of a multi-track video, by track index. The voice language picks `VideoStreamPlayer.audio_track` (see `get_video_audio_track()`), so one video file serves every voice language. If empty, the video path itself can be localized: [VideoStream](Class-VideoStream) paths follow the `&"audio"` channel of [ResourceLocalizationServer](Class-ResourceLocalizationServer).

### video_path
`String` **video_path** = `""`
- `void set_video_path(value: String)`
- `String get_video_path()`

The path of a [VideoStream](Class-VideoStream) (`uid://` or `res://`) played on `CutscenePlayer.video_player`. Its subtitles come from its `VideoStream.subtitle_path` or a sidecar file.

## Method Descriptions

### get_length
`float` **get_length**() const

Returns the length in seconds of the video, or of the scene's animation (read from the packed scene without instancing it; with an empty `animation`, the `AnimationPlayer.autoplay` animation). Returns `-1.0` for `SOURCE_ANIMATION` (only the [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) of the current scene knows it) or when it is unknown. Loads the file if it is not loaded yet: meant for tools and previews.

### get_source
`Source` **get_source**() const

Returns what this cutscene plays: `SOURCE_VIDEO` if `video_path` is set, else `SOURCE_SCENE` if `scene_path` is set, else `SOURCE_ANIMATION` if `animation` is set, else `SOURCE_NONE`.

### get_video_audio_track
`int` **get_video_audio_track**() const

Returns the audio track of the video for the current voice language (`TranslationServer.get_locale_for()` with `&"audio"`): the first locale of its locale chain (the locale, its parents, the closest locale, the fallback) that is listed in `video_audio_locales`, else `0`. Returns `-1` if `video_audio_locales` is empty; [CutscenePlayer](Class-CutscenePlayer) then leaves `VideoStreamPlayer.audio_track` as it is.

### validate
`PackedStringArray` **validate**() const

Returns the problems of this cutscene, empty if there are none: nothing to play, a `scene_path` and a `video_path` at once (the video wins), `video_audio_locales` without a video, empty or duplicate locales.

## Example

**GDScript**
```gdscript
var ending := Cutscene.new()
ending.video_path = "res://cutscenes/ending.ogv"
ending.video_audio_locales = PackedStringArray(["en", "de", "fr"]) # One audio track per voice language.
ending.skip_hold_time = 1.0
$CutscenePlayer.cutscene = ending
$CutscenePlayer.play()
```

**C#**
```csharp
var ending = new Cutscene();
ending.VideoPath = "res://cutscenes/ending.ogv";
ending.VideoAudioLocales = ["en", "de", "fr"]; // One audio track per voice language.
ending.SkipHoldTime = 1.0;
GetNode<CutscenePlayer>("CutscenePlayer").Cutscene = ending;
GetNode<CutscenePlayer>("CutscenePlayer").Play();
```

**C++ (GDExtension)**
```cpp
Ref<Cutscene> ending;
ending.instantiate();
ending->set_video_path("res://cutscenes/ending.ogv");
ending->set_video_audio_locales(PackedStringArray({ "en", "de", "fr" })); // One audio track per voice language.
ending->set_skip_hold_time(1.0);
CutscenePlayer *player = get_node<CutscenePlayer>("CutscenePlayer");
player->set_cutscene(ending);
player->play();
```

## Guides

- [Guide: Dialogue and Cutscenes](Dialogue-And-Cutscenes)
- [How to add a Resource](How-To-Add-A-Resource)

# SplashScreen

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399)

**Inherits:** [TransitionScreen](Class-TransitionScreen) < [CanvasLayer](https://docs.godotengine.org/en/stable/classes/class_canvaslayer.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A [TransitionScreen](Class-TransitionScreen) for the boot splash: shows logos or videos, then changes to the main scene.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [fade_in_duration](#fade_in_duration)<br>
&emsp;3.2\. [min_duration](#min_duration)<br>
&emsp;3.3\. [skippable](#skippable)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

A splash screen is the root of the scene set in `ProjectSettings.application/boot_splash/scene`. The engine shows the boot image first, then runs this scene instead of the main scene. The splash loads the main scene in the background, stays fully visible for at least [`TransitionScreen.min_duration`](Class-TransitionScreen#min_duration) seconds (two by default), can be skipped with any key, mouse button, touch or joypad button, then changes to the main scene and fades out over it.

If [`TransitionScreen.next_scene`](Class-TransitionScreen#next_scene) is empty, the splash changes to `ProjectSettings.application/run/main_scene`. Set it to show another scene first, for example a second splash or a language selection.

Animate the splash with an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) (autoplay) or a [VideoStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_videostreamplayer.html); connect [`TransitionScreen.skipped`](Class-TransitionScreen#skipped) to stop them. Give the background the color of `ProjectSettings.application/boot_splash/bg_color` so the splash follows the boot image without a visible change.

The splash does not run in headless runs, dedicated server exports or with `--quit-after`; the main scene starts directly. While it runs, [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition) returns `ERR_BUSY`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `float` | [fade_in_duration](#fade_in_duration) | `0.0` |
| 0.2.2 | `float` | [min_duration](#min_duration) | `2.0` |
| 0.2.2 | `bool` | [skippable](#skippable) | `true` |

## Property Descriptions

### fade_in_duration
`float` **fade_in_duration** = `0.0`
- `void set_fade_in_duration(value: float)`
- `float get_fade_in_duration()`

### min_duration
`float` **min_duration** = `2.0`
- `void set_min_duration(value: float)`
- `float get_min_duration()`

### skippable
`bool` **skippable** = `true`
- `void set_skippable(value: bool)`
- `bool is_skippable()`

## Guides

- [Load Requests](Load-Requests)
- [Project Settings of Truely](Project-Settings-Of-Truely)
- [Scene Transitions](Scene-Transitions)

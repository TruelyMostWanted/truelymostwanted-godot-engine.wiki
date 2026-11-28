# TransitionScreen

**Inherits:** [CanvasLayer](https://docs.godotengine.org/en/stable/classes/class_canvaslayer.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Root of a scene that covers the screen while the next scene loads, then changes to it.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [finished()](#finished)<br>
&emsp;4.2\. [load_failed(error: `Error`)](#load_failederror-error)<br>
&emsp;4.3\. [loaded()](#loaded)<br>
&emsp;4.4\. [progress_changed(progress: `float`)](#progress_changedprogress-float)<br>
&emsp;4.5\. [skipped()](#skipped)<br>
&emsp;4.6\. [started()](#started)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum State](#enum-state)<br>
&emsp;5.2\. [enum Template](#enum-template)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [animation_player](#animation_player)<br>
&emsp;6.2\. [auto_finish](#auto_finish)<br>
&emsp;6.3\. [fade_in_duration](#fade_in_duration)<br>
&emsp;6.4\. [fade_out_duration](#fade_out_duration)<br>
&emsp;6.5\. [free_current_scene_before_loading](#free_current_scene_before_loading)<br>
&emsp;6.6\. [intro_animation](#intro_animation)<br>
&emsp;6.7\. [layer](#layer)<br>
&emsp;6.8\. [min_duration](#min_duration)<br>
&emsp;6.9\. [next_scene](#next_scene)<br>
&emsp;6.10\. [outro_animation](#outro_animation)<br>
&emsp;6.11\. [preload_assets](#preload_assets)<br>
&emsp;6.12\. [process_mode](#process_mode)<br>
&emsp;6.13\. [skippable](#skippable)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_update_fade](#_update_fade)<br>
&emsp;7.2\. [create_template](#create_template)<br>
&emsp;7.3\. [finish](#finish)<br>
&emsp;7.4\. [get_fade](#get_fade)<br>
&emsp;7.5\. [get_load_error](#get_load_error)<br>
&emsp;7.6\. [get_load_progress](#get_load_progress)<br>
&emsp;7.7\. [get_progress](#get_progress)<br>
&emsp;7.8\. [get_state](#get_state)
<!-- /toc -->

## Description

A transition screen is the root node of a scene you design like any other (a [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html) background, a logo, a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html)). Added to the [SceneTree](Class-SceneTree), it runs one transition and frees itself:

1. On its first frame it emits `started` and starts loading `next_scene` in the background with [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request) (and `preload_assets` with [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from)).

2. It fades in over the current scene for `fade_in_duration` seconds.

3. While fully visible it emits `progress_changed` and, when everything is loaded, `loaded` (or `load_failed`, then it fades out without changing the scene). It waits at least `min_duration` seconds (or until `finish()` is called, or a key, mouse button, touch or joypad button is pressed if `skippable` is `true`).

4. It changes the scene with [`SceneTree.change_scene_to_packed()`](Class-SceneTree#change_scene_to_packed) while it is fully visible, so the old scene is never seen again.

5. It fades out over the new scene for `fade_out_duration` seconds, emits `finished` and frees itself.

The easiest way to start a transition is [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition). A transition screen can also be the current scene (opened with [`SceneTree.change_scene_to_file()`](Class-SceneTree#change_scene_to_file), or the boot splash): it detaches itself from [`SceneTree.current_scene`](Class-SceneTree#current_scene) before the change and stays for the fade-out. A screen added inside the current scene moves itself to the tree root before it starts, so it is not removed with the old scene. With an empty `next_scene` it only fades in, waits and fades out, as an overlay.

Only one transition runs at a time: [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition) returns `ERR_BUSY` while one runs, and a second screen added to the tree prints an error and frees itself without doing anything. From the start of the fade-in until the scene has changed, the screen marks every input event as handled in [`Node._input()`](Class-Node#_input), so the covered scene (and the screen's own [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s) receive no input; skip inputs still work.

The fade modulates the whole layer (all children together, their own `CanvasItem.modulate` stays untouched). Override `_update_fade()` for code-driven animations, or set `animation_player`, `intro_animation` and `outro_animation` to play an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) animation instead of the fade (each of the two phases separately; the built-in fade stays the default). In the editor the screen is shown fully visible and does nothing. It runs while the tree is paused ([`Node.process_mode`](Class-Node#process_mode) is `Node.PROCESS_MODE_ALWAYS`). Durations are in scaled time: with an [`Engine.time_scale`](Class-Engine#time_scale) of `0.0` the transition does not advance.

See [LoadingScreen](Class-LoadingScreen) for a progress bar and tips, and [SplashScreen](Class-SplashScreen) for the boot splash.

**Note:** Without threads (the default Web export) [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request) loads on the main thread. The screen therefore starts loading only on the frame after it became fully visible, and the whole load is one blocking step: the game shows the screen's last frame (animations, tips and the progress bar stop) until the scene is loaded, and `get_progress()` jumps from `0.0` to `1.0`. For a boot splash this means the splash is drawn first, then the main scene loads, then `min_duration` runs.

**Note:** A [CanvasModulate](https://docs.godotengine.org/en/stable/classes/class_canvasmodulate.html) inside the screen replaces the fade, as both set the modulate of the layer's canvas.

## Properties

| Type | Name | Default |
|---|---|---|
| `NodePath` | [animation_player](#animation_player) | `NodePath("")` |
| `bool` | [auto_finish](#auto_finish) | `true` |
| `float` | [fade_in_duration](#fade_in_duration) | `0.3` |
| `float` | [fade_out_duration](#fade_out_duration) | `0.3` |
| `bool` | [free_current_scene_before_loading](#free_current_scene_before_loading) | `false` |
| `StringName` | [intro_animation](#intro_animation) | `&""` |
| `int` | [layer](#layer) | `100` |
| `float` | [min_duration](#min_duration) | `0.0` |
| `String` | [next_scene](#next_scene) | `""` |
| `StringName` | [outro_animation](#outro_animation) | `&""` |
| `Preloads` | [preload_assets](#preload_assets) |  |
| `Node.ProcessMode` | [process_mode](#process_mode) | `3` |
| `bool` | [skippable](#skippable) | `false` |

## Methods

| Return | Signature |
|---|---|
| `void` | [_update_fade](#_update_fade)(fade: `float`) virtual |
| `PackedScene` | [create_template](#create_template)(template: `Template`) static |
| `void` | [finish](#finish)() |
| `float` | [get_fade](#get_fade)() const |
| `Error` | [get_load_error](#get_load_error)() const |
| `LoadRequest` | [get_load_progress](#get_load_progress)() const |
| `float` | [get_progress](#get_progress)() const |
| `State` | [get_state](#get_state)() const |

## Signals

### finished()

Emitted when the screen has faded out (over the new scene, or over the unchanged scene after `load_failed`), right before it frees itself.

### load_failed(error: `Error`)

Emitted instead of `loaded` when `next_scene` cannot be loaded, or after `loaded` when the loaded scene cannot be instantiated. The scene does not change and the screen fades out over the current scene. With `free_current_scene_before_loading` the old scene is already freed, so no scene is left: connect to this signal to change to a fallback scene. See `get_load_error()`.

### loaded()

Emitted once when `next_scene` and `preload_assets` are loaded. Not emitted when loading fails (see `load_failed`).

### progress_changed(progress: `float`)

Emitted when the load progress changes, with a value from `0.0` to `1.0`. See `get_progress()`.

### skipped()

Emitted when a skip input was pressed while `skippable` is `true`.

### started()

Emitted on the first frame of the screen in the tree, when loading starts and the fade-in begins.

## Enumerations

### enum State

| Constant | Value | Description |
|---|---|---|
| `STATE_IDLE` | 0 | Not started yet (or in the editor). |
| `STATE_FADING_IN` | 1 | Fading in over the current scene. |
| `STATE_LOADING` | 2 | Fully visible, loading. |
| `STATE_LOADED` | 3 | Fully visible, everything loaded; waiting for `min_duration` or `finish()`. |
| `STATE_FADING_OUT` | 4 | The scene has changed (or loading failed); fading out. |
| `STATE_COMPLETED` | 5 | Done; the screen is freed at the end of the frame. |

### enum Template

| Constant | Value | Description |
|---|---|---|
| `TEMPLATE_SPLASH` | 0 | A splash screen: [SplashScreen](Class-SplashScreen) root with the project logo. |
| `TEMPLATE_LOADING` | 1 | A loading screen: [LoadingScreen](Class-LoadingScreen) root with the logo, tips, a progress bar and a count label. |
| `TEMPLATE_MAX` | 2 | Represents the size of the `Template` enum. |

## Property Descriptions

### animation_player
`NodePath` **animation_player** = `NodePath("")`
- `void set_animation_player(value: NodePath)`
- `NodePath get_animation_player()`

Path to the [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) that plays `intro_animation` and `outro_animation`, relative to the screen (usually a child of it). An animation that cannot report its end runs as the built-in fade instead (a warning is printed): an animation without length, a looping one, a player with speed `0`, a player that does not process (paused or disabled) or one in manual callback mode. A phase ends when the player emits `AnimationMixer.animation_finished`; if that never comes, it ends one second after the animation length.

### auto_finish
`bool` **auto_finish** = `true`
- `void set_auto_finish(value: bool)`
- `bool is_auto_finish()`

If `true`, the scene changes as soon as everything is loaded and `min_duration` has passed. If `false`, the screen waits for `finish()` (or a skip input if `skippable` is `true`).

### fade_in_duration
`float` **fade_in_duration** = `0.3`
- `void set_fade_in_duration(value: float)`
- `float get_fade_in_duration()`

Seconds the screen takes to fade in over the current scene. `0.0` shows it at once.

### fade_out_duration
`float` **fade_out_duration** = `0.3`
- `void set_fade_out_duration(value: float)`
- `float get_fade_out_duration()`

Seconds the screen takes to fade out over the new scene. `0.0` hides it at once.

### free_current_scene_before_loading
`bool` **free_current_scene_before_loading** = `false`
- `void set_free_current_scene_before_loading(value: bool)`
- `bool is_free_current_scene_before_loading()`

If `true`, the current scene is freed as soon as the screen is fully visible, and `next_scene` starts loading on the next frame. The old and the new scene are never in memory together, which helps on mobile and Web; loading starts a little later. If loading then fails, no scene is left in the tree.

### intro_animation
`StringName` **intro_animation** = `&""`
- `void set_intro_animation(value: StringName)`
- `StringName get_intro_animation()`

Name of the animation of `animation_player` that replaces the built-in fade-in. The fade-in is over when the animation has played (`fade_in_duration` is ignored; the length is divided by the player's `AnimationPlayer.speed_scale`). The animation must cover the screen, because the covered scene changes right after it. While it plays the layer is opaque and `_update_fade()` is not called; `get_fade()` runs from `0.0` to `1.0` with the animation. If empty, or the animation or the player is not found (a warning is printed), the built-in fade runs.

### layer
`int` **layer** = `100`
- `void set_layer(value: int)`
- `int get_layer()`

### min_duration
`float` **min_duration** = `0.0`
- `void set_min_duration(value: float)`
- `float get_min_duration()`

Minimum seconds the screen stays fully visible before the scene changes, even if loading is done earlier.

### next_scene
`String` **next_scene** = `""`
- `void set_next_scene(value: String)`
- `String get_next_scene()`

Path or UID of the scene (`.tscn`, `.scn` or `.res`) to change to. If empty, no scene change happens: the screen fades in, waits `min_duration` and fades out. [SplashScreen](Class-SplashScreen) uses `ProjectSettings.application/run/main_scene` instead. A screen never loads its own scene file.

### outro_animation
`StringName` **outro_animation** = `&""`
- `void set_outro_animation(value: StringName)`
- `StringName get_outro_animation()`

Name of the animation of `animation_player` that replaces the built-in fade-out, played after the scene has changed. It must uncover the new scene (slide away, dissolve). The screen is freed when the animation has played (`fade_out_duration` is ignored); `get_fade()` runs from `1.0` to `0.0` with it. If empty, or not found, the built-in fade runs (starting opaque, also after an animated intro).

### preload_assets
`Preloads` **preload_assets**
- `void set_preload_assets(value: Preloads)`
- `Preloads get_preload_assets()`

Optional assets that are loaded into the [ResourceDatabase](Class-ResourceDatabase) with [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from) while the screen loads `next_scene`. The scene changes only after [`ResourceDatabase.preload_finished`](Class-ResourceDatabase#preload_finished) for these [Preloads](Class-Preloads). Their files count into `get_progress()` with the same weight as the scene. Without thread support the files load one per frame while the screen is drawn.

### process_mode
`Node.ProcessMode` **process_mode** = `3`
- `void set_process_mode(value: Node.ProcessMode)`
- `Node.ProcessMode get_process_mode()`

### skippable
`bool` **skippable** = `false`
- `void set_skippable(value: bool)`
- `bool is_skippable()`

If `true`, a pressed key, mouse button (not the wheel), touch or joypad button emits `skipped` and calls `finish()`. The scene still changes only when everything is loaded.

## Method Descriptions

### _update_fade
`void` **_update_fade**(fade: `float`) virtual

Called every frame while the screen fades in (`fade` rises from `0.0` to `1.0` over `fade_in_duration`) and fades out (back to `0.0` over `fade_out_duration`). Override it to animate the screen yourself (slide in, shader dissolve); the default fade of the layer is not applied then.

**GDScript**
```gdscript
func _update_fade(fade):
    $Curtain.position.y = lerpf(-get_viewport().get_visible_rect().size.y, 0.0, fade)
```

**C#**
```csharp
public override void _UpdateFade(float fade)
{
    var curtain = GetNode<Control>("Curtain");
    curtain.Position = new Vector2(curtain.Position.X, Mathf.Lerp(-GetViewport().GetVisibleRect().Size.Y, 0.0f, fade));
}
```

### create_template
`PackedScene` **create_template**(template: `Template`) static

Returns a ready-made screen scene to start from, or `null` if it cannot be built. All nodes are owned by the root, so it saves as a normal scene. It reads the project settings `application/boot_splash/bg_color`, `application/boot_splash/image`, `application/config/icon` and `application/config/name`; the text color follows the brightness of the background. The scene has a [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html) `Background` in the color of `application/boot_splash/bg_color`, the project logo (`application/boot_splash/image`, else `application/config/icon`, else the project name as a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html)), and an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) with the animations `intro` and `outro` set as `intro_animation` and `outro_animation` (the background and the content fade).

`TEMPLATE_SPLASH` has a [SplashScreen](Class-SplashScreen) root. `TEMPLATE_LOADING` has a [LoadingScreen](Class-LoadingScreen) root with a tip label, a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) and a count label, all set up.

In the editor, **Project > Tools > Create Splash Screen Scene...** and **Create Loading Screen Scene...** save these scenes to a file you choose and open them; a splash scene can be set as `ProjectSettings.application/boot_splash/scene` right away.

**GDScript**
```gdscript
var scene = TransitionScreen.create_template(TransitionScreen.TEMPLATE_LOADING)
ResourceSaver.save(scene, "res://loading_screen.tscn")
```

**C#**
```csharp
var scene = TransitionScreen.CreateTemplate(TransitionScreen.Template.Loading);
ResourceSaver.Save(scene, "res://loading_screen.tscn");
```

### finish
`void` **finish**()

Changes the scene as soon as everything is loaded, without waiting for the rest of `min_duration`. Needed when `auto_finish` is `false`, for example for a "Press any key" prompt after `loaded`.

### get_fade
`float` **get_fade**() const

Returns the current visibility of the screen, from `0.0` (transparent) to `1.0` (fully visible).

### get_load_error
`Error` **get_load_error**() const

Returns `OK`, or the error of the last failed load or scene change (see `load_failed`).

### get_load_progress
`LoadRequest` **get_load_progress**() const

Returns the files loaded and the total as a [LoadRequest](Class-LoadRequest) with these counts ([`LoadRequest.get_completed_count()`](Class-LoadRequest#get_completed_count) and [`LoadRequest.get_total_count()`](Class-LoadRequest#get_total_count)): `next_scene` counts as one file next to the files of `preload_assets` (its [`Preloads.paths`](Class-Preloads#paths) and the files of its [`Preloads.manifests`](Class-Preloads#manifests)). A new snapshot on every call; the bar of the screen follows `get_progress()`.

### get_progress
`float` **get_progress**() const

Returns the load progress from `0.0` to `1.0`: the progress of all files together, each file weighing the same (`next_scene` is one file next to the files of `preload_assets`), so it agrees with the counts of `get_load_progress()`. It is `1.0` only when everything is loaded.

### get_state
`State` **get_state**() const

Returns the current step of the transition.

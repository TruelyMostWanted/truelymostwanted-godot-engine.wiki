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
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [auto_finish](#auto_finish)<br>
&emsp;6.2\. [fade_in_duration](#fade_in_duration)<br>
&emsp;6.3\. [fade_out_duration](#fade_out_duration)<br>
&emsp;6.4\. [free_current_scene_before_loading](#free_current_scene_before_loading)<br>
&emsp;6.5\. [layer](#layer)<br>
&emsp;6.6\. [min_duration](#min_duration)<br>
&emsp;6.7\. [next_scene](#next_scene)<br>
&emsp;6.8\. [preload_assets](#preload_assets)<br>
&emsp;6.9\. [process_mode](#process_mode)<br>
&emsp;6.10\. [skippable](#skippable)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_update_fade](#_update_fade)<br>
&emsp;7.2\. [finish](#finish)<br>
&emsp;7.3\. [get_fade](#get_fade)<br>
&emsp;7.4\. [get_load_error](#get_load_error)<br>
&emsp;7.5\. [get_progress](#get_progress)<br>
&emsp;7.6\. [get_state](#get_state)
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

The fade modulates the whole layer (all children together, their own `CanvasItem.modulate` stays untouched). Override `_update_fade()` for custom intro and outro animations. In the editor the screen is shown fully visible and does nothing. It runs while the tree is paused ([`Node.process_mode`](Class-Node#process_mode) is `Node.PROCESS_MODE_ALWAYS`). Durations are in scaled time: with an [`Engine.time_scale`](Class-Engine#time_scale) of `0.0` the transition does not advance.

See [LoadingScreen](Class-LoadingScreen) for a progress bar and tips, and [SplashScreen](Class-SplashScreen) for the boot splash.

**Note:** Without threads (the default Web export) [`ResourceLoader.load_threaded_request()`](Class-ResourceLoader#load_threaded_request) loads on the main thread. The screen therefore starts loading only on the frame after it became fully visible, and the whole load is one blocking step: the game shows the screen's last frame (animations, tips and the progress bar stop) until the scene is loaded, and `get_progress()` jumps from `0.0` to `1.0`. For a boot splash this means the splash is drawn first, then the main scene loads, then `min_duration` runs.

**Note:** A [CanvasModulate](https://docs.godotengine.org/en/stable/classes/class_canvasmodulate.html) inside the screen replaces the fade, as both set the modulate of the layer's canvas.

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [auto_finish](#auto_finish) | `true` |
| `float` | [fade_in_duration](#fade_in_duration) | `0.3` |
| `float` | [fade_out_duration](#fade_out_duration) | `0.3` |
| `bool` | [free_current_scene_before_loading](#free_current_scene_before_loading) | `false` |
| `int` | [layer](#layer) | `100` |
| `float` | [min_duration](#min_duration) | `0.0` |
| `String` | [next_scene](#next_scene) | `""` |
| `Preloads` | [preload_assets](#preload_assets) |  |
| `Node.ProcessMode` | [process_mode](#process_mode) | `3` |
| `bool` | [skippable](#skippable) | `false` |

## Methods

| Return | Signature |
|---|---|
| `void` | [_update_fade](#_update_fade)(fade: `float`) virtual |
| `void` | [finish](#finish)() |
| `float` | [get_fade](#get_fade)() const |
| `Error` | [get_load_error](#get_load_error)() const |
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

## Property Descriptions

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

### preload_assets
`Preloads` **preload_assets**
- `void set_preload_assets(value: Preloads)`
- `Preloads get_preload_assets()`

Optional assets that are loaded into the [ResourceDatabase](Class-ResourceDatabase) with [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from) while the screen loads `next_scene`. The scene changes only after [`ResourceDatabase.preload_finished`](Class-ResourceDatabase#preload_finished) for these [Preloads](https://docs.godotengine.org/en/stable/classes/class_preloads.html).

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

### finish
`void` **finish**()

Changes the scene as soon as everything is loaded, without waiting for the rest of `min_duration`. Needed when `auto_finish` is `false`, for example for a "Press any key" prompt after `loaded`.

### get_fade
`float` **get_fade**() const

Returns the current visibility of the screen, from `0.0` (transparent) to `1.0` (fully visible).

### get_load_error
`Error` **get_load_error**() const

Returns `OK`, or the error of the last failed load or scene change (see `load_failed`).

### get_progress
`float` **get_progress**() const

Returns the load progress of `next_scene` from `0.0` to `1.0`. It is `1.0` only when the scene and `preload_assets` are loaded.

### get_state
`State` **get_state**() const

Returns the current step of the transition.

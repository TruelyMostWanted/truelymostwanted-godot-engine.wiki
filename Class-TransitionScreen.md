# TransitionScreen

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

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
&emsp;4.4\. [skipped()](#skipped)<br>
&emsp;4.5\. [started()](#started)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum State](#enum-state)<br>
&emsp;5.2\. [enum Template](#enum-template)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [animation_player](#animation_player)<br>
&emsp;7.2\. [auto_finish](#auto_finish)<br>
&emsp;7.3\. [fade_in_duration](#fade_in_duration)<br>
&emsp;7.4\. [fade_out_duration](#fade_out_duration)<br>
&emsp;7.5\. [free_current_scene_before_loading](#free_current_scene_before_loading)<br>
&emsp;7.6\. [intro_animation](#intro_animation)<br>
&emsp;7.7\. [layer](#layer)<br>
&emsp;7.8\. [min_duration](#min_duration)<br>
&emsp;7.9\. [next_scene](#next_scene)<br>
&emsp;7.10\. [outro_animation](#outro_animation)<br>
&emsp;7.11\. [preload_assets](#preload_assets)<br>
&emsp;7.12\. [process_mode](#process_mode)<br>
&emsp;7.13\. [skippable](#skippable)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [_update_fade](#_update_fade)<br>
&emsp;8.2\. [create_template](#create_template)<br>
&emsp;8.3\. [finish](#finish)<br>
&emsp;8.4\. [get_fade](#get_fade)<br>
&emsp;8.5\. [get_load_error](#get_load_error)<br>
&emsp;8.6\. [get_load_progress](#get_load_progress)<br>
&emsp;8.7\. [get_state](#get_state)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

A transition screen is the root node of a scene you design like any other (a [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html) background, a logo, a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html)). Added to the [SceneTree](Class-SceneTree), it runs one transition and frees itself.

- **Steps:** it fades in over the current scene, loads, changes the scene and fades out, see [What Applies When](#what-applies-when).
- **Start:** the easiest way is [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition). Only one transition runs at a time.
- **Fade:** override `_update_fade()` for code-driven animations, or set `animation_player`, `intro_animation` and `outro_animation` to play an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) animation instead of the fade.
- **Progress:** add a [LoadRequestObserver](Class-LoadRequestObserver), see `get_load_progress()`.
- **See also:** [LoadingScreen](Class-LoadingScreen) for tips, and [SplashScreen](Class-SplashScreen) for the boot splash.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `NodePath` | [animation_player](#animation_player) | `NodePath("")` |
| 0.2.2 | `bool` | [auto_finish](#auto_finish) | `true` |
| 0.2.2 | `float` | [fade_in_duration](#fade_in_duration) | `0.3` |
| 0.2.2 | `float` | [fade_out_duration](#fade_out_duration) | `0.3` |
| 0.2.2 | `bool` | [free_current_scene_before_loading](#free_current_scene_before_loading) | `false` |
| 0.3.0 | `StringName` | [intro_animation](#intro_animation) | `&""` |
| 0.2.2 | `int` | [layer](#layer) | `100` |
| 0.2.2 | `float` | [min_duration](#min_duration) | `0.0` |
| 0.2.2 | `String` | [next_scene](#next_scene) | `""` |
| 0.3.0 | `StringName` | [outro_animation](#outro_animation) | `&""` |
| 0.2.2 | `Preloads` | [preload_assets](#preload_assets) |  |
| 0.2.2 | `Node.ProcessMode` | [process_mode](#process_mode) | `3` |
| 0.2.2 | `bool` | [skippable](#skippable) | `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `void` | [_update_fade](#_update_fade)(fade: `float`) virtual |
| 0.3.0 | `PackedScene` | [create_template](#create_template)(template: `Template`) static |
| 0.2.2 | `void` | [finish](#finish)() |
| 0.2.2 | `float` | [get_fade](#get_fade)() const |
| 0.2.2 | `Error` | [get_load_error](#get_load_error)() const |
| 0.3.0 | `LoadRequest` | [get_load_progress](#get_load_progress)() const |
| 0.2.2 | `State` | [get_state](#get_state)() const |

## Signals

### finished()

Emitted when the screen has faded out (over the new scene, or over the unchanged scene after `load_failed`), right before it frees itself.

### load_failed(error: `Error`)

Emitted instead of `loaded` when `next_scene` cannot be loaded or built (the step `scene` of `get_load_progress()` failed or was canceled), or after `loaded` when the scene cannot be changed. The scene does not change and the screen fades out over the current scene. If the scene was canceled or its loading never started, `error` is `ERR_SKIP`; with `application/run/specific_errors` on it is `ERR_CANCELED` or `ERR_NOT_STARTED`. With `free_current_scene_before_loading` the old scene is already freed, so no scene is left: connect to this signal to change to a fallback scene. See `get_load_error()`.

### loaded()

Emitted once when every step of `get_load_progress()` is done: `next_scene` is built, `preload_assets` are loaded and the custom steps are complete. Not emitted when loading fails (see `load_failed`).

### skipped()

Emitted when a skip input was pressed while `skippable` is `true`.

### started()

Emitted on the first frame of the screen in the tree, when loading starts and the fade-in begins.

## Enumerations

### enum State

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.2.2 | `STATE_IDLE` | 0 | Not started yet (or in the editor). |
| 0.2.2 | `STATE_FADING_IN` | 1 | Fading in over the current scene. |
| 0.2.2 | `STATE_LOADING` | 2 | Fully visible, loading. |
| 0.2.2 | `STATE_LOADED` | 3 | Fully visible, everything loaded; waiting for `min_duration` or `finish()`. |
| 0.2.2 | `STATE_FADING_OUT` | 4 | The scene has changed (or loading failed); fading out. |
| 0.2.2 | `STATE_COMPLETED` | 5 | Done; the screen is freed at the end of the frame. |

### enum Template

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `TEMPLATE_SPLASH` | 0 | A splash screen: [SplashScreen](Class-SplashScreen) root that looks like Godot's boot splash (boot image or Godot logo, background color, stretch mode, filter). |
| 0.3.0 | `TEMPLATE_LOADING` | 1 | A loading screen: [LoadingScreen](Class-LoadingScreen) root with the logo, tips, a progress bar and a count label, each with a [LoadRequestObserver](Class-LoadRequestObserver). |
| 0.3.0 | `TEMPLATE_MAX` | 2 | Represents the size of the `Template` enum. |

## What Applies When

| When | What applies or shows |
|---|---|
| Step 1: the first frame of the screen | It emits `started` and starts its [LoadRequest](Class-LoadRequest) (see `get_load_progress()`): the step `scene` loads `next_scene` in the background and builds it in slices, the step `assets` loads `preload_assets` into the [ResourceDatabase](Class-ResourceDatabase). |
| Step 2: the fade-in | It fades in over the current scene for `fade_in_duration` seconds. |
| Step 3: fully visible | It waits until every step of the request is done, then emits `loaded` (or `load_failed`, then it fades out without changing the scene). It waits at least `min_duration` seconds (or until `finish()` is called, or a key, mouse button, touch or joypad button is pressed if `skippable` is `true`). |
| Step 4: the scene change | It changes the scene to the built scene with [`SceneTree.change_scene_to_node()`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-method-change-scene-to-node) while it is fully visible, so the old scene is never seen again. |
| Step 5: the fade-out | It fades out over the new scene for `fade_out_duration` seconds, emits `finished` and frees itself. |
| The screen is the current scene (opened with [`SceneTree.change_scene_to_file()`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-method-change-scene-to-file), or the boot splash) | It detaches itself from [`SceneTree.current_scene`](https://docs.godotengine.org/en/latest/classes/class_scenetree.html#class-scenetree-property-current-scene) before the change and stays for the fade-out. |
| The screen is added inside the current scene | It moves itself to the tree root before it starts, so it is not removed with the old scene. |
| `next_scene` is empty | It only fades in, waits and fades out, as an overlay. |
| A transition already runs | [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition) returns `ERR_BUSY`, and a second screen added to the tree prints an error and frees itself without doing anything. |
| From the start of the fade-in until the scene has changed | The screen marks every input event as handled in [`Node._input()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-input), so the covered scene (and the screen's own [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)s) receive no input; skip inputs still work. |
| In the editor | The screen is shown fully visible and does nothing. |
| The tree is paused | The screen runs ([`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode) is `Node.PROCESS_MODE_ALWAYS`). |
| [`Engine.time_scale`](https://docs.godotengine.org/en/latest/classes/class_engine.html#class-engine-property-time-scale) is `0.0` | The transition does not advance: durations are in scaled time. |
| Without threads (the default Web export) | The files load on the main thread, one per frame. The screen therefore starts loading only on the frame after it became fully visible; the bar then moves per file, and a single big file is one frame in which the screen does not move. For a boot splash this means the splash is drawn first, then the main scene loads, then `min_duration` runs. |
| A [CanvasModulate](https://docs.godotengine.org/en/stable/classes/class_canvasmodulate.html) is inside the screen | It replaces the fade, as both set the modulate of the layer's canvas. |

## Property Descriptions

### animation_player
`NodePath` **animation_player** = `NodePath("")`
- `void set_animation_player(value: NodePath)`
- `NodePath get_animation_player()`

Path to the [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) that plays `intro_animation` and `outro_animation`, relative to the screen (usually a child of it). The animation replaces the fade for each of the two phases separately; the built-in fade stays the default. An animation that cannot report its end runs as the built-in fade instead (a warning is printed): an animation without length, a looping one, a player with speed `0`, a player that does not process (paused or disabled) or one in manual callback mode. A phase ends when the player emits `AnimationMixer.animation_finished`; if that never comes, it ends one second after the animation length.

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

The draw order of the screen, see [`CanvasLayer.layer`](https://docs.godotengine.org/en/latest/classes/class_canvaslayer.html#class-canvaslayer-property-layer). The default `100` puts it above the HUD layers of the scenes it covers.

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

Optional assets that are loaded into the [ResourceDatabase](Class-ResourceDatabase) with [`ResourceDatabase.preload_from()`](Class-ResourceDatabase#preload_from) while the screen loads `next_scene`. The scene changes only after [`ResourceDatabase.preload_finished`](Class-ResourceDatabase#preload_finishedpreloads-preloads-error-error) for these [Preloads](Class-Preloads). They are the step `assets` of `get_load_progress()`. Without thread support the files load one per frame while the screen is drawn.

### process_mode
`Node.ProcessMode` **process_mode** = `3`
- `void set_process_mode(value: Node.ProcessMode)`
- `Node.ProcessMode get_process_mode()`

When the screen runs, see [`Node.process_mode`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-property-process-mode). The default `Node.PROCESS_MODE_ALWAYS` (`3`) keeps the screen running while the tree is paused.

### skippable
`bool` **skippable** = `false`
- `void set_skippable(value: bool)`
- `bool is_skippable()`

If `true`, a pressed key, mouse button (not the wheel), touch or joypad button emits `skipped` and calls `finish()`. The scene still changes only when everything is loaded.

## Method Descriptions

### _update_fade
`void` **_update_fade**(fade: `float`) virtual

Called every frame while the screen fades in (`fade` rises from `0.0` to `1.0` over `fade_in_duration`) and fades out (back to `0.0` over `fade_out_duration`). Override it to animate the screen yourself (slide in, shader dissolve); the default fade of the layer is not applied then. That fade modulates the whole layer (all children together, their own `CanvasItem.modulate` stays untouched).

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

Returns a ready-made screen scene to start from, or `null` if it cannot be built. All nodes are owned by the root, so it saves as a normal scene. Both scenes have a [ColorRect](https://docs.godotengine.org/en/stable/classes/class_colorrect.html) `Background` in the color of `application/boot_splash/bg_color` and an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) with the animations `intro` and `outro` set as `intro_animation` and `outro_animation` (the background and the content fade).

`TEMPLATE_SPLASH` has a [SplashScreen](Class-SplashScreen) root and looks like Godot's own boot splash. It reads `application/boot_splash/bg_color`, `show_image`, `image`, `stretch_mode` and `use_filter`: `show_image` decides whether the [TextureRect](https://docs.godotengine.org/en/stable/classes/class_texturerect.html) `Content/Logo` exists; its image is `application/boot_splash/image`, else Godot's boot logo (the editor saves it once as `splash_logo.png` next to the scene and reuses an existing file of that name); `stretch_mode` sets the stretch and expand mode of the logo (Disabled: keep centered; Keep: keep aspect centered; Keep Width and Keep Height: the same with the expand mode fit width or height; Cover: keep aspect covered; Ignore: scale); `use_filter` sets the texture filter. The hold time is the `min_duration` of the scene. The project icon is not used.

`TEMPLATE_LOADING` has a [LoadingScreen](Class-LoadingScreen) root with the project logo (`application/boot_splash/image`, else `application/config/icon`), the project name (`application/config/name`), a tip label, a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) and a count label, all set up; the text color follows the brightness of the background. The bar (`Content/Column/ProgressBar`) and the label (`Content/Column/Count`) each have a [LoadRequestObserver](Class-LoadRequestObserver) child with `source` set to `SOURCE_RUNNING_TRANSITION`.

In the editor, **Project > Tools > Create Splash Screen Scene...** and **Create Loading Screen Scene...** save these scenes to a file you choose and open them; a splash scene can be set as `ProjectSettings.application/boot_splash/scene` right away. The Boot Splash page of the Project Settings has two headers (boot image, splash scene) and a **Create from Default...** button under `scene` that saves the splash scene, sets the setting and opens it.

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

Returns the live [LoadRequest](Class-LoadRequest) of the screen: the same object on every call, from construction until the screen is freed. When loading starts, the screen adds the step `scene` (`next_scene`, loaded and built in slices without a parent) and the step `assets` (`preload_assets`), each only if set, and starts the request. Without any step the request stays `LoadRequest.STATE_IDLE` and the screen is done at once. Counts: the step `scene` counts the files and the nodes of the scene, `assets` the files of [`Preloads.paths`](Class-Preloads#paths) and [`Preloads.manifests`](Class-Preloads#manifests); do not hard-code totals, compare `get_completed_count()` with `get_total_count()` or use `get_ratio()` (`1.0` only when finished).

A script on the screen can add its own steps before the transition starts, for example in `_ready()` (see [Custom loading steps](Scene-Transitions#custom-loading-steps)). The scene changes, and `loaded` is emitted, only when they are done too.

Failure rule: only a failed or canceled step `scene` fails the transition (`load_failed`, the scene stays, the request is `LoadRequest.STATE_FAILED`). A failed asset file or custom step does not; the screen waits until no step runs any more (each one finished or failed), then the scene changes. The screen reacts to `LoadRequest.changed` of the request and does not poll it. A request that a script canceled is not started again; without a built scene the transition then fails. If the screen is freed early, it cancels the request (`LoadRequest.STATE_CANCELED`) and frees a built scene it never showed.

To show the progress, add a [LoadRequestObserver](Class-LoadRequestObserver) with `source` set to `SOURCE_RUNNING_TRANSITION` under a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) or [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) of the screen (it needs no code), or connect to `LoadRequest.changed`.

**GDScript**
```gdscript
extends LoadingScreen

func _ready():
    var server = get_load_progress().add_custom(&"server")
    server.status_text = "Connecting"
    Network.connected.connect(server.complete_unit.bind(1))
```

**C#**
```csharp
public override void _Ready()
{
    var server = GetLoadProgress().AddCustom("server");
    server.StatusText = "Connecting";
    Network.Connected += () => server.CompleteUnit(1);
}
```

### get_state
`State` **get_state**() const

Returns the current step of the transition.

## Guides
- [Load Requests](Load-Requests)
- [Scene Transitions](Scene-Transitions)
- [Startup preloads](Startup-Preloads)

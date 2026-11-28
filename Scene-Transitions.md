# Scene Transitions

Change scenes behind a screen that fades in, loads the next scene in the background, shows progress and tips, and fades out over the new scene. Design the screen like any scene (background, logo, progress bar), then call `SceneTree.change_scene_with_transition()`. The same screens work as a boot splash after the engine image.

To follow along, open the folder `scene-transitions/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/scene-transitions): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order: `resources/loading_screen.tscn` is the loading screen of this page.

Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Flow and states](#flow-and-states)<br>
3\. [Designing a loading screen](#designing-a-loading-screen)<br>
4\. [Press any key](#press-any-key)<br>
5\. [Boot splash](#boot-splash)<br>
6\. [Custom fades](#custom-fades)<br>
7\. [Memory option](#memory-option)<br>
8\. [Preloading assets](#preloading-assets)<br>
9\. [Overlay without a scene change](#overlay-without-a-scene-change)<br>
10\. [Platforms](#platforms)<br>
11\. [Limitations and follow-ups](#limitations-and-follow-ups)<br>
12\. [Further](#further)<br>
13\. [Measurements](#measurements)
<!-- /toc -->

## Quick start

Without a screen scene a black fade is used:

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/level_2.tscn")
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn");
```

**C++ (GDExtension)**
```cpp
get_tree()->change_scene_with_transition("res://levels/level_2.tscn");
```

With your own screen scene (its root is a `TransitionScreen`, `LoadingScreen` or `SplashScreen`):

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/level_2.tscn", preload("res://ui/loading_screen.tscn"))
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn", GD.Load<PackedScene>("res://ui/loading_screen.tscn"));
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> screen = ResourceLoader::get_singleton()->load("res://ui/loading_screen.tscn");
get_tree()->change_scene_with_transition("res://levels/level_2.tscn", screen);
```

The method returns `OK`, `ERR_CANT_OPEN` (nothing exists at the path, like `change_scene_to_file()`), `ERR_BUSY` (a transition, also the boot splash, is already running), `ERR_CANT_CREATE` (the screen scene cannot be instantiated) or `ERR_INVALID_PARAMETER` (empty path, or the root is not a `TransitionScreen`). The screen is added on the next frame and frees itself when it is done.

Only one transition runs at a time: a second call returns `ERR_BUSY`, and a second screen added by hand prints an error and frees itself. While the screen covers the old scene (fade-in until the scene change), it marks every input event as handled in `_input()`, so the covered scene (and the screen's own controls) get no input; skip inputs still work. A screen added inside the current scene (for example instanced in a level) moves itself to the tree root first, so it is not removed with the old scene.

![A LoadingScreen in the Inspector: the Loading group (next scene, bar, tips) and the Transition group of its TransitionScreen base](images/Scene-Transitions/loading-screen-inspector.png)

## Flow and states

| State | Meaning |
|---|---|
| `STATE_IDLE` | Not started yet (or in the editor). |
| `STATE_FADING_IN` | Fading in over the current scene; loading has started. |
| `STATE_LOADING` | Fully visible, loading. |
| `STATE_LOADED` | Fully visible, everything loaded; waiting for `min_duration` or `finish()`. |
| `STATE_FADING_OUT` | The scene has changed (or loading failed); fading out. |
| `STATE_COMPLETED` | Done; the screen is freed at the end of the frame. |

Signals in order: `started`, `progress_changed(progress)` (repeatedly), `loaded`, `finished`; `skipped` when a skip input was pressed. If loading fails, the screen emits `load_failed(error)` instead of `loaded` (`get_load_error()` returns the error), the scene does not change, and the screen fades out and emits `finished`. With `free_current_scene_before_loading` no scene is left then: connect `load_failed` to change to a fallback scene.

Durations are in scaled time: with `Engine.time_scale` at `0.0` the transition does not advance.

## Designing a loading screen

Make a scene with a `LoadingScreen` root. Add a `ColorRect` for the background, a logo, a `ProgressBar` and a `Label`. In the Inspector set:

- **Progress Bar**: path to the `ProgressBar` (any `Range`; it is set through `ratio`, so any min and max work).
- **Tip Label**: path to the `Label` (any node with a `text` property: `Label`, `RichTextLabel`, `Button`).
- **Tips**: the strings shown one after another; **Tip Interval**: seconds per tip (`5.0`).

The same in code:

**GDScript**
```gdscript
var screen := LoadingScreen.new()
screen.progress_bar = ^"Bar"
screen.tip_label = ^"Tip"
screen.tips = PackedStringArray(["Save often.", "Keys open doors."])
screen.tip_interval = 4.0
print(screen.get_current_tip())
```

**C#**
```csharp
var screen = new LoadingScreen();
screen.ProgressBar = "Bar";
screen.TipLabel = "Tip";
screen.Tips = ["Save often.", "Keys open doors."];
screen.TipInterval = 4.0;
GD.Print(screen.GetCurrentTip());
```

**C++ (GDExtension)**
```cpp
LoadingScreen *screen = memnew(LoadingScreen);
screen->set_progress_bar(NodePath("Bar"));
screen->set_tip_label(NodePath("Tip"));
PackedStringArray tips;
tips.push_back("Save often.");
tips.push_back("Keys open doors.");
screen->set_tips(tips);
screen->set_tip_interval(4.0);
```

Shuffle `tips` in a script for a random order. Translation keys are translated by the label as usual. The fade modulates the whole layer, so the children keep their own `modulate`. A `CanvasModulate` inside the screen replaces the fade.

To start a screen yourself and react to the progress, connect `progress_changed`:

**GDScript**
```gdscript
var screen: TransitionScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.next_scene = "res://levels/level_2.tscn"
screen.progress_changed.connect(func(p): print("loaded ", p * 100.0, " %"))
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<TransitionScreen>();
screen.NextScene = "res://levels/level_2.tscn";
screen.ProgressChanged += p => GD.Print("loaded ", p * 100.0, " %");
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> packed = ResourceLoader::get_singleton()->load("res://ui/loading_screen.tscn");
TransitionScreen *screen = Object::cast_to<TransitionScreen>(packed->instantiate());
screen->set_next_scene("res://levels/level_2.tscn");
screen->connect("progress_changed", callable_mp(this, &MyNode::_on_progress_changed));
get_tree()->get_root()->add_child(screen);
```

## Press any key

Set `auto_finish` to `false`. The screen then stays after `loaded` until `finish()` is called. Show the prompt in the `loaded` handler:

**GDScript**
```gdscript
extends LoadingScreen

func _ready():
    auto_finish = false
    loaded.connect(func(): $PressKey.show())

func _unhandled_input(event):
    if event is InputEventKey and event.pressed and get_state() == TransitionScreen.STATE_LOADED:
        finish()
```

**C#**
```csharp
public partial class MyLoading : LoadingScreen
{
    public override void _Ready()
    {
        AutoFinish = false;
        Loaded += () => GetNode<Control>("PressKey").Show();
    }

    public override void _UnhandledInput(InputEvent @event)
    {
        if (@event is InputEventKey key && key.Pressed && GetState() == TransitionScreen.State.Loaded)
        {
            Finish();
        }
    }
}
```

**C++ (GDExtension)**
```cpp
screen->set_auto_finish(false);
screen->connect("loaded", callable_mp(this, &MyNode::_on_loaded)); // show the prompt
// Later, on a key press:
if (screen->get_state() == TransitionScreen::STATE_LOADED) {
	screen->finish();
}
```

With `skippable = true`, a key, mouse button, touch or joypad button emits `skipped` and calls `finish()` for you. The scene still changes only when everything is loaded.

## Boot splash

A `SplashScreen` is the root of the scene set in the project setting **Application > Boot Splash > Scene** (`application/boot_splash/scene`). The engine shows the boot image first, then runs the splash instead of the main scene. It loads the main scene in the background, stays fully visible for at least two seconds (`min_duration`), can be skipped with any key, mouse button, touch or joypad button, changes to the main scene and fades out over it.

Defaults of `SplashScreen`: `min_duration = 2.0`, `skippable = true`, `fade_in_duration = 0.0`.

**GDScript**
```gdscript
ProjectSettings.set_setting("application/boot_splash/scene", "res://ui/splash.tscn")
ProjectSettings.save()
```

**C#**
```csharp
ProjectSettings.SetSetting("application/boot_splash/scene", "res://ui/splash.tscn");
ProjectSettings.Save();
```

**C++ (GDExtension)**
```cpp
ProjectSettings::get_singleton()->set_setting("application/boot_splash/scene", "res://ui/splash.tscn");
ProjectSettings::get_singleton()->save();
```

Rules:

- An empty `next_scene` means `application/run/main_scene`. Set `next_scene` to show another scene first (a second splash, a language selection).
- The splash also runs when the editor runs the main scene. **Run Current Scene** (F6) on another scene and `--scene` with another path skip it.
- Autoloads are created before the splash scene.
- The splash scene and the main scene must be included in the exported PCK.
- Animate the splash with an `AnimationPlayer` (autoplay) or a `VideoStreamPlayer`; connect `skipped` to stop them. Give the background the color of `application/boot_splash/bg_color` so the splash follows the boot image without a visible change.

**GDScript**
```gdscript
extends SplashScreen

func _ready():
    skipped.connect($AnimationPlayer.stop)
```

**C#**
```csharp
public partial class MySplash : SplashScreen
{
    public override void _Ready()
    {
        Skipped += () => GetNode<AnimationPlayer>("AnimationPlayer").Stop();
    }
}
```

**C++ (GDExtension)**
```cpp
splash->connect("skipped", callable_mp(animation_player, &AnimationPlayer::stop).bind(true));
```

## Custom fades

Override `_update_fade(fade)`. It is called every frame while the screen fades in (`fade` rises from `0.0` to `1.0` over `fade_in_duration`) and fades out (back to `0.0` over `fade_out_duration`). The default layer fade is not applied then.

**GDScript**
```gdscript
extends TransitionScreen

func _update_fade(fade):
    $Curtain.position.y = lerpf(-get_viewport().get_visible_rect().size.y, 0.0, fade)
```

**C#**
```csharp
public partial class Curtain : TransitionScreen
{
    public override void _UpdateFade(float fade)
    {
        var curtain = GetNode<Control>("Curtain");
        curtain.Position = new Vector2(curtain.Position.X, Mathf.Lerp(-GetViewport().GetVisibleRect().Size.Y, 0.0f, fade));
    }
}
```

**C++ (GDExtension)**
```cpp
void Curtain::_update_fade(float p_fade) {
	Control *curtain = get_node<Control>("Curtain");
	float height = get_viewport()->get_visible_rect().size.y;
	curtain->set_position(Vector2(curtain->get_position().x, Math::lerp(-height, 0.0f, p_fade)));
}
```

Register the virtual with `GDVIRTUAL_BIND(_update_fade)` in your class, as for any GDExtension virtual.

## Memory option

Set `free_current_scene_before_loading` to `true` to free the current scene as soon as the screen is fully visible; `next_scene` starts loading on the next frame. The old and the new scene are never in memory together, which helps on mobile and Web. Loading starts a little later.

**GDScript**
```gdscript
var screen: TransitionScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.free_current_scene_before_loading = true
screen.next_scene = "res://levels/level_2.tscn"
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<TransitionScreen>();
screen.FreeCurrentSceneBeforeLoading = true;
screen.NextScene = "res://levels/level_2.tscn";
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
screen->set_free_current_scene_before_loading(true);
screen->set_next_scene("res://levels/level_2.tscn");
get_tree()->get_root()->add_child(screen);
```

## Preloading assets

`preload_assets` is a [Preloads](Class-Preloads) resource that is loaded into the [ResourceDatabase](Class-ResourceDatabase) with `preload_from()` while the screen loads the scene. The scene changes only after `ResourceDatabase.preload_finished` for these preloads, and `get_progress()` is `1.0` only when the scene and the preloads are loaded.

**GDScript**
```gdscript
var preloads := Preloads.new()
preloads.paths = PackedStringArray(["res://items/sword.tres", "res://items/shield.tres"])
var screen: TransitionScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.preload_assets = preloads
screen.next_scene = "res://levels/level_2.tscn"
get_tree().root.add_child(screen)
```

**C#**
```csharp
var preloads = new Preloads();
preloads.Paths = ["res://items/sword.tres", "res://items/shield.tres"];
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<TransitionScreen>();
screen.PreloadAssets = preloads;
screen.NextScene = "res://levels/level_2.tscn";
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
Ref<Preloads> preloads;
preloads.instantiate();
PackedStringArray paths;
paths.push_back("res://items/sword.tres");
paths.push_back("res://items/shield.tres");
preloads->set_paths(paths);
screen->set_preload_assets(preloads);
screen->set_next_scene("res://levels/level_2.tscn");
get_tree()->get_root()->add_child(screen);
```

## Overlay without a scene change

With an empty `next_scene`, a `TransitionScreen` or `LoadingScreen` only fades in, waits `min_duration` and fades out. Use it as a curtain around your own scene change. A screen never loads its own scene file.

## Platforms

| Platform | Status |
|---|---|
| Windows, Linux, macOS | Full: background loading with progress. |
| Android, iOS | Full. The native launch screen comes before the engine image splash, then the scene splash. |
| Web (threaded build) | Full. |
| Web (default, no threads) | Works, with one blocking load. `load_threaded_request()` loads on the main thread there, so the screen starts loading only on the frame after it became fully visible: the opaque screen is drawn first, then the game shows that frame (animations, tips and the progress bar stop) until the scene is loaded. Progress jumps from `0.0` to `1.0`. A boot splash is drawn first, then the main scene loads, then `min_duration` runs. |

The screen runs while the tree is paused (`process_mode` is `PROCESS_MODE_ALWAYS`). In the editor it is shown fully visible and does nothing, so it can be designed like any scene; F6 runs it with its real flow. Main thread only.

## Limitations and follow-ups

- Editor templates ("Create template") for splash and loading screens are planned.
- `AnimationPlayer`-driven intro and outro (animation names, durations from the animations) are planned; use `_update_fade()` today.
- `preload_assets` does not report per-item progress yet; the bar reflects the scene load.
- The splash scene, `next_scene` and their assets must be in the exported PCK.
- The boot splash does not run in headless runs (`--headless`), dedicated server exports and with `--quit-after`; the main scene starts directly.
- If the tree quits before a screen from `change_scene_with_transition()` was added (it is added on the next frame), the screen is not freed.

## Further

- Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [Preloads](Class-Preloads), [ResourceDatabase](Class-ResourceDatabase)

Issue: #399

## Measurements

No metric was measured yet (the build is pending). Planned:

- Frame time during loading (with and without a progress bar and tips).
- Peak memory with and without `free_current_scene_before_loading`.

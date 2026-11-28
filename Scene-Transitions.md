# Scene Transitions

Change scenes behind a screen that fades in, loads the next scene in the background, shows progress and tips, and fades out over the new scene. Design the screen like any scene (background, logo, progress bar), then call `SceneTree.change_scene_with_transition()`. The same screens work as a boot splash after the engine image.

To follow along, open the folder `scene-transitions/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/scene-transitions): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order: `resources/loading_screen.tscn` is the loading screen of this page.

Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [LoadProgress](Class-LoadProgress).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Flow and states](#flow-and-states)<br>
3\. [Designing a loading screen](#designing-a-loading-screen)<br>
4\. [Templates](#templates)<br>
&emsp;4.1\. [From the editor](#from-the-editor)<br>
&emsp;4.2\. [From code](#from-code)<br>
5\. [Press any key](#press-any-key)<br>
6\. [Boot splash](#boot-splash)<br>
7\. [Custom fades](#custom-fades)<br>
8\. [Intro and outro animations](#intro-and-outro-animations)<br>
9\. [Memory option](#memory-option)<br>
10\. [Preloading assets](#preloading-assets)<br>
11\. [Load progress](#load-progress)<br>
&emsp;11.1\. ["n / X loaded" for a manifest](#n--x-loaded-for-a-manifest)<br>
&emsp;11.2\. ["n / X loaded" for preload_from](#n--x-loaded-for-preload_from)<br>
&emsp;11.3\. [In a loading screen](#in-a-loading-screen)<br>
12\. [Overlay without a scene change](#overlay-without-a-scene-change)<br>
13\. [Platforms](#platforms)<br>
14\. [Limitations and follow-ups](#limitations-and-follow-ups)<br>
15\. [Further](#further)<br>
16\. [Measurements](#measurements)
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

## Templates

Splash and loading screens do not have to be built by hand. Create one from a template, open it, change the look. Class: [TransitionScreen](Class-TransitionScreen).

### From the editor

**Project > Tools > Create Splash Screen Scene...** or **Create Loading Screen Scene...**: choose a file name (default `res://splash_screen.tscn` and `res://loading_screen.tscn`). The scene is saved and opened. For a splash scene the editor then asks whether to set it as **Application > Boot Splash > Scene**.

What the scenes contain:

- `Background` (`ColorRect`): the color of `application/boot_splash/bg_color`.
- `Content/Column`: the logo (boot splash image, else the project icon, else the project name). A loading screen also has a smaller logo, a `Tip` label, a `ProgressBar` and a `Count` label.
- `AnimationPlayer`: `intro` and `outro` (the background and the content fade).
- Root: a `SplashScreen` (2 s, skippable), or a `LoadingScreen` with `progress_bar`, `tip_label`, `count_label` and two tips set, `min_duration` 0.5.

The splash template:

![The splash screen template: the project logo on the boot splash background color](images/Scene-Transitions/template-splash.png)

The loading template, with the tip, the progress bar and the count while loading:

![The loading screen template: logo, tip text, progress bar and the count 12 / 40](images/Scene-Transitions/template-loading.png)

The root already uses the animations (`animation_player`, `intro_animation`, `outro_animation`; see [Transition Animations](441-feature-transition-animation-progress)). Edit the animations, the nodes or the tips like in any scene.

Start a loading screen made from the template:

**GDScript**
```gdscript
var screen: PackedScene = load("res://loading_screen.tscn")
get_tree().change_scene_with_transition("res://levels/level_2.tscn", screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://loading_screen.tscn");
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn", screen);
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> screen = ResourceLoader::get_singleton()->load("res://loading_screen.tscn");
get_tree()->change_scene_with_transition("res://levels/level_2.tscn", screen);
```

### From code

`TransitionScreen.create_template()` returns the same scene as a `PackedScene`, for example to create it at the start of a tool script or a build step.

**GDScript**
```gdscript
var scene := TransitionScreen.create_template(TransitionScreen.TEMPLATE_LOADING)
ResourceSaver.save(scene, "res://loading_screen.tscn")
```

**C#**
```csharp
PackedScene scene = TransitionScreen.CreateTemplate(TransitionScreen.Template.Loading);
ResourceSaver.Save(scene, "res://loading_screen.tscn");
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> scene = TransitionScreen::create_template(TransitionScreen::TEMPLATE_LOADING);
ResourceSaver::get_singleton()->save(scene, "res://loading_screen.tscn");
```

The scenes use only stock nodes. Make sure the saved scene is in the export, it is referenced by path.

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

## Intro and outro animations

Add an `AnimationPlayer` as a child of the screen with two animations, then set in the Inspector (group **Animation**): **Animation Player** (path), **Intro Animation**, **Outro Animation** (the names are suggested from the player).

- The **intro** plays while the screen covers the old scene. It has to cover the screen (slide in, dissolve in), because the scene changes right after it. The next scene starts loading together with it.
- The **outro** plays after the scene changed. It has to uncover the new scene (slide away, dissolve out). The screen frees itself when it is done.
- The length of the animation (divided by the player's speed scale) is the duration. `fade_in_duration` and `fade_out_duration` are ignored for an animated phase.
- The two phases are independent: an animated intro with the built-in outro works (the fade-out starts opaque), and the other way round. With an empty name, or when the player or the animation is not found (a warning is printed), the built-in fade runs. **The built-in fade stays the default.**
- While an animation drives a phase, the layer stays opaque and `_update_fade()` is not called. `get_fade()` still runs from 0 to 1 (intro) and from 1 to 0 (outro) with the animation.

**GDScript**
```gdscript
var screen := TransitionScreen.new()
var player := AnimationPlayer.new()
player.name = "Player"
player.add_animation_library("", my_library) # with "slide_in" and "slide_out"
screen.add_child(player)
screen.animation_player = ^"Player"
screen.intro_animation = &"slide_in"
screen.outro_animation = &"slide_out"
screen.next_scene = "res://levels/level_2.tscn"
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = new TransitionScreen();
var player = new AnimationPlayer { Name = "Player" };
player.AddAnimationLibrary("", myLibrary); // with "slide_in" and "slide_out"
screen.AddChild(player);
screen.AnimationPlayer = "Player";
screen.IntroAnimation = "slide_in";
screen.OutroAnimation = "slide_out";
screen.NextScene = "res://levels/level_2.tscn";
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
TransitionScreen *screen = memnew(TransitionScreen);
AnimationPlayer *player = memnew(AnimationPlayer);
player->set_name("Player");
player->add_animation_library("", my_library); // with "slide_in" and "slide_out"
screen->add_child(player);
screen->set_animation_player(NodePath("Player"));
screen->set_intro_animation("slide_in");
screen->set_outro_animation("slide_out");
screen->set_next_scene("res://levels/level_2.tscn");
get_tree()->get_root()->add_child(screen);
```

In the editor the screen is idle and the player does nothing, so you design and preview the animations like in any scene (F6 runs the real flow).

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

## Load progress

[LoadProgress](Class-LoadProgress) is a snapshot with `get_loaded_count()`, `get_total_count()`, `get_ratio()` (0 to 1, includes the progress of files that are still loading where the loader reports it) and `is_finished()`.

- `ResourceDatabase.preload_from(preloads)`: signal `preload_progress(preloads, progress)` after each file, `get_preload_progress()` for polling. The files of the `Preloads.manifests` count too.
- A `FilesManifest` loaded directly: `ResourceLoader.load_threaded_get_manifest_status(manifest)` every frame, then `load_threaded_get_manifest(manifest)` for the resources (path to resource).
- A transition screen: `get_load_progress()` and the signal `progress_changed(progress)` (the ratio). The scene counts as one file next to the files of `preload_assets`.

### "n / X loaded" for a manifest

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.folder_paths = PackedStringArray(["res://levels/"])
manifest.extensions = PackedStringArray([".tscn"])

func _ready():
    ResourceLoader.load_threaded_request_manifest(manifest)

func _process(_delta):
    var progress := ResourceLoader.load_threaded_step_manifest(manifest)
    $Label.text = "%d / %d loaded" % [progress.get_loaded_count(), progress.get_total_count()]
    $ProgressBar.ratio = progress.get_ratio()
    if progress.is_finished():
        var resources := ResourceLoader.load_threaded_get_manifest(manifest)
        set_process(false)
```

**C#**
```csharp
public override void _Process(double delta)
{
    LoadProgress progress = ResourceLoader.LoadThreadedStepManifest(_manifest);
    GetNode<Label>("Label").Text = $"{progress.GetLoadedCount()} / {progress.GetTotalCount()} loaded";
    GetNode<ProgressBar>("ProgressBar").Ratio = progress.GetRatio();
    if (progress.IsFinished())
    {
        Godot.Collections.Dictionary resources = ResourceLoader.LoadThreadedGetManifest(_manifest);
        SetProcess(false);
    }
}
```

**C++ (GDExtension)**
```cpp
Ref<LoadProgress> progress = ResourceLoader::get_singleton()->load_threaded_step_manifest(manifest);
label->set_text(vformat("%d / %d loaded", progress->get_loaded_count(), progress->get_total_count()));
if (progress->is_finished()) {
	Dictionary resources = ResourceLoader::get_singleton()->load_threaded_get_manifest(manifest);
}
```

`load_threaded_get_manifest_status()` only asks, on every platform. Start the load with `load_threaded_request_manifest()` and call `load_threaded_step_manifest()` every frame: it returns the same progress and, without threads (Web), loads one more file per call. After `load_threaded_get_manifest()` took the resources, the status reports no loaded files and starts nothing.

### "n / X loaded" for preload_from

**GDScript**
```gdscript
ResourceDatabase.preload_progress.connect(func(preloads, progress):
    $Label.text = "%d / %d loaded" % [progress.get_loaded_count(), progress.get_total_count()])
ResourceDatabase.preload_from(preloads)
```

**C#**
```csharp
ResourceDatabase.Singleton.PreloadProgress += (preloads, progress) =>
    GetNode<Label>("Label").Text = $"{progress.GetLoadedCount()} / {progress.GetTotalCount()} loaded";
ResourceDatabase.PreloadFrom(preloads);
```

**C++ (GDExtension)**
```cpp
ResourceDatabase::get_singleton()->connect("preload_progress", callable_mp(this, &MyNode::_on_preload_progress));
```

### In a loading screen

Set **Count Label** (any node with a `text` property) and **Count Format** (default `%d / %d`) on a `LoadingScreen`, next to **Progress Bar**. The counts are the loaded files and the total: the next scene counts as one file, plus the files of **Preload Assets** (also its manifests).

**GDScript**
```gdscript
var screen: LoadingScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.count_label = ^"Count"
screen.count_format = "%d / %d loaded"
screen.preload_assets = my_preloads
screen.next_scene = "res://levels/level_2.tscn"
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<LoadingScreen>();
screen.CountLabel = "Count";
screen.CountFormat = "%d / %d loaded";
screen.PreloadAssets = myPreloads;
screen.NextScene = "res://levels/level_2.tscn";
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
LoadingScreen *screen = Object::cast_to<LoadingScreen>(packed->instantiate());
screen->set_count_label(NodePath("Count"));
screen->set_count_format("%d / %d loaded");
screen->set_preload_assets(my_preloads);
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
| Web (default, no threads), preload assets | The screen loads its `preload_assets` one file per frame while it is drawn, so each frame blocks for one file only: keep single files small. `load_threaded_request_manifest()` loads nothing there, `load_threaded_step_manifest()` loads one more file per call, and `ResourceDatabase.preload_from()` called directly stays synchronous (progress signals follow at once on the next frame). |
| Web (default, no threads) | Works, with one blocking load. `load_threaded_request()` loads on the main thread there, so the screen starts loading only on the frame after it became fully visible: the opaque screen is drawn first, then the game shows that frame (animations, tips and the progress bar stop) until the scene is loaded. Progress jumps from `0.0` to `1.0`. A boot splash is drawn first, then the main scene loads, then `min_duration` runs. |

The screen runs while the tree is paused (`process_mode` is `PROCESS_MODE_ALWAYS`). In the editor it is shown fully visible and does nothing, so it can be designed like any scene; F6 runs it with its real flow. Main thread only.

## Limitations and follow-ups

- The bar and `get_progress()` average the scene and the `preload_assets`; the counts treat the scene as one file.
- The splash scene, `next_scene` and their assets must be in the exported PCK.
- The boot splash does not run in headless runs (`--headless`), dedicated server exports and with `--quit-after`; the main scene starts directly.
- If the tree quits before a screen from `change_scene_with_transition()` was added (it is added on the next frame), the screen is not freed.

## Further

- Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [LoadProgress](Class-LoadProgress), [Preloads](Class-Preloads), [ResourceDatabase](Class-ResourceDatabase), [ResourceLoader](Class-ResourceLoader)

Issues: #399, #440, #441, #442

## Measurements

No metric was measured yet. Planned:

- Frame time during loading (with and without a progress bar and tips).
- Peak memory with and without `free_current_scene_before_loading`.
- Frame time of a 200-file manifest load with and without threads (#441).

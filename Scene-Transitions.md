# Scene Transitions

> [!IMPORTANT]
> **VERSION:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399) [!432](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/432)

Change scenes behind a screen that fades in, loads the next scene in the background, shows progress and tips, and fades out over the new scene. Design the screen like any scene (background, logo, progress bar), then call `SceneTree.change_scene_with_transition()`. The same screens work as a boot splash after the engine image.

To follow along, open the folder `scene-transitions/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/scene-transitions): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order: `resources/loading_screen.tscn` is the loading screen of this page.

Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [LoadRequest](Class-LoadRequest), [LoadRequestObserver](Class-LoadRequestObserver).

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
&emsp;11.2\. ["n / X loaded" for preloads](#n--x-loaded-for-preloads)<br>
&emsp;11.3\. [In a loading screen](#in-a-loading-screen)<br>
&emsp;11.4\. [Custom loading steps](#custom-loading-steps)<br>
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

Signals in order: `started`, `loaded`, `finished` (the progress comes from `get_load_progress()`, see [Load progress](#load-progress)); `skipped` when a skip input was pressed. If loading fails, the screen emits `load_failed(error)` instead of `loaded` (`get_load_error()` returns the error), the scene does not change, and the screen fades out and emits `finished`. With `free_current_scene_before_loading` no scene is left then: connect `load_failed` to change to a fallback scene.

Durations are in scaled time: with `Engine.time_scale` at `0.0` the transition does not advance.

## Designing a loading screen

Make a scene with a `LoadingScreen` root. Add a `ColorRect` for the background, a logo, a `ProgressBar` and two `Label`s. Add a `LoadRequestObserver` as a child of the `ProgressBar` and of the count `Label` and set **Source** to **Running Transition** on both (see [In a loading screen](#in-a-loading-screen)). In the Inspector of the root set:

- **Tip Label**: path to the `Label` (any node with a `text` property: `Label`, `RichTextLabel`, `Button`).
- **Tips**: the strings shown one after another; **Tip Interval**: seconds per tip (`5.0`).

The same in code:

**GDScript**
```gdscript
var screen := LoadingScreen.new()
screen.tip_label = ^"Tip"
screen.tips = PackedStringArray(["Save often.", "Keys open doors."])
screen.tip_interval = 4.0
print(screen.get_current_tip())
```

**C#**
```csharp
var screen = new LoadingScreen();
screen.TipLabel = "Tip";
screen.Tips = ["Save often.", "Keys open doors."];
screen.TipInterval = 4.0;
GD.Print(screen.GetCurrentTip());
```

**C++ (GDExtension)**
```cpp
LoadingScreen *screen = memnew(LoadingScreen);
screen->set_tip_label(NodePath("Tip"));
PackedStringArray tips;
tips.push_back("Save often.");
tips.push_back("Keys open doors.");
screen->set_tips(tips);
screen->set_tip_interval(4.0);
```

Shuffle `tips` in a script for a random order. Translation keys are translated by the label as usual. The fade modulates the whole layer, so the children keep their own `modulate`. A `CanvasModulate` inside the screen replaces the fade.

To start a screen yourself and react to the progress, connect `changed` of its request:

**GDScript**
```gdscript
var screen: TransitionScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.next_scene = "res://levels/level_2.tscn"
screen.get_load_progress().changed.connect(func(): print("loaded ", screen.get_load_progress().get_ratio() * 100.0, " %"))
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<TransitionScreen>();
screen.NextScene = "res://levels/level_2.tscn";
screen.GetLoadProgress().Changed += () => GD.Print("loaded ", screen.GetLoadProgress().GetRatio() * 100.0, " %");
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> packed = ResourceLoader::get_singleton()->load("res://ui/loading_screen.tscn");
TransitionScreen *screen = Object::cast_to<TransitionScreen>(packed->instantiate());
screen->set_next_scene("res://levels/level_2.tscn");
screen->get_load_progress()->connect("changed", callable_mp(this, &MyNode::_on_load_changed));
get_tree()->get_root()->add_child(screen);
```

## Templates

Splash and loading screens do not have to be built by hand. Create one from a template, open it, change the look. Class: [TransitionScreen](Class-TransitionScreen).

### From the editor

**Project > Tools > Create Splash Screen Scene...** or **Create Loading Screen Scene...**: choose a file name (default `res://splash_screen.tscn` and `res://loading_screen.tscn`). The scene is saved and opened. For a splash scene the editor then asks whether to set it as **Application > Boot Splash > Scene** (replacing the scene that is set). The Boot Splash page of the Project Settings has the same **Create Splash Screen Scene...** button under **Scene**.

From the Project Settings: **Application > Boot Splash** lists the boot image settings (`bg_color`, `show_image`, `image`, `stretch_mode`, `use_filter`, `minimum_display_time`) under the header **Boot image** (shown while the engine starts) and `scene` under **Splash scene** (runs after the start, before the main scene). Under `scene`, **Create from Default...** asks where to save the scene, saves it, sets `application/boot_splash/scene` and opens it. The setting keys are the same as before.

![Project Settings, Application > Boot Splash: the headers Boot image and Splash scene, and the button Create Splash Screen Scene...](images/Scene-Transitions/ps-boot-splash.png)

What the scenes contain:

- `Background` (`ColorRect`): the color of `application/boot_splash/bg_color`.
- Splash: `Content/Logo` (`TextureRect`), the look of Godot's boot splash. It exists only when `show_image` is on. Its image is `application/boot_splash/image`, else Godot's boot logo (saved once as `splash_logo.png` next to the scene; an existing `splash_logo.png` in that folder is reused whatever it shows, so delete or rename it to get Godot's logo again; the project icon is not used). `stretch_mode` sets the stretch and expand mode of the logo (Disabled: keep centered; Keep: keep aspect centered; Keep Width and Keep Height: the same, fitting the width or height; Cover: keep aspect covered; Ignore: scaled to the screen), `use_filter` sets the texture filter.
- Loading screen: `Content/Column` with the logo (boot splash image, else the project icon), the project name, a `Tip` label, a `ProgressBar` and a `Count` label; the bar and the label each have a `LoadRequestObserver` child.
- `AnimationPlayer`: `intro` and `outro` (the background and the content fade).
- Root: a `SplashScreen` (2 s, skippable; this `min_duration` is the hold time, `minimum_display_time` only belongs to the boot image, so the two never add up), or a `LoadingScreen` with `tip_label` and two tips set, `min_duration` 0.5.

The splash template:

![The splash screen template opened in the editor: a SplashScreen root with Background, Content/Logo and an AnimationPlayer](images/Scene-Transitions/template-splash.png)

The loading template, with the tip, the progress bar and the count while loading:

![The loading screen template: logo, tip text, progress bar and the count 12 / 40](images/Scene-Transitions/template-loading.png)

The root already uses the animations (`animation_player`, `intro_animation`, `outro_animation`; see [Intro and outro animations](#intro-and-outro-animations)). Edit the animations, the nodes or the tips like in any scene.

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

`preload_assets` is a [Preloads](Class-Preloads) resource that is loaded into the [ResourceDatabase](Class-ResourceDatabase) with `preload_from()` while the screen loads the scene. The scene changes only after `ResourceDatabase.preload_finished` for these preloads, and they are the step `assets` of the screen's request, so the ratio is `1.0` only when the scene and the preloads are loaded.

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

[LoadRequest](Class-LoadRequest) reports the progress of loads with signals: `get_completed_count()`, `get_total_count()`, `get_ratio()` (0 to 1, includes the progress of files that are still loading where the loader reports it) and `get_current_status_text()`. It has the signals `started`, `changed`, `finished` and `failed(error)`.

- A group of loads: `LoadRequest.new()`, then `add_resource()`, `add_manifest()`, `add_preloads()` (the same as `ResourceDatabase.preload_from()`), `add_custom()` and `add_request()` add steps; `start()` starts them, `cancel()` stops them.
- A transition screen: `get_load_progress()` returns its live `LoadRequest` (the same object until the screen is freed). It has the steps `scene` (the next scene, loaded and built in slices) and `assets` (`preload_assets`), each only if set, and the custom steps of a script. Only a failed `scene` step fails the transition (`load_failed`); a failed asset file or custom step does not. If the screen is freed early, the request is canceled. Do not hard-code totals: compare completed with total or use `get_ratio()`.

### "n / X loaded" for a manifest

**GDScript**
```gdscript
var manifest := FilesManifest.new()
manifest.folder_paths = PackedStringArray(["res://levels/"])
manifest.extensions = PackedStringArray([".tscn"])
var request := LoadRequest.new()

func _ready():
    request.add_manifest(manifest, &"levels")
    request.changed.connect(_on_changed)
    request.finished.connect(_on_finished)
    request.start()

func _on_changed():
    $Label.text = "%d / %d loaded" % [request.get_completed_count(), request.get_total_count()]
    $ProgressBar.ratio = request.get_ratio()

func _on_finished():
    var levels := request.get_resources()
```

**C#**
```csharp
private LoadRequest _request = new LoadRequest();

public override void _Ready()
{
    _request.AddManifest(_manifest, "levels");
    _request.Changed += OnChanged;
    _request.Finished += OnFinished;
    _request.Start();
}

private void OnChanged()
{
    GetNode<Label>("Label").Text = $"{_request.GetCompletedCount()} / {_request.GetTotalCount()} loaded";
    GetNode<ProgressBar>("ProgressBar").Ratio = _request.GetRatio();
}

private void OnFinished()
{
    var levels = _request.GetResources();
}
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> request;
request.instantiate();
request->add_manifest(manifest, "levels");
request->connect("changed", callable_mp(this, &MyNode::_on_changed));
request->start();
```

The signals come on the main thread, at most once per message queue flush, so no polling is needed. Without thread support (default Web export) the files load on the main thread, one file per frame.

### "n / X loaded" for preloads

**GDScript**
```gdscript
var request := LoadRequest.new()

func _ready():
    request.add_preloads(preloads)
    request.changed.connect(_on_request_changed)
    request.start()

func _on_request_changed():
    $Label.text = "%d / %d loaded" % [request.get_completed_count(), request.get_total_count()]
```

Connect a method (or a lambda that does not capture the request). A lambda that captures `request` and is connected to `request.changed` keeps the request alive forever: the request holds the connection, the connection holds the lambda, the lambda holds the request.

**C#**
```csharp
private readonly LoadRequest _request = new();

public override void _Ready()
{
    _request.AddPreloads(_preloads);
    _request.Changed += OnRequestChanged;
    _request.Start();
}

private void OnRequestChanged()
{
    GetNode<Label>("Label").Text = $"{_request.GetCompletedCount()} / {_request.GetTotalCount()} loaded";
}
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> request;
request.instantiate();
request->add_preloads(preloads);
request->connect("changed", callable_mp(this, &MyNode::_on_changed));
request->start();
```

### In a loading screen

Show the progress with a `LoadRequestObserver` ([class](Class-LoadRequestObserver)) whose **Source** is `SOURCE_RUNNING_TRANSITION`. It takes the live request of the screen once when it enters the tree. Put one under a `ProgressBar` (it fills the bar) and one under a `Label` (it writes `{completed} / {total}` by its **Text Format**, empty until the total is known). The loading template already has both. The same in code:

**GDScript**
```gdscript
var screen: LoadingScreen = preload("res://ui/loading_screen.tscn").instantiate()
var bar_observer := LoadRequestObserver.new()
bar_observer.source = LoadRequestObserver.SOURCE_RUNNING_TRANSITION
screen.get_node("Bar").add_child(bar_observer)
var count_observer := LoadRequestObserver.new()
count_observer.source = LoadRequestObserver.SOURCE_RUNNING_TRANSITION
count_observer.text_format = "{completed} / {total} loaded"
screen.get_node("Count").add_child(count_observer)
screen.preload_assets = my_preloads
screen.next_scene = "res://levels/level_2.tscn"
get_tree().root.add_child(screen)
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<LoadingScreen>();
var barObserver = new LoadRequestObserver();
barObserver.Source = LoadRequestObserver.SourceEnum.RunningTransition;
screen.GetNode("Bar").AddChild(barObserver);
var countObserver = new LoadRequestObserver();
countObserver.Source = LoadRequestObserver.SourceEnum.RunningTransition;
countObserver.TextFormat = "{completed} / {total} loaded";
screen.GetNode("Count").AddChild(countObserver);
screen.PreloadAssets = myPreloads;
screen.NextScene = "res://levels/level_2.tscn";
GetTree().Root.AddChild(screen);
```

**C++ (GDExtension)**
```cpp
LoadingScreen *screen = Object::cast_to<LoadingScreen>(packed->instantiate());
LoadRequestObserver *bar_observer = memnew(LoadRequestObserver);
bar_observer->set_source(LoadRequestObserver::SOURCE_RUNNING_TRANSITION);
screen->get_node<ProgressBar>("Bar")->add_child(bar_observer);
LoadRequestObserver *count_observer = memnew(LoadRequestObserver);
count_observer->set_source(LoadRequestObserver::SOURCE_RUNNING_TRANSITION);
count_observer->set_text_format("{completed} / {total} loaded");
screen->get_node<Label>("Count")->add_child(count_observer);
screen->set_preload_assets(my_preloads);
screen->set_next_scene("res://levels/level_2.tscn");
get_tree()->get_root()->add_child(screen);
```

The scene counts its files and nodes, `preload_assets` its files. Other displays of the observer work the same way: a `TextureProgressBar`, a `PathFollow2D` ship on a route, a spinner that is visible while loading.

### Custom loading steps

A script on the screen can add its own step to the live request, for example to wait for a server before the scene changes. Add it before the transition starts (in `_ready()`, or before the screen is added to the tree) and complete it when done. The scene changes, and `loaded` is emitted, only after all steps are finished. The observers show the step like the others.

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
public partial class MyLoading : LoadingScreen
{
    public override void _Ready()
    {
        var server = GetLoadProgress().AddCustom("server");
        server.StatusText = "Connecting";
        Network.Connected += () => server.CompleteUnit(1);
    }
}
```

**C++ (GDExtension)**
```cpp
void MyLoading::_ready() {
	Ref<LoadRequest> server = get_load_progress()->add_custom("server");
	server->set_status_text("Connecting");
	network->connect("connected", callable_mp(server.ptr(), &LoadRequest::complete_unit).bind(1));
}
```

A failed custom step does not fail the transition; only the `scene` step does.

## Overlay without a scene change

With an empty `next_scene`, a `TransitionScreen` or `LoadingScreen` only fades in, waits `min_duration` and fades out. Use it as a curtain around your own scene change. A screen never loads its own scene file.

## Platforms

| Platform | Status |
|---|---|
| Windows, Linux, macOS | Full: background loading with progress. |
| Android, iOS | Full. The native launch screen comes before the engine image splash, then the scene splash. |
| Web (threaded build) | Full. |
| Web (default, no threads), preload assets | The screen loads its `preload_assets` one file per frame while it is drawn, so each frame blocks for one file only: keep single files small. `ResourceDatabase.preload_from()` called directly stays synchronous (progress signals follow at once on the next frame); a `LoadRequest` loads one file per frame. |
| Web (default, no threads) | Works. The files load on the main thread, one per frame, so the screen starts loading only on the frame after it became fully visible: the opaque screen is drawn first, then the files load one per frame. The bar moves per file; a single big file is one frame in which the screen does not move. A boot splash is drawn first, then the main scene loads, then `min_duration` runs. |

The screen runs while the tree is paused (`process_mode` is `PROCESS_MODE_ALWAYS`). In the editor it is shown fully visible and does nothing, so it can be designed like any scene; F6 runs it with its real flow. Main thread only.

## Limitations and follow-ups

- The counts are loading units (files and nodes of the scene), not only files; do not hard-code totals.
- The splash scene, `next_scene` and their assets must be in the exported PCK.
- The boot splash does not run in headless runs (`--headless`), dedicated server exports and with `--quit-after`; the main scene starts directly.
- If the tree quits before a screen from `change_scene_with_transition()` was added (it is added on the next frame), the screen is not freed.

## Further

- Classes: [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [LoadRequest](Class-LoadRequest), [LoadRequestObserver](Class-LoadRequestObserver), [Preloads](Class-Preloads), [ResourceDatabase](Class-ResourceDatabase), [ResourceLoader](Class-ResourceLoader)

Issues: #399, #440, #441, #442, #491

## Measurements

No metric was measured yet. Planned:

- Frame time during loading (with and without a progress bar and tips).
- Peak memory with and without `free_current_scene_before_loading`.
- Frame time of a 200-file manifest load with and without threads (#441).

# Load Requests

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#488](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/488) [!515](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/515)

Load everything a screen waits for with one object and show its progress without polling: resources, the files of a manifest, preloads, scenes built over several frames, thousands of spawned nodes and steps of your own. A `LoadRequest` counts the real units (files, load steps inside a file, nodes, your own units) and reports them with signals; a `LoadRequestObserver` puts them on a bar, a label or a corner indicator.

To follow along, open the folder `load-requests/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/load-requests): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, `resources/` holds the files of the loading cases.

Classes: [LoadRequest](Class-LoadRequest), [LoadRequestObserver](Class-LoadRequestObserver), [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen).

<!-- toc -->
**Contents**

1\. [Which class for which problem](#which-class-for-which-problem)<br>
2\. [Quick start](#quick-start)<br>
3\. [Steps and results](#steps-and-results)<br>
4\. [Weights](#weights)<br>
5\. [Scenes and spawns in slices](#scenes-and-spawns-in-slices)<br>
&emsp;5.1\. [Building a level](#building-a-level)<br>
&emsp;5.2\. [Spawning many nodes](#spawning-many-nodes)<br>
&emsp;5.3\. [What is counted](#what-is-counted)<br>
6\. [Cancel](#cancel)<br>
7\. [Showing a request: LoadRequestObserver](#showing-a-request-loadrequestobserver)<br>
8\. [Loading cases](#loading-cases)<br>
&emsp;8.1\. [Boot](#boot)<br>
&emsp;8.2\. [Level change](#level-change)<br>
&emsp;8.3\. [Background streaming](#background-streaming)<br>
&emsp;8.4\. [Combined](#combined)<br>
&emsp;8.5\. [Web](#web)<br>
9\. [Good to know](#good-to-know)<br>
10\. [Platforms](#platforms)<br>
11\. [Further](#further)<br>
12\. [Measurements](#measurements)<br>
&emsp;12.1\. [Scenes and spawns in slices (#489)](#scenes-and-spawns-in-slices-489)<br>
&emsp;12.2\. [Requests (#488)](#requests-488)
<!-- /toc -->

## Which class for which problem

| Class | Kind | Problem it solves | Where it is used | When you need it |
|---|---|---|---|---|
| [`LoadRequest`](Class-LoadRequest) | `RefCounted` | Loading has many sources with different shapes and no common progress; one object starts them, counts real units and composes them into one bar | game code, `TransitionScreen`, world streaming | whenever something should show or wait for load progress; not for a single `load()` without UI |
| [`LoadRequestObserver`](Class-LoadRequestObserver) | `Node` | Showing progress needs glue code per screen; one node pushes a request into stock nodes on its events | loading screens, popups, HUD indicators, route maps, 3D and XR through a `SubViewport` | whenever a request is shown; code that only waits (`await request.finished`) does not need it |
| [`TransitionScreen`](Class-TransitionScreen), [`LoadingScreen`](Class-LoadingScreen), [`SplashScreen`](Class-SplashScreen) | `CanvasLayer` | fade, change the scene while it is covered, block input, boot splash | level changes, boot | when the scene changes behind a covering screen; a popup or a corner indicator does not need them |

`ResourceLoader.load_threaded_request()`, `load_threaded_get_status()` and `load_threaded_get()` stay the low-level API without a progress object. `PackedScene.instantiate()` is unchanged; `add_scene()` builds with the same code in slices.

## Quick start

A bar and a label with an observer each, and one request for a manifest, a resource and a step of your own:

**GDScript**
```gdscript
# ProgressBar
#   LoadRequestObserver          (smoothing = 0.3)
# Label
#   LoadRequestObserver          (text_format = "{status} ({percent} %)")
var request := LoadRequest.new()
var manifest := FilesManifest.new()
manifest.folder_paths = PackedStringArray(["res://levels"])
manifest.extensions = PackedStringArray(["tscn"])
var scenes := request.add_manifest(manifest, &"scenes")
scenes.status_text = "Loading scenes"
request.add_resource("res://icon.svg", "Texture2D", &"icon")
var server := request.add_custom(&"server")
server.status_text = "Asking the server"
# Give the server the largest part of the bar.
request.weight_mode = LoadRequest.WEIGHT_MODE_CUSTOM
server.weight = 2.0
$ProgressBar/LoadRequestObserver.progress = request
$Label/LoadRequestObserver.progress = request
request.failed.connect(_on_failed)
request.start()
# When the server answered:
server.complete_unit()
await request.finished
```

**C#**
```csharp
var request = new LoadRequest();
var manifest = new FilesManifest();
manifest.FolderPaths = ["res://levels"];
manifest.Extensions = ["tscn"];
LoadRequest scenes = request.AddManifest(manifest, "scenes");
scenes.StatusText = "Loading scenes";
request.AddResource("res://icon.svg", "Texture2D", "icon");
LoadRequest server = request.AddCustom("server");
server.StatusText = "Asking the server";
// Give the server the largest part of the bar.
request.WeightMode = LoadRequest.WeightModeEnum.Custom;
server.Weight = 2.0f;
GetNode<LoadRequestObserver>("ProgressBar/LoadRequestObserver").Progress = request;
GetNode<LoadRequestObserver>("Label/LoadRequestObserver").Progress = request;
request.Failed += error => GD.Print("Loading failed: ", error);
request.Start();
// When the server answered:
server.CompleteUnit();
await ToSignal(request, LoadRequest.SignalName.Finished);
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> request;
request.instantiate();
Ref<FilesManifest> manifest;
manifest.instantiate();
manifest->set_folder_paths(PackedStringArray({ "res://levels" }));
manifest->set_extensions(PackedStringArray({ "tscn" }));
Ref<LoadRequest> scenes = request->add_manifest(manifest, "scenes");
scenes->set_status_text("Loading scenes");
request->add_resource("res://icon.svg", "Texture2D", "icon");
Ref<LoadRequest> server = request->add_custom("server");
server->set_status_text("Asking the server");
request->set_weight_mode(LoadRequest::WEIGHT_MODE_CUSTOM);
server->set_weight(2.0);
get_node<LoadRequestObserver>("ProgressBar/LoadRequestObserver")->set_progress(request);
get_node<LoadRequestObserver>("Label/LoadRequestObserver")->set_progress(request);
request->connect("finished", callable_mp(this, &Boot::_on_loaded));
request->start();
```

`start()` returns at once. Files load on worker threads; the request emits `changed` only when a file or a load step inside a file finished, a unit of your own completed or a value was set, at most once per frame. `finished` comes when every step is done, `failed(error)` when a step failed.

## Steps and results

A request made with `LoadRequest.new()` is a group. Each `add_*()` adds a step, and every step is again a `LoadRequest` with its own counts, `status_text` and signals:

| Method | Step | Units |
|---|---|---|
| `add_resource(path, type_hint, name)` | one file and its dependencies that are not cached yet | files, plus load steps inside a file |
| `add_manifest(manifest, name)` | the files of a [`FilesManifest`](Class-FilesManifest) | files |
| `add_preloads(preloads, name)` | the files of a [`Preloads`](Class-Preloads), stored in the `ResourceDatabase` like `preload_from()` | files |
| `add_scene(path, parent, name)` | a scene file, then its nodes built in slices | files, then nodes |
| `add_spawn(scene, count, parent, setup, name)` | `count` instances of a scene added to `parent` | instances |
| `add_custom(name, total)` | your own work; call `complete_unit()` | your units |
| `add_request(request, name)` | an existing request nested as a step | its units |

When the request finished, take the results:

**GDScript**
```gdscript
var icon: Texture2D = request.get_resource("res://icon.svg")
print("Loaded files: ", request.get_resources().size())
for step: LoadRequest in request.get_steps():
	print(step.get_name(), ": ", step.get_completed_count(), " / ", step.get_total_count())
```

**C#**
```csharp
var icon = (Texture2D)request.GetResource("res://icon.svg");
GD.Print("Loaded files: ", request.GetResources().Count);
foreach (LoadRequest step in request.GetSteps())
{
    GD.Print(step.GetName(), ": ", step.GetCompletedCount(), " / ", step.GetTotalCount());
}
```

**C++ (GDExtension)**
```cpp
Ref<Texture2D> icon = request->get_resource("res://icon.svg");
TypedArray<LoadRequest> steps = request->get_steps();
for (int64_t idx = 0; idx < steps.size(); idx++) {
	Ref<LoadRequest> step = steps[idx];
	UtilityFunctions::print(step->get_name(), ": ", step->get_completed_count(), " / ", step->get_total_count());
}
```

`get_step(name)` finds a step by name, `get_current_step()` and `get_current_status_text()` tell what the player waits for right now. Steps added to a running request start at once.

## Weights

How the steps of a group share its bar is chosen with `weight_mode`:

| `weight_mode` | Share of each step | When |
|---|---|---|
| `WEIGHT_MODE_COUNT` (default) | its real units among all units: 80 files and 20 custom units give 80 % and 20 % | always, no measuring |
| `WEIGHT_MODE_PROFILE` | its duration in the last run, read from `timing_profile` (a `user://` file written when the group finishes); falls back to the counts while a step has no entry | the bar moves at an even pace from the second run on |
| `WEIGHT_MODE_CUSTOM` | its `weight`, relative to the others (`0.3`/`0.7` is the same as `3`/`7`) | you decide what the player sees |

`weigh_files_by_size = true` lets large files take a larger part of their step. The profile stores the durations by step name, so name the steps of a profiled group. The bar never goes back while a request runs, and `get_ratio()` is `1.0` exactly when it finished.

## Scenes and spawns in slices

`PackedScene.instantiate()` builds every node of a scene in one call, and adding thousands of nodes in a loop does the same: the frame stops until the last node exists, and a loading bar cannot move in between. A `LoadRequest` builds them over several frames instead:

- `add_scene(path, parent = null, name = &"")` loads a scene file like `add_resource()` and then builds its nodes, a few per frame. When the last node is built, the root is added to `parent` (if given) and the step finishes. `get_node()` returns the root.
- `add_spawn(scene, count, parent, setup = Callable(), name = &"")` creates `count` instances of a scene and adds each one to `parent` as soon as it exists. `setup(node, index)` runs before the instance is added, so it can be placed before its `_ready()`.

Both run on the main thread. Each frame builds nodes until the frame budget is used up, then yields to the next frame. The budget is the project setting `application/run/load_request_frame_budget_msec` (default `8` ms; `0` builds one node or instance per frame).

### Building a level

**GDScript**
```gdscript
var request := LoadRequest.new()
var arena := request.add_scene("res://battle/arena.tscn", $World, &"arena")
arena.status_text = "Building the arena"
request.start()
await request.finished
print("Built: ", arena.get_node().name)
```

**C#**
```csharp
var request = new LoadRequest();
LoadRequest arena = request.AddScene("res://battle/arena.tscn", GetNode("World"), "arena");
arena.StatusText = "Building the arena";
request.Start();
await ToSignal(request, LoadRequest.SignalName.Finished);
GD.Print("Built: ", arena.GetNode().Name);
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> request;
request.instantiate();
Ref<LoadRequest> arena = request->add_scene("res://battle/arena.tscn", get_node<Node>("World"), "arena");
arena->set_status_text("Building the arena");
request->connect("finished", callable_mp(this, &Level::_on_arena_built));
request->start();
```

Without a parent the root stays outside the tree, like a node from `instantiate()`: add it yourself (for example with `get_tree().change_scene_to_node(arena.get_node())`) or free it.

### Spawning many nodes

**GDScript**
```gdscript
func _place(node: Node2D, index: int) -> void:
	node.position = Vector2(index % 25, floorf(index / 25.0)) * 16.0


func _deploy() -> void:
	var request := LoadRequest.new()
	var units := request.add_spawn(preload("res://units/soldier.tscn"), 500, $World, _place, &"units")
	units.status_text = "Deploying units"
	request.start()
	await request.finished
```

**C#**
```csharp
private static void Place(Node2D node, int index)
{
    node.Position = new Vector2(index % 25, Mathf.Floor(index / 25.0f)) * 16.0f;
}

private async void Deploy()
{
    var request = new LoadRequest();
    var soldier = GD.Load<PackedScene>("res://units/soldier.tscn");
    LoadRequest units = request.AddSpawn(soldier, 500, GetNode("World"), Callable.From<Node2D, int>(Place), "units");
    units.StatusText = "Deploying units";
    request.Start();
    await ToSignal(request, LoadRequest.SignalName.Finished);
}
```

**C++ (GDExtension)**
```cpp
void Battle::_place(Node2D *p_node, int p_index) {
	p_node->set_position(Vector2(p_index % 25, Math::floor(p_index / 25.0)) * 16.0);
}

void Battle::deploy() {
	Ref<LoadRequest> request;
	request.instantiate();
	Ref<PackedScene> soldier = ResourceLoader::get_singleton()->load("res://units/soldier.tscn");
	Ref<LoadRequest> units = request->add_spawn(soldier, 500, get_node<Node>("World"), callable_mp(this, &Battle::_place), "units");
	units->set_status_text("Deploying units");
	request->start();
}
```

### What is counted

| Step | `get_completed_count()` / `get_total_count()` | Share in `get_ratio()` (`WEIGHT_MODE_COUNT`) |
|---|---|---|
| `add_scene()` | files loaded + nodes built / files + nodes of the scene (the nodes once the file is loaded) | one unit per file, plus one unit for building, filled node by node |
| `add_spawn()` | instances added / `count` | one unit per instance |

A scene's node count is only known once its file is loaded, so building counts as one unit in the bar: the bar never stalls or jumps back when the count arrives. For a bar that matches the real time of each step, use `WEIGHT_MODE_PROFILE` with a `timing_profile`.

## Cancel

**GDScript**
```gdscript
var unused := LoadRequest.new()
unused.add_custom(&"never", 10)
unused.start()
unused.cancel()
print("Canceled: ", unused.get_state() == LoadRequest.STATE_CANCELED)
```

**C#**
```csharp
var unused = new LoadRequest();
unused.AddCustom("never", 10);
unused.Start();
unused.Cancel();
GD.Print("Canceled: ", unused.GetState() == LoadRequest.State.Canceled);
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> unused;
unused.instantiate();
unused->add_custom("never", 10);
unused->start();
unused->cancel();
```

`cancel()` stops reporting. Files already requested finish in the background and are released; a scene that is being built is freed at once; instances already spawned stay in their parent.

## Showing a request: LoadRequestObserver

A bar, a label or a spinner needs no code of its own to follow a request. Add a `LoadRequestObserver` as a child of the node that shows it (or set `target`) and set its `progress`:

- On a `ProgressBar` (any `Range`) it sets `value`; while the current step is `indeterminate`, the bar is too.
- On a `Label` (any node with `text`) it writes `text_format`: `{completed}`, `{total}`, `{percent}` and `{status}`.
- On a `PathFollow2D`/`PathFollow3D` it sets `progress_ratio`; on a `Line2D` it shows the first part of the line.
- On anything else it shows the node while the request runs.

`step` shows one step instead of the whole request (`$ServerBar/LoadRequestObserver.step = &"server"`). The observer reacts to the request's `changed` and `started` signals and costs nothing while nothing loads.

- **Smoothing.** `smoothing` (seconds) lets a bar glide to a new ratio instead of jumping per file; the observer processes only while the bar moves. A lower ratio (a new run) is shown at once. Texts always show the exact counts.
- **No "0 / 0".** While the total is `0`, a format with counts or percent gives an empty text; a format with only `{status}` still shows.
- **Editor preview.** In the editor the target shows `preview_ratio` (default 60 %) and `preview_status_text`, so a screen looks filled while it is designed. The preview is never saved into the scene.
- **Transition screens.** With `source = SOURCE_RUNNING_TRANSITION` the observer takes the request of the running `TransitionScreen` (or of the screen it belongs to).
- **3D and XR.** A `ProgressBar` in a `SubViewport`, or your own drawing connected to `updated`.

## Loading cases

The five common loading screens, each with its user code. The test project runs them in this order in `Example`; `Test` checks them as a whole.

### Boot

Preload the assets the menu needs and build the menu, then show it:

![A loading screen: a bar at 60 % and the label "Loading assets (60 %)", both driven by a LoadRequestObserver](images/Load-Requests/loading-screen.png)

**GDScript**
```gdscript
# Splash screen script, or the _ready() of the main scene.
var boot := LoadRequest.new()
var assets := boot.add_manifest(preload("res://boot.manifest.tres"), &"assets")
assets.status_text = "Loading assets"
var menu_step := boot.add_scene("res://menus/main_menu.tscn", null, &"menu")
menu_step.status_text = "Building the menu"
$ProgressBar/LoadRequestObserver.progress = boot
$Label/LoadRequestObserver.progress = boot
boot.start()
await boot.finished
var menu := boot.get_step(&"menu").get_node()
get_tree().change_scene_to_node(menu)
```

**C#**
```csharp
var boot = new LoadRequest();
LoadRequest assets = boot.AddManifest(GD.Load<FilesManifest>("res://boot.manifest.tres"), "assets");
assets.StatusText = "Loading assets";
LoadRequest menuStep = boot.AddScene("res://menus/main_menu.tscn", null, "menu");
menuStep.StatusText = "Building the menu";
GetNode<LoadRequestObserver>("ProgressBar/LoadRequestObserver").Progress = boot;
GetNode<LoadRequestObserver>("Label/LoadRequestObserver").Progress = boot;
boot.Start();
await ToSignal(boot, LoadRequest.SignalName.Finished);
Node menu = boot.GetStep("menu").GetNode();
GetTree().ChangeSceneToNode(menu);
```

**C++ (GDExtension)**
```cpp
// boot is a Ref<LoadRequest> member of the splash screen.
boot.instantiate();
Ref<LoadRequest> assets = boot->add_manifest(ResourceLoader::get_singleton()->load("res://boot.manifest.tres"), "assets");
assets->set_status_text("Loading assets");
Ref<LoadRequest> menu_step = boot->add_scene("res://menus/main_menu.tscn", nullptr, "menu");
menu_step->set_status_text("Building the menu");
get_node<LoadRequestObserver>("ProgressBar/LoadRequestObserver")->set_progress(boot);
get_node<LoadRequestObserver>("Label/LoadRequestObserver")->set_progress(boot);
boot->connect("finished", callable_mp(this, &Splash::_on_boot_finished));
boot->start();

void Splash::_on_boot_finished() {
	get_tree()->change_scene_to_node(boot->get_step("menu")->get_node());
}
```

The bar fills with the files of the manifest and the menu scene (with its dependencies), then with the menu's nodes while it is built. The menu is built outside the tree, so `change_scene_to_node()` takes it without loading again.

### Level change

A loading screen covers the old level, loads the new one behind it and fades out over it. Its bar and label are observers with `SOURCE_RUNNING_TRANSITION`; **Project > Tools > Create Loading Screen Scene...** saves such a screen (see [Scene Transitions](Scene-Transitions)).

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/forest.tscn", preload("res://ui/loading_screen.tscn"))
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/forest.tscn", GD.Load<PackedScene>("res://ui/loading_screen.tscn"));
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> screen = ResourceLoader::get_singleton()->load("res://ui/loading_screen.tscn");
get_tree()->change_scene_with_transition("res://levels/forest.tscn", screen);
```

The screen's request is `get_load_progress()`. Add a step of your own before the screen starts, and the scene changes only when it is done too, for example when the server answered:

**GDScript**
```gdscript
var screen: TransitionScreen = preload("res://ui/loading_screen.tscn").instantiate()
screen.next_scene = "res://levels/forest.tscn"
var server_step := screen.get_load_progress().add_custom(&"server")
server_step.status_text = "Connecting"
get_tree().root.add_child(screen)
await server_step.started
await _game_server.joined
server_step.complete_unit()
await screen.finished
```

**C#**
```csharp
var screen = GD.Load<PackedScene>("res://ui/loading_screen.tscn").Instantiate<TransitionScreen>();
screen.NextScene = "res://levels/forest.tscn";
LoadRequest serverStep = screen.GetLoadProgress().AddCustom("server");
serverStep.StatusText = "Connecting";
GetTree().Root.AddChild(screen);
await ToSignal(serverStep, LoadRequest.SignalName.Started);
await ToSignal(_gameServer, "joined");
serverStep.CompleteUnit();
await ToSignal(screen, TransitionScreen.SignalName.Finished);
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> screen_scene = ResourceLoader::get_singleton()->load("res://ui/loading_screen.tscn");
TransitionScreen *screen = Object::cast_to<TransitionScreen>(screen_scene->instantiate());
screen->set_next_scene("res://levels/forest.tscn");
// server_step is a Ref<LoadRequest> member.
server_step = screen->get_load_progress()->add_custom("server");
server_step->set_status_text("Connecting");
get_tree()->get_root()->add_child(screen);
// When the server answered:
server_step->complete_unit();
```

A script on the screen itself can do the same in its `_ready()` (`get_load_progress().add_custom(&"server")`). The test project waits a timer instead of a server.

### Background streaming

An open world loads chunks while the game runs. No screen, nothing blocks; a small indicator in a corner is visible while a chunk loads:

![A corner indicator: an animated bar and "Loading world" in the top-right corner while chunks stream in](images/Load-Requests/corner-indicator.png)

**GDScript**
```gdscript
# HUD/Corner (Control)
#   ProgressBar                  (indeterminate = true)
#   LoadRequestObserver
var streaming := LoadRequest.new()      # lives as long as the world


func _ready() -> void:
	streaming.keep_finished_steps = false
	$HUD/Corner/LoadRequestObserver.progress = streaming


func _on_chunk_needed(coord: Vector2i) -> void:
	var step_name := StringName("chunk_%d_%d" % [coord.x, coord.y])
	streaming.add_scene("res://world/chunk_%d_%d.tscn" % [coord.x, coord.y], $Chunks, step_name)
	streaming.start()
```

**C#**
```csharp
private readonly LoadRequest _streaming = new();

public override void _Ready()
{
    _streaming.KeepFinishedSteps = false;
    GetNode<LoadRequestObserver>("HUD/Corner/LoadRequestObserver").Progress = _streaming;
}

private void OnChunkNeeded(Vector2I coord)
{
    _streaming.AddScene($"res://world/chunk_{coord.X}_{coord.Y}.tscn", GetNode("Chunks"), $"chunk_{coord.X}_{coord.Y}");
    _streaming.Start();
}
```

**C++ (GDExtension)**
```cpp
void World::_ready() {
	streaming.instantiate();
	streaming->set_keep_finished_steps(false);
	get_node<LoadRequestObserver>("HUD/Corner/LoadRequestObserver")->set_progress(streaming);
}

void World::_on_chunk_needed(const Vector2i &p_coord) {
	String path = vformat("res://world/chunk_%d_%d.tscn", p_coord.x, p_coord.y);
	streaming->add_scene(path, get_node<Node>("Chunks"), vformat("chunk_%d_%d", p_coord.x, p_coord.y));
	streaming->start();
}
```

The observer on the `Control` has no ratio or text to show, so it shows the corner while the request runs: it hides on `finished` and shows again on the next `started`. Finished chunks leave the request (`keep_finished_steps = false`), their counts stay. The `ProgressBar` inside is `indeterminate`, so it animates with no code.

### Combined

A battle loads its assets, builds the arena, spawns 5000 soldiers and runs a step of your own. With a timing profile, the bar of the second and later runs follows the real time of each step:

**GDScript**
```gdscript
var battle := LoadRequest.new()
battle.timing_profile = "user://loading/battle.timing"
battle.weight_mode = LoadRequest.WEIGHT_MODE_PROFILE
battle.add_preloads(preload("res://battle/battle.preloads.tres"), &"assets")
var arena := battle.add_scene("res://battle/arena.tscn", $World, &"arena")
var soldiers := battle.add_spawn(preload("res://units/soldier.tscn"), 5000, $World/Units, _place, &"soldiers")
soldiers.status_text = "Deploying units"
var navigation := battle.add_custom(&"navigation")
navigation.status_text = "Generating navigation"
arena.finished.connect(navigation.complete_unit)
$LoadingUI/ProgressBar/LoadRequestObserver.progress = battle
battle.start()
await battle.finished
```

**C#**
```csharp
var battle = new LoadRequest();
battle.TimingProfile = "user://loading/battle.timing";
battle.WeightMode = LoadRequest.WeightModeEnum.Profile;
battle.AddPreloads(GD.Load<Preloads>("res://battle/battle.preloads.tres"), "assets");
LoadRequest arena = battle.AddScene("res://battle/arena.tscn", GetNode("World"), "arena");
var soldier = GD.Load<PackedScene>("res://units/soldier.tscn");
LoadRequest soldiers = battle.AddSpawn(soldier, 5000, GetNode("World/Units"), Callable.From<Node2D, int>(Place), "soldiers");
soldiers.StatusText = "Deploying units";
LoadRequest navigation = battle.AddCustom("navigation");
navigation.StatusText = "Generating navigation";
arena.Finished += () => navigation.CompleteUnit();
GetNode<LoadRequestObserver>("LoadingUI/ProgressBar/LoadRequestObserver").Progress = battle;
battle.Start();
await ToSignal(battle, LoadRequest.SignalName.Finished);
```

**C++ (GDExtension)**
```cpp
Ref<LoadRequest> battle;
battle.instantiate();
battle->set_timing_profile("user://loading/battle.timing");
battle->set_weight_mode(LoadRequest::WEIGHT_MODE_PROFILE);
battle->add_preloads(ResourceLoader::get_singleton()->load("res://battle/battle.preloads.tres"), "assets");
Ref<LoadRequest> arena = battle->add_scene("res://battle/arena.tscn", get_node<Node>("World"), "arena");
Ref<PackedScene> soldier = ResourceLoader::get_singleton()->load("res://units/soldier.tscn");
Ref<LoadRequest> soldiers = battle->add_spawn(soldier, 5000, get_node<Node>("World/Units"), callable_mp(this, &Battle::_place), "soldiers");
soldiers->set_status_text("Deploying units");
Ref<LoadRequest> navigation = battle->add_custom("navigation");
navigation->set_status_text("Generating navigation");
arena->connect("finished", callable_mp(navigation.ptr(), &LoadRequest::complete_unit).bind(1));
get_node<LoadRequestObserver>("LoadingUI/ProgressBar/LoadRequestObserver")->set_progress(battle);
battle->start();
```

The events: a file finished (assets, arena), a slice of the arena built, a slice of soldiers added (one unit per soldier), the custom step completed. In a game the custom step is your own work, for example baking navigation once the arena exists: call `navigation.complete_unit()` from its callback. The first run has no profile and weights the steps by their counts; when it finishes it saves the duration of each named step, and the next run uses them.

### Web

The same code as above; nothing changes for the game. Underneath, the default Web export has no worker threads, so a request loads one file per frame on the main thread:

**GDScript**
```gdscript
print("Threads: ", OS.has_feature("threads"))
```

**C#**
```csharp
GD.Print("Threads: ", OS.HasFeature("threads"));
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print("Threads: ", OS::get_singleton()->has_feature("threads"));
```

- The load steps inside a file arrive in the same frame as the file, so the bar moves **per file**, not per load step. `smoothing` on the observer evens it out.
- Building scenes and spawning slice exactly as on desktop.
- A single big file is one frame hitch, as with `load()`. Keep single files small, or split big scenes.
- The timing profile is saved in `user://` (IndexedDB) like on every other platform.

## Good to know

- **Main thread.** Add steps, call `start()` and `cancel()` and set properties on the main thread. `complete_unit()` may be called from any thread.
- **One frame for `_ready()`.** `add_scene()` adds the built root with one `add_child()`, so `_enter_tree()` and `_ready()` of all its nodes run in that frame. This step gets a frame of its own, so it does not stack on a full slice. For many nodes, `add_spawn()` adds them one by one.
- **Sub-scenes are one node.** An instanced sub-scene, a placeholder and an inherited base scene are built whole, as one node of the scene.
- **Same result as `instantiate()`.** Both run the same code inside the engine: properties, groups, signal connections, node path properties and local-to-scene resources are set up the same way.
- **Errors.** A scene step fails with `ERR_INVALID_DATA` if the file is not a scene, with `ERR_CANT_CREATE` if it cannot be built and with `ERR_DOES_NOT_EXIST` if the parent was freed meanwhile. A failed step fails its group (`failed` once); the other steps keep loading.
- **Signals and lambdas.** A lambda connected to a request's own signal that captures the request keeps it alive; capture the node that shows it, or connect a method.

## Platforms

| Platform | Behavior |
|---|---|
| Windows, Linux, macOS, Android, iOS | Files load on the worker pool; events per file and per load step inside a text or binary file. Scenes and spawns build in slices on the main thread. |
| Web (threads) | Same as desktop. |
| Web (no threads, default export) | One file per frame on the main thread; the bar moves per file. Scenes and spawns build in slices as on desktop. A single large file is one blocking frame. Timing profile in `user://` (IndexedDB). |

## Further

- Classes: [LoadRequest](Class-LoadRequest), [LoadRequestObserver](Class-LoadRequestObserver), [TransitionScreen](Class-TransitionScreen), [LoadingScreen](Class-LoadingScreen), [SplashScreen](Class-SplashScreen), [FilesManifest](Class-FilesManifest), [Preloads](Class-Preloads), [ResourceLoader](Class-ResourceLoader)
- Guides: [Scene Transitions](Scene-Transitions), [File Manifests](File-Manifests), [Resource Database](Resource-Database)

Issues: #467, #488, #489, #490, #491, #492

## Measurements

### Scenes and spawns in slices (#489)

Windows 11, RTX 3080, editor build (`target=editor`), headless, budget `application/run/load_request_frame_budget_msec` = 8. Data set: a generated scene of 5001 `Node3D` nodes (root, 50 groups of 99 leaves, a position and a group per leaf) as `.tscn` and `.scn`; spawn: 5000 instances of a one-node scene. Work time per frame (from `process_frame` to the end of the frame's `_process()`), file loading measured apart; three runs each. Script: `res://measure/measure_scene_slicing.gd` in `unit-test-projects/load-requests` of the test project (`godot --headless --path unit-test-projects/load-requests -s res://measure/measure_scene_slicing.gd`).

| Case | Load (ms) | Worst frame (ms) | Work total (ms) | Frames |
|---|---|---|---|---|
| `instantiate()` + `add_child()`, `.tscn` | 68–77 | 19.6–23.1 | 19.6–23.1 | 1 |
| `add_scene()`, `.tscn` | 68–77 | 12.5–13.7 | 21.8–22.6 | 4–5 |
| `instantiate()` + `add_child()`, `.scn` | 3.6–4.8 | 17.9–22.4 | 17.9–22.4 | 1 |
| `add_scene()`, `.scn` | 3.6–4.8 | 10.2–13.4 | 16.1–20.1 | 3 |
| 5000 × `instantiate()` + `add_child()` | – | 9.9–12.3 | 9.9–12.3 | 1 |
| `add_spawn()` 5000 | – | 8.1–8.2 | 9.0–10.9 | 3 |

Run again on 2026-11-29 with the merged build (#488 to #491; editor build `target=editor`, mono, Godot 4.8 rc1), same machine, script and settings, three runs each:

| Case | Load (ms) | Worst frame (ms) | Work total (ms) | Frames |
|---|---|---|---|---|
| `instantiate()` + `add_child()`, `.tscn` | 75.1–81.8 | 21.0–24.5 | 21.0–24.5 | 1 |
| `add_scene()`, `.tscn` | 75.1–81.8 | 11.2–16.7 | 20.8–35.8 | 4–7 |
| `instantiate()` + `add_child()`, `.scn` | 3.1–4.2 | 17.0–18.8 | 17.0–18.8 | 1 |
| `add_scene()`, `.scn` | 3.1–4.2 | 11.4–13.5 | 19.5–22.6 | 4–5 |
| 5000 × `instantiate()` + `add_child()` | – | 11.4–12.3 | 11.4–12.3 | 1 |
| `add_spawn()` 5000 | – | 8.1 | 10.6–11.9 | 3 |

The first `add_scene()` run of the `.tscn` (35.8 ms in total over 7 frames) is the cold run. The other runs fall within the #489 ranges.

Sliced building costs the same total work as building at once, and its worst frame is about 40 % lower. The rest above the budget is the last step, which adds the built root to the tree (`_enter_tree()`/`_ready()` of all nodes at once).

### Requests (#488)

Not measured yet; these need release templates (`target=template_release`):

- Cost of the hooks for normal loads (no request running): `ResourceLoader.load()` of 2000 small `.tres`, before and after.
- Main-thread time of `start()`: a manifest of 2000 files; a scene with 200 external dependencies.
- Signal coalescing and flush cost: 2000 files finishing within one frame, 10 load steps each.
- Web (no threads) frame time: 200 small files.

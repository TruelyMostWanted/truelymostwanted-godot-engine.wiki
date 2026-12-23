# Tween Transitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

A tween can run a whole transition as one of its steps: the picture goes dark, the next scene loads, the picture comes back, and then the next step starts. This page does it for a player who leaves a house and for stairs inside of it. Every name is explained in [[Class-Tween]] and [[Class-TransitionScreenTweener]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Leave the house](#1-leave-the-house)<br>
&emsp;4.2\. [2. Use your own screen](#2-use-your-own-screen)<br>
&emsp;4.3\. [3. Take the stairs without a new scene](#3-take-the-stairs-without-a-new-scene)<br>
&emsp;4.4\. [4. Respect reduced motion](#4-respect-reduced-motion)<br>
&emsp;4.5\. [5. Start it from the pause menu](#5-start-it-from-the-pause-menu)<br>
&emsp;4.6\. [6. Say when the door is stuck](#6-say-when-the-door-is-stuck)<br>
&emsp;4.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.8\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| Only change the scene behind a screen | `change_scene_with_transition()`, see [Scene Transitions](Scene-Transitions) |
| Steps before and after the transition, such as a door that opens | `tween_transition_screen()` in a tween |
| Move the player in the same scene, without showing the jump | `tween_transition_screen()` with a covered callback |
| A fade of one node, such as a window | `tween_property()` with `modulate` |

## Where you see it

The tween waits while the garden loads. The door opens before it, the name of the place appears after it.

![The player leaves the house: wipe to black, loading bar, the garden appears](images/Tween-Transitions/game-leave-house.png)

The script editor completes the name:

![Script editor with completion and help of tween_transition_screen](images/Tween-Transitions/script-editor.png)

## Data model and files

- Nothing is saved. A transition lives only while it runs.
- The example needs:
  - `house.tscn` with `Door` (Area2D, `door.gd`), `Stairs` (Area2D, `stairs.gd`), `Player`, `Camera` (Camera2D) and `Upstairs` (Marker2D)
  - `garden.tscn`, the next scene
  - `ui/wipe.tscn`, a screen of your own
  - `PlaceName`, an autoload that shows the name of a place. In C#, its script sets a static property `Instance` in `_Ready()`, and the examples use that

## Use it

### 1. Leave the house

1. Create the tween with `get_tree().create_tween()`. The garden replaces the house, and a tween of the door would end with it.
2. Add the transition with the path of the garden.
3. Add what comes after it. It may only use things that still exist then, such as an autoload.

**GDScript**
```gdscript
extends Area2D

func leave_house() -> void:
	var tween := get_tree().create_tween()
	tween.tween_property($Wing, "rotation", PI / 2, 0.4)
	tween.tween_transition_screen("res://garden.tscn")
	tween.tween_callback(PlaceName.show_name.bind("Garden"))
```

**C#**
```csharp
using Godot;

public partial class Door : Area2D
{
    public void LeaveHouse()
    {
        Tween tween = GetTree().CreateTween();
        tween.TweenProperty(@object: GetNode(path: "Wing"), property: "rotation", finalVal: Mathf.Pi / 2, duration: 0.4);
        tween.TweenTransitionScreen(path: "res://garden.tscn");
        tween.TweenCallback(callback: Callable.From(action: () => PlaceName.Instance.ShowName(place: "Garden")));
    }
}
```

**C++ (GDExtension)**
```cpp
void Door::leave_house() {
	Ref<Tween> tween = get_tree()->create_tween();
	tween->tween_property(get_node<Node>("Wing"), "rotation", Math::deg_to_rad(90.0), 0.4);
	tween->call("tween_transition_screen", "res://garden.tscn");
	Node *place_name = get_node<Node>("/root/PlaceName");
	tween->tween_callback(Callable(place_name, "show_name").bind("Garden"));
}
```

Without a screen of your own, the picture fades to black. The player cannot walk until the garden starts to appear.

### 2. Use your own screen

Pass the screen as the second value. How to build one with a logo, a bar or an animation is on the page [Scene Transitions](Scene-Transitions#designing-a-loading-screen). The durations belong to the screen.

**GDScript**
```gdscript
const WIPE: PackedScene = preload("res://ui/wipe.tscn")

func leave_house() -> void:
	var tween := get_tree().create_tween()
	tween.tween_transition_screen("res://garden.tscn", WIPE)
	tween.tween_callback(PlaceName.show_name.bind("Garden"))
```

**C#**
```csharp
private readonly PackedScene _wipe = GD.Load<PackedScene>(path: "res://ui/wipe.tscn");

public void LeaveHouse()
{
    Tween tween = GetTree().CreateTween();
    tween.TweenTransitionScreen(path: "res://garden.tscn", transitionScene: _wipe);
    tween.TweenCallback(callback: Callable.From(action: () => PlaceName.Instance.ShowName(place: "Garden")));
}
```

**C++ (GDExtension)**
```cpp
Ref<PackedScene> wipe = ResourceLoader::get_singleton()->load("res://ui/wipe.tscn");
Ref<Tween> tween = get_tree()->create_tween();
tween->call("tween_transition_screen", "res://garden.tscn", wipe);
```

### 3. Take the stairs without a new scene

Leave the path out and set a covered callback. It runs once, when nothing can be seen.

![The stairs: the house, the fade to black, the upper floor](images/Tween-Transitions/game-stairs.png)

**GDScript**
```gdscript
extends Area2D

@export var player: Node2D
@export var upstairs: Marker2D
@export var camera: Camera2D

func climb() -> void:
	var tween := create_tween()
	tween.tween_transition_screen().set_covered_callback(move_player)

func move_player() -> void:
	player.global_position = upstairs.global_position
	player.reset_physics_interpolation()
	camera.reset_smoothing()
```

**C#**
```csharp
using Godot;

public partial class Stairs : Area2D
{
    [Export] public Node2D Player { get; set; }
    [Export] public Marker2D Upstairs { get; set; }
    [Export] public Camera2D Camera { get; set; }

    public void Climb()
    {
        Tween tween = CreateTween();
        tween.TweenTransitionScreen().SetCoveredCallback(callback: Callable.From(action: MovePlayer));
    }

    private void MovePlayer()
    {
        Player.GlobalPosition = Upstairs.GlobalPosition;
        Player.ResetPhysicsInterpolation();
        Camera.ResetSmoothing();
    }
}
```

**C++ (GDExtension)**
```cpp
void Stairs::climb() {
	Ref<Tween> tween = create_tween();
	Ref<RefCounted> step = tween->call("tween_transition_screen");
	step->call("set_covered_callback", callable_mp(this, &Stairs::move_player));
}

void Stairs::move_player() {
	player->set_global_position(upstairs->get_global_position());
	player->reset_physics_interpolation();
	camera->reset_smoothing();
}
```

The last two lines matter if your camera moves smoothly or physics interpolation is on. Without them, the camera still slides upstairs while the picture comes back.

Here `create_tween()` is right, because the stairs stay. The callback also works together with a path, for example to save the game before the house is left.

### 4. Respect reduced motion

Some players get sick from moving pictures. Give them the plain fade instead of the wipe.

![The same moment as a wipe and as a fade](images/Tween-Transitions/game-less-motion.png)

**GDScript**
```gdscript
var screen: PackedScene = null if AccessibilitySettingsServer.is_reducing_motion() else WIPE
tween.tween_transition_screen("res://garden.tscn", screen)
```

**C#**
```csharp
PackedScene screen = AccessibilitySettingsServer.IsReducingMotion() ? null : _wipe;
tween.TweenTransitionScreen(path: "res://garden.tscn", transitionScene: screen);
```

**C++ (GDExtension)**
```cpp
Object *accessibility = Engine::get_singleton()->get_singleton("AccessibilitySettingsServer");
bool reduced = accessibility->call("is_reducing_motion");
tween->call("tween_transition_screen", "res://garden.tscn", reduced ? Ref<PackedScene>() : wipe);
```

### 5. Start it from the pause menu

A tween stops while the game is paused. Let this one run, and end the pause while the picture is dark. If the title cannot be loaded, the covered callback is not called, so the last line ends the pause in that case too.

**GDScript**
```gdscript
func quit_to_title() -> void:
	var tween := get_tree().create_tween()
	tween.set_pause_mode(Tween.TWEEN_PAUSE_PROCESS)
	tween.tween_transition_screen("res://title.tscn").set_covered_callback(end_pause)
	tween.tween_callback(end_pause)

func end_pause() -> void:
	get_tree().paused = false
```

**C#**
```csharp
public void QuitToTitle()
{
    Tween tween = GetTree().CreateTween();
    tween.SetPauseMode(mode: Tween.TweenPauseMode.Process);
    tween.TweenTransitionScreen(path: "res://title.tscn").SetCoveredCallback(callback: Callable.From(action: EndPause));
    tween.TweenCallback(callback: Callable.From(action: EndPause));
}

private void EndPause()
{
    GetTree().Paused = false;
}
```

**C++ (GDExtension)**
```cpp
void PauseMenu::quit_to_title() {
	Ref<Tween> tween = get_tree()->create_tween();
	tween->set_pause_mode(Tween::TWEEN_PAUSE_PROCESS);
	Ref<RefCounted> step = tween->call("tween_transition_screen", "res://title.tscn");
	step->call("set_covered_callback", callable_mp(this, &PauseMenu::end_pause));
	tween->tween_callback(callable_mp(this, &PauseMenu::end_pause));
}

void PauseMenu::end_pause() {
	get_tree()->set_pause(false);
}
```

A transition that has started runs on, also if the game is paused or the tween is killed in the meantime. The screen never stays black.

### 6. Say when the door is stuck

If the garden cannot be loaded, the house stays and the picture comes back. The tween goes on, so ask the step first.

**GDScript**
```gdscript
var tween := get_tree().create_tween()
var step := tween.tween_transition_screen("res://garden.tscn")
tween.tween_callback(func() -> void:
	PlaceName.show_name("Garden" if step.get_error() == OK else "The door is stuck."))
```

**C#**
```csharp
Tween tween = GetTree().CreateTween();
TransitionScreenTweener step = tween.TweenTransitionScreen(path: "res://garden.tscn");
tween.TweenCallback(callback: Callable.From(action: () =>
    PlaceName.Instance.ShowName(place: step.GetError() == Error.Ok ? "Garden" : "The door is stuck.")));
```

**C++ (GDExtension)**
```cpp
// step is a member of Travel. It emits "finished" in both cases.
step = tween->call("tween_transition_screen", "res://garden.tscn");
step->connect("finished", callable_mp(this, &Travel::on_transition_finished));

void Travel::on_transition_finished() {
	bool arrived = int(step->call("get_error")) == OK;
	place_name->call("show_name", arrived ? "Garden" : "The door is stuck.");
}
```

### When something goes wrong

![Errors tab with the two warnings and three errors](images/Tween-Transitions/debugger.png)

| What you see | Why |
|---|---|
| The name of the place never appears | The tween belongs to a node of the house. Create it with `get_tree().create_tween()`. |
| "Nothing happens behind the transition screen." | There is no path and no covered callback. |
| "A scene transition is already running." | The player used the door twice. The first transition runs on. |
| The camera slides while the picture comes back | Call `reset_smoothing()` of the camera in the covered callback. |
| Nothing moves | `Engine.time_scale` is `0.0`, or the game was paused before the step started. |
| The tween waits forever | Your screen has `auto_finish` off and waits for `finish()`. |

### C++ (GDExtension)

The C++ examples use `call()` and `connect()` for the new step. godot-cpp knows `tween_transition_screen()` and `TransitionScreenTweener` by name only if you regenerate `extension_api.json` with this engine. In step 6, `step` is a `Ref<RefCounted>` and `Travel` an autoload, so both are still there after the scene change.

## Example

In GDScript and C#: [`minimal-test-projects/tween-transitions`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tween-transitions)

The house from above: the door leads to the garden, the stairs to the upper floor, and a switch turns on reduced motion.

## Further

- Screens, loading bars and the boot splash: [Scene Transitions](Scene-Transitions).
- Less motion and other settings of the player: [Accessibility Settings](Accessibility-Settings).
- Works on Windows, Linux, macOS, Android, iOS and the web. Without threads, the next scene starts to load when the screen is dark.
- Only one transition runs at a time.
- Issue: [#963](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)

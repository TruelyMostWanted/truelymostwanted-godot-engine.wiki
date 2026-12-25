# Environment Transition Areas

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

Your player walks from a dark, foggy field into a city: the fog gets thin, the light warm and the sky blue, softly, within 3 seconds. On the way out the field comes back over 8. An environment transition area does that for a whole place. You lay one area over the city, choose the look that comes when somebody walks in or out, and write no script. This page builds the city, then a forest beside it and a tavern inside it. Every name is explained in [[Class-EnvironmentTransitionArea3D]], [[Class-EnvironmentTransitionArea2D]], [[Class-EnvironmentTransition]] and [[Class-WorldEnvironment]]. The same area for music is [[Stream-Transition-Areas]].

<!-- toc -->
**Contents**

1\. [The looks](#the-looks)<br>
2\. [The area](#the-area)<br>
3\. [On Enter](#on-enter)<br>
4\. [The transition](#the-transition)<br>
5\. [On Exit](#on-exit)<br>
6\. [What changes, and how](#what-changes-and-how)<br>
&emsp;6.1\. [The sky](#the-sky)<br>
7\. [Required Bodies](#required-bodies)<br>
8\. [Several places](#several-places)<br>
&emsp;8.1\. [Places side by side](#places-side-by-side)<br>
&emsp;8.2\. [Open land and a neighbour](#open-land-and-a-neighbour)<br>
&emsp;8.3\. [A place inside a place](#a-place-inside-a-place)<br>
&emsp;8.4\. [The same look in two places](#the-same-look-in-two-places)<br>
9\. [In 2D](#in-2d)<br>
10\. [In a script](#in-a-script)<br>
&emsp;10.1\. [Without an area](#without-an-area)<br>
&emsp;10.2\. [After a load or a teleport](#after-a-load-or-a-teleport)<br>
&emsp;10.3\. [A second look for a place](#a-second-look-for-a-place)<br>
&emsp;10.4\. [One change after another](#one-change-after-another)<br>
11\. [When it starts, and when not](#when-it-starts-and-when-not)<br>
12\. [When something goes wrong](#when-something-goes-wrong)<br>
13\. [Further](#further)
<!-- /toc -->

## The looks

A look is an `Environment`, the resource of Godot that holds fog, light, sky and effects. This page uses two files in `res://looks/`:

- `field.tres`: **Fog > Density** 0.08, **Ambient Light > Energy** 0.2, a grey sky.
- `city.tres`: **Fog > Density** 0.01, **Ambient Light > Energy** 1.0, a blue sky.

To make one, right-click a folder in the FileSystem dock, choose **Create New > Resource...** and pick **Environment**. The scene of this page is `City`. Its `WorldEnvironment` shows `field.tres` at the start.

> [!NOTE]
> Your files are never changed. While the look changes, the game shows a private copy, and at the end your file again.

> [!TIP]
> A scene without a `WorldEnvironment` works too: the area adds one. The change then starts at the look the scene showed, the default environment of the project (`rendering/environment/defaults/default_environment`), with no jump. The added one stays when the area or its level is removed, and goes with the scene.

## The area

The area is an `Area3D` with two events, in a 2D game an `Area2D`. What differs in 2D stands in [In 2D](#in-2d).

1. Select `City`, press **Add Child Node** and search for **EnvironmentTransitionArea3D**. Name it `CityArea`.
2. Give it a shape over the whole city, not only over its gate. Add a **CollisionPolygon3D** below it and click the outline point by point. A **CollisionShape3D** with one box is the simplest.
3. Under **Collision > Mask** choose the layer of your player character. Then an enemy or a crate does not change the look. Only a `CharacterBody3D` and a `RigidBody3D` count. Floors and houses built as static bodies, grid maps and other areas never do.

![Sketch of the 3D view: the area is a volume over the whole city, the body walks in on the road](images/Environment-Transition-Areas/view-3d.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/view-3d.png -->

The legend in the picture names its numbers.

> [!NOTE]
> The edge of the shape is the border of the look. Put it where the player should see the change, a few steps before the gate. Several shapes in one area are one place: walking or jumping from one shape into the next starts nothing.

> [!TIP]
> A `CollisionPolygon3D` grows along its Z axis. Turn the node by 90 degrees, then **Depth** is the height of the place.

> [!WARNING]
> Take solid shapes. A hollow shape does not find a body in the middle, so the place counts as empty while somebody stands in it. The editor warns you, see [When something goes wrong](#when-something-goes-wrong).

## On Enter

**On Enter** says which look comes when somebody walks in. Select `CityArea`: **On Enter** and **On Exit** are open in the Inspector, each with the fields **Environment** and **Transition**.

![Sketch of the Inspector of a new area in four steps: four empty fields, the menu of Environment, a new transition opened in place, the finished event](images/Environment-Transition-Areas/inspector-new-node.png)

1. A new node has four empty fields. The warning sign in the Scene dock says that no Environment is set.
2. Click **Environment** under **On Enter**, choose **Load...** and pick `city.tres`. A drag from the FileSystem dock works too. The sign goes.
3. Click **Transition** and choose **New EnvironmentTransition**. Click it once more: it opens below its field. Set **Duration** to 3.
4. Done. **On Exit** may stay empty, that is no mistake.

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-new-node.png -->

That is a working gate. Start the game and walk in: 3 seconds later the look is the city, sky included.

**Transition** may stay empty. Then the look changes evenly within 1 second.

> [!NOTE]
> The change runs over time, not with the position of the player. Once it has started, your player may stand still.

## The transition

An `EnvironmentTransition` says how long a change takes and with which curve. It knows neither of the two looks, so one file can serve many areas.

![Sketch of the Inspector of an EnvironmentTransition with Duration, Curve and Ease, the two lists, and the same resource opened below the field of the area](images/Environment-Transition-Areas/inspector-transition-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-transition-v2.png -->

The legend in the picture names its numbers. The tags beside the fields name their types. They are not a part of the editor.

- **Duration:** the seconds from the old look to the new one, 1 at the start. With 0 it is a cut: the new look shows in the same frame.
- **Curve:** how the change moves, one of the 12 curves of a `Tween`. **Linear** is even: half of the time is half of the way.
- **Ease:** where the curve is slow, at the start, at the end or both. With **Linear** it changes nothing.

With **Quad** and **In** the change starts slowly: after half of the time it has gone a quarter of the way.

To use a transition in several areas, save it as a file: open the menu of the field and choose **Save As...**. This page uses `in_3s.tres` with **Duration** 3 and `out_8s.tres` with 8.

> [!NOTE]
> **Elastic**, **Back** and **Spring** swing past the start and the end on a `Tween`. Here no value goes past one of the two looks. So these three look like a change that starts late or stops early.

> [!TIP]
> The three values are read when a change starts. If you edit the file while the look changes, the edit counts from the next change on.

## On Exit

**On Exit** has the same two fields, for walking out. Drag `field.tres` into **Environment** and `out_8s.tres` into **Transition**.

![Sketch of the Scene dock and the Inspector of CityArea: On Enter with city.tres and in_3s.tres, On Exit with field.tres and out_8s.tres, below them the group Trigger](images/Environment-Transition-Areas/inspector-filled-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-filled-v2.png -->

The legend in the picture names its numbers.

Walk out: the field look comes back over 8 seconds.

- **Nothing is remembered.** The area does not know which look was there before. What should come back stands in **On Exit**, as `field.tres` here.
- **No Environment, no change.** With an empty **On Exit** the city look stays outside, also when a transition is set. That is no mistake: the next place may name its own look.
- **Turning around is safe.** Walk out 1.5 seconds after you walked in: the way back starts at the look of that moment, with no jump, and takes its 8 seconds. In and out ten times in a second: only one change runs at a time, and the last event counts.

## What changes, and how

A change takes every value of the look from the old file to the new one.

![Sketch of the game before, half way and after the change into the city, with fog density, light energy, sky and tonemapper below each frame](images/Environment-Transition-Areas/look-before-half-after-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/look-before-half-after-v2.png -->

The legend in the picture names its numbers.

- **Numbers and colors mix.** After 1.5 of the 3 seconds the fog density is 0.045 and the light energy 0.6.
- **Lists and on/off values switch once**, at half of the time: the tonemapper, the fog mode, reflections, the color correction. They are always one of the two.
- **An effect that goes off gets weaker first.** If the city has no fog, the fog stays on while its density falls to 0, and goes off at the end. An effect that comes is on at once with a strength of 0. This holds for fog, volumetric fog, glow, SSAO and SSIL. Adjustments move to their neutral values, and a glow map stays as long as it has a strength.
- **SDFGI and glow in the blend mode Replace switch once**, at half of the time. Neither has a strength that means off. SDFGI is rebuilt once: its cascades, cell size, Y scale and occlusion switch at the same moment.
- **A `FogVolume` does not fade.** It has its own density, so it appears or vanishes at once when volumetric fog goes on or off.
- **A look that a script edits during a change**, for example a time of day: the look that comes is followed, from the next frame. The look that goes stands still: an edit of its file moves nothing until that look is the target again, for example when the player turns around, or is set by hand. Only an edit of its sky material shows at once.

> [!NOTE]
> An effect that the player switched off for the whole game stays off during and after a change, see [[Render-Effect-Settings]]. A renderer that lacks an effect ignores its values, with no error.

### The sky

The sky fades too, in Forward+, Mobile, Compatibility and in the web export.

- **Two skies** are mixed in the background and in the light that comes from the sky. So the light on the houses follows.
- **A plain background color** fades to a sky like a sky of one color.
- **The backgrounds Color and Clear Color in the two looks** use no sky: the color mixes evenly. **Clear Color** shows the default clear color of the project. A script that sets it during a change, with `RenderingServer.set_default_clear_color()`, is followed.
- **A sky that moves** keeps moving: the clouds drift on and the sun stays, in both skies. Sky shaders that draw at half or quarter resolution fade as well.
- **Skies that are turned** turn together, the short way: from 350 to 10 degrees that is 20 degrees.
- **The same sky file in both looks** is not mixed. Such a change costs as one with no sky.
- **A third sky during a change**, for example the tavern while grey still fades to blue: the two old skies jump once to the nearer one, then the new sky fades in. Fog, light and all other values never jump. In and out at one place has no jump.
- **The backgrounds Canvas, Keep and Camera Feed** switch at half of the time.

> [!WARNING]
> A sky costs a longer frame at some moments: the first change with a sky in a scene has one at its start, a sky that was never shown has one when its change ends, and skies with another **Radiance Size** have one more. So use one **Radiance Size** in a level. After its first change with a sky the scene keeps one more map of sky light in memory: about 35 MB in Forward+, 3 to 4 MB in Mobile and Compatibility. These numbers are computed. The build measures them, see [Further](#further).

## Required Bodies

The group **Trigger** holds **Required Bodies**: how many bodies must be inside. **On Enter** starts when that many are inside, **On Exit** when fewer are inside again.

- With 1, the default, the first body starts **On Enter**. A second body starts nothing.
- With 2, a co-op gate waits for both players. A third body starts nothing, and **On Exit** starts when only one is left.

**GDScript**
```gdscript
$GateArea.required_bodies = 2 # The look changes when both players are inside.
```

**C#**
```csharp
var gateArea = GetNode<EnvironmentTransitionArea3D>(path: "GateArea");
gateArea.RequiredBodies = 2; // The look changes when both players are inside.
```

> [!NOTE]
> Setting it checks at once. From 2 to 1 with one body inside starts **On Enter**, from 1 to 2 starts **On Exit**. A value below 1 is stored as 1.

## Several places

An area knows no neighbour. Every event is one change of the look, and the event that came last wins. That also holds for two areas that overlap: there is no priority. When several events come in the same frame, they run in a fixed order: first every **On Exit**, from the bottom of the Scene dock to the top, then every **On Enter**, from the top to the bottom.

### Places side by side

A forest lies beside the city. Each place gets its own area, and the look stands in **On Enter** only: `ForestArea` names `forest.tres`, `CityArea` names `city.tres`. **On Exit** stays empty, so the last look stays between the places. Leave a gap between the two areas that is wider than the body.

This fits where every way out of a place leads into its neighbour, for example over a bridge. A place with open land around it also needs **On Exit**, see [Open land and a neighbour](#open-land-and-a-neighbour).

![Sketch of a forest area and a city area with a gap between them, the Inspector of both, and the wrong setup with an overlap](images/Environment-Transition-Areas/places-side-by-side.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/places-side-by-side.png -->

The legend in the picture names its numbers. It is drawn in 2D, in 3D it is the same.

> [!WARNING]
> Areas that touch or overlap are a wrong setup. Who turns around in the overlap never left the forest. So the forest starts no new **On Enter**, and the city look stays.

### Open land and a neighbour

The city of this page has the field on three sides and the forest on the fourth, 2 m away. Then both events are filled:

- `CityArea`: **On Enter** names `city.tres` with `in_3s.tres`, **On Exit** names `field.tres` with `out_8s.tres`.
- `ForestArea`: **On Enter** names `forest.tres`, **On Exit** names `field.tres` with `out_8s.tres`.

**On Exit** names the look of the open land. It stays empty only where there is none.

The walk:

1. **Out to the field:** the field look comes over 8 seconds.
2. **Turn around** after 2 seconds: the city comes back from the look of that moment. Nothing jumps, the sky included.
3. **Across the gap to the forest:** **On Exit** of the city starts the way to the field. Half a second later the body reaches the forest, and its **On Enter** wins. Fog and light go on from their value to the forest.

In step 3 the forest is a third sky during a change, see [The sky](#the-sky). The sky has gone 6 % of the way to the field by then, 0.5 of 8 seconds. It steps back to the city sky once, then fades to the forest. The way back from the forest to the city is the same.

> [!NOTE]
> The step grows with the time in the gap. It is largest after 4 seconds: half of the way between the two skies. Then it gets smaller, and after the 8 seconds no change runs and nothing jumps. The half second is a body 0.5 m wide at 3 m/s. These numbers are computed, not measured.

> [!TIP]
> Keep the gap narrow, and let the way out start slowly: with **Quad** and **In**, `out_8s.tres` has gone 0.4 % of the way after half a second.

### A place inside a place

A tavern stands in the city. `TavernArea` lies inside `CityArea` and names both ways: **On Enter** names `tavern.tres`, **On Exit** names `city.tres`, the look outside the tavern. In the Scene dock, `TavernArea` stands below `CityArea`.

![Sketch of the Scene dock with TavernArea below CityArea, a tavern area inside the city area, and the Inspector of both: On Exit of the tavern names city.tres](images/Environment-Transition-Areas/place-inside-a-place-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/place-inside-a-place-v2.png -->

The legend in the picture names its numbers. It is drawn in 2D, in 3D it is the same.

Walking into the tavern starts only the tavern. The body is still inside the city, so the city starts nothing.

An empty **On Exit** does nothing here too: the tavern look would stay in the city. So a place inside a place always names the look around it. If the city gets a second look, for example at night, see [A second look for a place](#a-second-look-for-a-place).

With `TavernArea` below `CityArea`, loading a save inside the tavern shows the tavern, and a teleport out of it shows the place you land in.

### The same look in two places

Two areas name `city.tres`, for example the city and its harbour. Walk from one into the other: nothing changes. If the change to the city still runs, it goes on and ends at its time. It does not start again.

It must be the same file. A duplicate of it counts as another look and starts a new change.

## In 2D

In a 2D game take **EnvironmentTransitionArea2D**. It has the same fields, the same trigger and the same rules for several places, and it changes the look in the same `WorldEnvironment`. Here a `CharacterBody2D` and a `RigidBody2D` count. A `TileMapLayer` never does.

![Sketch of the 2D view: the area lies over the whole city, the body crosses its edge, and the Environment has the background mode Canvas](images/Environment-Transition-Areas/view-2d.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/view-2d.png -->

The legend in the picture names its numbers.

In 2D an `Environment` only shows when its **Background > Mode** is **Canvas**. What you see then is mostly **Glow** and **Adjustments**. Example: at the door of a shop the glow gets strong and the colors warm within 3 seconds.

> [!WARNING]
> With another background mode nothing of the look is seen in 2D. The editor warns you per event, see [When something goes wrong](#when-something-goes-wrong).

## In a script

A script sets the same four fields, for example for a level that is built in code.

**GDScript**
```gdscript
@onready var city_area: EnvironmentTransitionArea3D = $CityArea

func _ready() -> void:
	var in_3s := EnvironmentTransition.new()
	in_3s.duration = 3.0
	var out_8s := EnvironmentTransition.new()
	out_8s.duration = 8.0

	city_area.enter_environment = preload("res://looks/city.tres")
	city_area.enter_transition = in_3s
	city_area.exit_environment = preload("res://looks/field.tres")
	city_area.exit_transition = out_8s
```

**C#**
```csharp
public override void _Ready()
{
    var cityArea = GetNode<EnvironmentTransitionArea3D>(path: "CityArea");

    cityArea.EnterEnvironment = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    cityArea.EnterTransition = new EnvironmentTransition { Duration = 3.0f };
    cityArea.ExitEnvironment = GD.Load<Godot.Environment>(path: "res://looks/field.tres");
    cityArea.ExitTransition = new EnvironmentTransition { Duration = 8.0f };
}
```

In 2D only the class name differs: `EnvironmentTransitionArea2D`. A whole area built in code, with its shape, stands in the [example of the class page](Class-EnvironmentTransitionArea3D#example).

A field that you set while somebody is inside counts from the next event on.

> [!WARNING]
> In C#, write `Godot.Environment`. With `using System;` the short name `Environment` means the one of .NET.

### Without an area

A cutscene needs no area. `transition_to()` of the `WorldEnvironment` starts the same change. Here the city look comes first, then the gate opens:

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment

func play_gate_cutscene() -> void:
	var city: Environment = preload("res://looks/city.tres")
	var in_3s: EnvironmentTransition = preload("res://looks/in_3s.tres")

	world.transition_to(city, in_3s)
	var shown: Environment = world.environment
	if world.is_transitioning(): # false: nothing to wait for.
		shown = await world.transition_finished
	if shown == city: # false: another look arrived.
		open_gate() # Your own function.
```

**C#**
```csharp
public async Task PlayGateCutscene()
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var city = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    var in3s = GD.Load<EnvironmentTransition>(path: "res://looks/in_3s.tres");

    world.TransitionTo(environment: city, transition: in3s);
    Godot.Environment shown = world.Environment;
    if (world.IsTransitioning()) // false: nothing to wait for.
    {
        Variant[] values = await ToSignal(source: world, signal: WorldEnvironment.SignalName.TransitionFinished);
        shown = values[0].As<Godot.Environment>(); // The look the signal brings.
    }
    if (shown == city) // false: another look arrived.
    {
        OpenGate(); // Your own method.
    }
}
```

The C# method needs `using System.Threading.Tasks;`.

- **Without a transition** the look changes evenly within 1 second: `world.transition_to(city)`.
- **One signal, at the end.** `transition_finished(environment)` of the `WorldEnvironment` comes when a change has arrived, with the look that is shown then. After a cut of 0 seconds it comes one frame later. Nothing is sent when a change starts, and the area emits no signal.
- **Ask `is_transitioning()` before the wait.** The same look again starts nothing and sends nothing, as for two areas. A script that waits then waits for the next change.
- **Test the look the signal brings.** If another change took over, for example the player walked out of a place, the old change sends nothing. The signal comes once, at the end of the last change, with the look that has arrived. Test that look, not `environment`: a function that heard the signal before yours may have started the next change, see [One change after another](#one-change-after-another).
- **The wait is right after a pause too.** The change stands still in a pause, and the signal comes when it has arrived. A timer of 3 seconds is wrong then.
- **`environment` is the target** from the call on. `get_displayed_environment()` gives the look that is shown now, for example a fog density of 0.045 half way. Read it only: a value you write into it is lost in the next frame.
- **Setting `environment` by hand** during a change ends the change. The new look shows in the same frame, and the signal comes inside that line, so a waiting script goes on. That also holds for the look that is coming.

### After a load or a teleport

A save is loaded in the city, or a teleport ends in it, behind a black screen. Both count as walking in. So the fog of the field would still fade when the picture is back. The script that moves the player sets the look in the same step:

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment

func teleport_into_city(player: CharacterBody3D, spot: Vector3) -> void:
	player.global_position = spot
	world.environment = preload("res://looks/city.tres") # The city shows in this frame.
```

**C#**
```csharp
public void TeleportIntoCity(CharacterBody3D player, Vector3 spot)
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");

    player.GlobalPosition = spot;
    world.Environment = GD.Load<Godot.Environment>(path: "res://looks/city.tres"); // The city shows in this frame.
}
```

- **Nothing fades.** The **On Enter** that follows names the look that is shown already, so it changes nothing.
- **On foot nothing changes.** Walking in still takes its 3 seconds.
- **Out of a place** it is the same: set the look of the place you land in, for example `field.tres`.
- **The line may come late**, when the way in runs already: it ends the change, and the city shows in that frame.
- **A level that always starts in the city** needs no script. Choose `city.tres` in its `WorldEnvironment` in the editor.

### A second look for a place

The city has 12 houses, each a place inside it like the tavern. At night the city shows `city_night.tres`. Every house names the look of the city in **On Exit**, so that look stands in 13 fields: **On Enter** of the city and **On Exit** of 12 houses. A script changes them together. When night falls is up to your script: the feature has no time of day.

1. Build the house once, as a saved scene. Its `HouseArea` names `house.tres` in **On Enter** and `city.tres` in **On Exit**. So the day look is chosen once, not 12 times.
2. Select `HouseArea`, open the **Node** dock and add the group `house_areas` under **Groups**.
3. At nightfall, call `start_night()`:

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment
@onready var city_area: EnvironmentTransitionArea3D = $CityArea

func start_night() -> void:
	var city: Environment = preload("res://looks/city.tres")
	var city_night: Environment = preload("res://looks/city_night.tres")

	get_tree().set_group("house_areas", "exit_environment", city_night) # All 12 houses.
	city_area.enter_environment = city_night
	if world.environment == city: # The day look is shown or coming.
		world.transition_to(city_night, preload("res://looks/out_8s.tres"))
```

**C#**
```csharp
public void StartNight()
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var cityArea = GetNode<EnvironmentTransitionArea3D>(path: "CityArea");
    var city = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    var cityNight = GD.Load<Godot.Environment>(path: "res://looks/city_night.tres");
    var out8s = GD.Load<EnvironmentTransition>(path: "res://looks/out_8s.tres");

    GetTree().SetGroup(group: "house_areas", property: "exit_environment", value: cityNight); // All 12 houses.
    cityArea.EnterEnvironment = cityNight;
    if (world.Environment == city) // The day look is shown or coming.
    {
        world.TransitionTo(environment: cityNight, transition: out8s);
    }
}
```

- **In the city:** the night comes over 8 seconds.
- **In a house:** nothing changes inside. Walking out shows the night.
- **In the field:** nothing changes. Walking into the city shows the night.
- **Setting a field starts nothing.** Only `transition_to()` changes the look that is shown now.
- **In the morning** call the same lines with the two looks swapped.

> [!WARNING]
> A house that is not in the group still names the day look: it is day again when you walk out of it. The same holds for a house that comes into the tree after the call, for example a part of the level that loads later: call the `set_group()` line again then.

### One change after another

Dusk comes first, then the night. A function that hears `transition_finished` may start the next change:

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment

var city_dusk: Environment = preload("res://looks/city_dusk.tres")
var city_night: Environment = preload("res://looks/city_night.tres")
var out_8s: EnvironmentTransition = preload("res://looks/out_8s.tres")

func _ready() -> void:
	world.transition_finished.connect(_on_transition_finished)

func start_dusk() -> void:
	world.transition_to(city_dusk, out_8s)

func _on_transition_finished(shown: Environment) -> void:
	if shown == city_dusk: # Dusk has arrived.
		world.transition_to(city_night, out_8s)
```

**C#**
```csharp
private WorldEnvironment _world;
private Godot.Environment _cityDusk;
private Godot.Environment _cityNight;
private EnvironmentTransition _out8s;

public override void _Ready()
{
    _world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    _cityDusk = GD.Load<Godot.Environment>(path: "res://looks/city_dusk.tres");
    _cityNight = GD.Load<Godot.Environment>(path: "res://looks/city_night.tres");
    _out8s = GD.Load<EnvironmentTransition>(path: "res://looks/out_8s.tres");
    _world.TransitionFinished += OnTransitionFinished;
}

public void StartDusk()
{
    _world.TransitionTo(environment: _cityDusk, transition: _out8s);
}

private void OnTransitionFinished(Godot.Environment shown)
{
    if (shown == _cityDusk) // Dusk has arrived.
    {
        _world.TransitionTo(environment: _cityNight, transition: _out8s);
    }
}
```

- **The night starts at the dusk look**, which has just arrived. Its own signal comes 8 seconds later, never inside your function.
- **Test the look first.** The signal comes for every change of this `WorldEnvironment`, also for one an area started.
- **Several functions hear it:** they are called in the order they were connected, each with the same look. After the first one started the night, `environment` is the night already. So test the look the signal brings.
- **Setting `environment` by hand** in that function sends nothing: no change runs then.

> [!WARNING]
> Never start a change and set `environment` by hand in the same function that hears the signal. The signal comes again inside it, without end.

## When it starts, and when not

Walking in and out is the common case. These are the others a level meets:

- **The game starts inside**, for example at a save point in the city: it counts as walking in. **On Enter** starts with its transition, not as a cut. For a cut see [After a load or a teleport](#after-a-load-or-a-teleport). Inside two places at once, the lower area in the Scene dock wins.
- **A teleport** counts as walking in or out. Out of a place inside a place, every **On Exit** runs before the **On Enter** of the new place.
- **A body that is set in and out again within one frame** starts nothing. One that is inside for exactly one frame starts **On Enter**, and **On Exit** one frame later.
- **The pause menu** starts nothing. A change that runs stands still and goes on from the same look afterwards.
- **A level that is switched off** (**Process > Mode** set to **Disabled**) and on again behaves like a pause.
- **A body that leaves or is freed during the pause** starts **On Exit** once, after the game goes on.
- **After a pause, or when a level is switched on again,** the area waits two physics frames and then checks once.
- **A body that is freed inside** counts as walking out.
- **The area or its level is removed** with the player inside: no **On Exit** starts. A change that runs goes on to its end, and the look stays.
- **The area comes into the tree again**, also below another parent: a body inside starts **On Enter** again.
- **`monitoring` set to `false`** by a script, with a body inside, counts as walking out. Set to `true` again with the body still inside: **On Enter** starts once.
- **The scene changes** during a change: the new scene shows its own look from its first frame.
- **In the editor** nothing changes the look, also with a body inside the area.

All cases stand in the [table of the class page](Class-EnvironmentTransitionArea3D#what-starts-in-which-case).

## When something goes wrong

A warning sign in the Scene dock says what an area lacks, one line per problem:

![Sketch of the Scene dock with warning signs and the three warnings: no Environment set, a hollow shape, and in 2D a background that is not Canvas](images/Environment-Transition-Areas/warnings-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/warnings-v2.png -->

| What you see | Why |
|---|---|
| "On Enter and On Exit have no Environment, so this area changes nothing. Set an Environment in one of them." | A new node. Choose an Environment in **On Enter** or **On Exit**. One is enough, and a transition is never required. |
| "On Enter: the Environment has the background mode Sky. In 2D an Environment only shows with the mode Canvas." | 2D only. Set **Background > Mode** of that file to **Canvas**. The line names the event and the mode. |
| "The shape of "Walls" is a ConcavePolygonShape3D. It is hollow: ..." | A body is found only at the surface: with Jolt from both sides, with Godot Physics only from outside. In the middle it is never found. Take a **CollisionPolygon3D** or a box. |
| "The shape of "Walls" is a ConcavePolygonShape2D. It is hollow: ..." | Only its edges are found. Take a **CollisionPolygon2D** or a rectangle. |
| ""Outline" is a CollisionPolygon2D in the build mode Segments. It is hollow: ..." | Set **Build Mode** of the polygon to **Solids**. |
| The look changes back in the middle of the place | A hollow shape: the body counts as outside there. See the three lines above. |
| Nothing changes when you walk in | **Collision > Mask** of the area does not hold the layer of the body, or **Required Bodies** is above 1. Or the player is neither a character body nor a rigid body: an animatable body does not count. Or the camera has its own Environment: it shows no change. |
| The city look stays after you walk out | **On Exit** has no Environment. Choose `field.tres` there. Leave it empty only where every way out leads into a neighbour. |
| The tavern look stays in the city after you walk out | **On Exit** of the tavern has no Environment. Inside another place an empty **On Exit** does nothing too. Choose `city.tres` there. |
| It is day again after you walk out of a house at night | **On Exit** of that house still names the day look. See [A second look for a place](#a-second-look-for-a-place). |
| The look stays the same after you turn around between two places | The two areas touch or overlap. Leave a gap that is wider than the body. |
| The old look still fades after a load or a teleport | Both count as walking in. Set the look in the script that moves the player, see [After a load or a teleport](#after-a-load-or-a-teleport). |
| The city look shows after you load a save inside the tavern | `TavernArea` stands above `CityArea` in the Scene dock. Move it below. |
| The sky jumps once | A third sky came while two others were fading, for example on the way from the city to the forest. Only the sky and its light jump. See [Open land and a neighbour](#open-land-and-a-neighbour). |
| A cloud of fog appears or vanishes at once | A `FogVolume`. No change fades it: it shows as long as volumetric fog is on. |
| One frame takes longer when a change starts or ends | A sky is shown for the first time, or two skies have another **Radiance Size**. See [The sky](#the-sky). |
| Houses keep the light of the old sky | Baked light and reflection probes that update once keep the old sky, as at every sky switch in Godot. Probes that update always follow. |
| The change seems to start late or to stop early | The curve is **Elastic**, **Back** or **Spring**. |
| A script that waits for `transition_finished` does not go on | No change started: the look was shown already, or `transition_to()` gave an error line. Then no signal comes. Ask `is_transitioning()` before the wait, see [Without an area](#without-an-area). |
| The game hangs when a change ends, or GDScript says "Stack overflow" | A function that hears `transition_finished` starts a change and sets `environment` by hand right after. The signal comes again inside it, without end. Do one of the two, see [One change after another](#one-change-after-another). |
| An error line after `transition_to()` | No environment was given, or the `WorldEnvironment` is not in the scene tree. Nothing changes, and a change that runs goes on. |
| An error line after you set `duration` | A time below 0 is refused and the value stays. Take 0 for a cut. |

## Further

- Platforms: works on Windows, Linux, macOS, Android, iOS and in the web export. It starts no thread and reads no file. The 3D node needs an engine with 3D physics, the 2D node one with 2D physics.
- Limits: one look for all cameras, also in split screen. No priority between areas, no change that starts only once. One signal, at the end of a change: none at its start, none from an area. The look does not depend on the position inside the area.
- Not changed: camera attributes and the compositor of the `WorldEnvironment`. A running change is never saved with the scene.
- Cost: an area that nobody walks into or out of runs no code per frame. What a running change costs is measured with the build, for each renderer and the web. The targets stand in [#3013](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3013).
- Not in this feature: particles, weather, a time of day, a preview of the change in the editor.
- Related: [[Stream-Transition-Areas]], [[Render-Effect-Settings]], [[Scene-Transitions]]
- Issue: [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

<!-- phase 2: link to the folder environment-transition-areas in the test project -->

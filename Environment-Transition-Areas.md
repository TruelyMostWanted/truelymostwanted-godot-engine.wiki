# Environment Transition Areas

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

Your player walks from a dark, foggy field into a city: the fog gets thin, the light warm and the sky blue, softly, within 3 seconds. On the way out the field comes back over 8. An environment transition area does that for a whole place, with no script. This page builds the city, then a forest beside it and a tavern inside it. Every name is explained in [[Class-EnvironmentTransitionArea3D]], [[Class-EnvironmentTransitionArea2D]], [[Class-EnvironmentTransition]] and [[Class-WorldEnvironment]].

<!-- toc -->
**Contents**

1\. [The looks](#the-looks)<br>
2\. [The area](#the-area)<br>
3\. [On Enter](#on-enter)<br>
4\. [The transition](#the-transition)<br>
5\. [On Exit](#on-exit)<br>
6\. [What changes, and how](#what-changes-and-how)<br>
7\. [Required Bodies](#required-bodies)<br>
8\. [Several places](#several-places)<br>
&emsp;8.1\. [Places side by side](#places-side-by-side)<br>
&emsp;8.2\. [Open land and a neighbour](#open-land-and-a-neighbour)<br>
&emsp;8.3\. [A place inside a place](#a-place-inside-a-place)<br>
9\. [In 2D](#in-2d)<br>
10\. [In a script](#in-a-script)<br>
&emsp;10.1\. [Without an area](#without-an-area)<br>
&emsp;10.2\. [After a load or a teleport](#after-a-load-or-a-teleport)<br>
&emsp;10.3\. [A second look for a place](#a-second-look-for-a-place)<br>
11\. [When something goes wrong](#when-something-goes-wrong)<br>
12\. [Further](#further)
<!-- /toc -->

## The looks

A look is an `Environment`, the resource of Godot that holds fog, light, sky and effects. This page uses two files in `res://looks/`:

- `field.tres`: **Fog > Density** 0.08, **Ambient Light > Energy** 0.2, a grey sky.
- `city.tres`: **Fog > Density** 0.01, **Ambient Light > Energy** 1.0, a blue sky.

To make one, right-click a folder in the FileSystem dock, choose **Create New > Resource...** and pick **Environment**. The scene of this page is `City`. Its `WorldEnvironment` shows `field.tres` at the start.

> [!NOTE]
> Your files are never changed: during a change the game shows a private copy. A scene without a `WorldEnvironment` works too, the area adds one.

## The area

1. Select `City`, press **Add Child Node** and search for **EnvironmentTransitionArea3D**. Name it `CityArea`.
2. Give it a shape over the whole city, not only over its gate. Add a **CollisionPolygon3D** below it and click the outline point by point, or a **CollisionShape3D** with a box.
3. Under **Collision > Mask** choose the layer of your player character, not of enemies or crates. Only a `CharacterBody3D` and a `RigidBody3D` count.

![Sketch of the 3D view: the area is a volume over the whole city, the body walks in on the road](images/Environment-Transition-Areas/view-3d.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/view-3d.png -->

Put the edge of the shape a few steps before the gate.

> [!TIP]
> A `CollisionPolygon3D` grows along its Z axis. Turn the node by 90 degrees, then **Depth** is the height of the place.

> [!WARNING]
> Take solid shapes. A hollow one, a `ConcavePolygonShape3D`, does not find a body in its middle.

## On Enter

**On Enter** says which look comes when somebody walks in. Select `CityArea`.

![Sketch of the Inspector of a new area in four steps: four empty fields, the menu of Environment, a new transition opened in place, the finished event](images/Environment-Transition-Areas/inspector-new-node.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-new-node.png -->

1. A new node has four empty fields and a warning sign.
2. Click **Environment** under **On Enter**, choose **Load...** and pick `city.tres`.
3. Click **Transition** and choose **New EnvironmentTransition**. Click it once more: it opens below its field. Set **Duration** to 3.
4. Done. **On Exit** may stay empty.

Start the game and walk in: 3 seconds later you see the city look.

## The transition

An `EnvironmentTransition` says how long a change takes. Without one: 1 second, even.

![Sketch of the Inspector of an EnvironmentTransition with Duration, Curve and Ease, the two lists, and the same resource opened below the field of the area](images/Environment-Transition-Areas/inspector-transition-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-transition-v2.png -->

- **Duration:** the seconds from the old look to the new one. 0 is a cut.
- **Curve:** how the change moves, one of the 12 curves of a `Tween`. **Linear** is even.
- **Ease:** where the curve is slow, at the start, at the end or both. With **Linear** it changes nothing.

One file can serve many areas: open the menu of the field and choose **Save As...**. This page uses `in_3s.tres` with **Duration** 3 and `out_8s.tres` with 8.

## On Exit

**On Exit** has the same two fields, for walking out. Drag `field.tres` into **Environment** and `out_8s.tres` into **Transition**.

![Sketch of the Scene dock and the Inspector of CityArea: On Enter with city.tres and in_3s.tres, On Exit with field.tres and out_8s.tres, below them the group Trigger](images/Environment-Transition-Areas/inspector-filled-v3.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/inspector-filled-v3.png -->

Walk out: the field look comes back over 8 seconds. Turn around half way: the next change starts at the look of that moment, with no jump.

> [!NOTE]
> The area does not remember the look that was there before. With an empty **On Exit** the city look stays outside.

## What changes, and how

![Sketch of the game before, half way and after the change into the city, with fog density, light energy, sky and tonemapper below each frame](images/Environment-Transition-Areas/look-before-half-after-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/look-before-half-after-v2.png -->

- **Numbers and colors mix.** Half way, the fog density is 0.045 and the light energy 0.6.
- **Lists and on/off values switch once**, at half of the time.
- **Skies fade**, and the light on the houses follows, on every renderer and on the web.

Fog and glow fade out first. A `FogVolume`, baked light and reflection probes that update once do not fade. Every value: [transition_to](Class-WorldEnvironment#transition_to).

## Required Bodies

**Required Bodies** in the group **Trigger** says how many bodies must be inside. The default is 1. With 2, a co-op gate waits for both players, and **On Exit** starts when only one is left. Details: [required_bodies](Class-EnvironmentTransitionArea3D#required_bodies).

## Several places

The event that came last wins. Three recipes:

### Places side by side

A forest lies beside the city, and a bridge leads from one into the other. `ForestArea` names `forest.tres` in **On Enter**, `CityArea` names `city.tres`. **On Exit** stays empty, so the last look stays between the places.

![Sketch of a forest area and a city area with a gap between them, the Inspector of both, and the wrong setup with an overlap](images/Environment-Transition-Areas/places-side-by-side.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/places-side-by-side.png -->

> [!WARNING]
> Leave a gap between the two areas that is wider than the body. Who turns around in an overlap never left the forest, so the city look stays.

### Open land and a neighbour

The city has the field on three sides and the forest on the fourth, 2 m away. Then both events are filled:

- `CityArea`: **On Enter** names `city.tres`, **On Exit** names `field.tres`.
- `ForestArea`: **On Enter** names `forest.tres`, **On Exit** names `field.tres`.

Walk out to the field: the field look comes. Walk across the gap: the way to the field starts, then the forest takes over.

> [!NOTE]
> When the forest takes over, the sky steps back to the city sky once. With a narrow gap, and **Quad** with **In** in `out_8s.tres`, the step is hardly there.

### A place inside a place

A tavern stands in the city. `TavernArea` lies inside `CityArea`: **On Enter** names `tavern.tres`, **On Exit** names `city.tres`. In the Scene dock, put `TavernArea` below `CityArea`. Then a save that loads inside the tavern shows the tavern.

![Sketch of the Scene dock with TavernArea below CityArea, a tavern area inside the city area, and the Inspector of both: On Exit of the tavern names city.tres](images/Environment-Transition-Areas/place-inside-a-place-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/place-inside-a-place-v2.png -->

## In 2D

In a 2D game take **EnvironmentTransitionArea2D**. It has the same fields and rules.

![Sketch of the 2D view: the area lies over the whole city, the body crosses its edge, and the Environment has the background mode Canvas](images/Environment-Transition-Areas/view-2d.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/view-2d.png -->

In 2D an `Environment` only shows when its **Background > Mode** is **Canvas**. What you see then is mostly **Glow** and **Adjustments**: at the door of a shop the glow gets strong and the colors warm.

## In a script

A script sets the same four fields:

**GDScript**
```gdscript
func _ready() -> void:
	var city_area: EnvironmentTransitionArea3D = $CityArea
	var in_3s := EnvironmentTransition.new()
	in_3s.duration = 3.0

	city_area.enter_environment = preload("res://looks/city.tres")
	city_area.enter_transition = in_3s
	city_area.exit_environment = preload("res://looks/field.tres")
	city_area.exit_transition = preload("res://looks/out_8s.tres")
```

**C#**
```csharp
public override void _Ready()
{
    var cityArea = GetNode<EnvironmentTransitionArea3D>(path: "CityArea");

    cityArea.EnterEnvironment = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    cityArea.EnterTransition = new EnvironmentTransition { Duration = 3.0f };
    cityArea.ExitEnvironment = GD.Load<Godot.Environment>(path: "res://looks/field.tres");
    cityArea.ExitTransition = GD.Load<EnvironmentTransition>(path: "res://looks/out_8s.tres");
}
```

> [!WARNING]
> In C#, write `Godot.Environment`. With `using System;` the short name `Environment` means the one of .NET.

### Without an area

In a cutscene, `transition_to()` of the `WorldEnvironment` starts the same change. Here the gate opens when the city look has arrived:

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment

func play_gate_cutscene() -> void:
	var city: Environment = preload("res://looks/city.tres")

	world.transition_to(city, preload("res://looks/in_3s.tres"))
	var shown: Environment = world.environment
	if world.is_transitioning(): # false: nothing to wait for.
		shown = await world.transition_finished
	if shown == city: # false: another look arrived.
		open_gate() # Your own function.
```

**C#**
```csharp
public async Task PlayGateCutscene() // Needs "using System.Threading.Tasks;".
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var city = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
    var in3s = GD.Load<EnvironmentTransition>(path: "res://looks/in_3s.tres");

    world.TransitionTo(environment: city, transition: in3s);
    Godot.Environment shown = world.Environment;
    if (world.IsTransitioning()) // false: nothing to wait for.
    {
        Variant[] values = await ToSignal(source: world, signal: WorldEnvironment.SignalName.TransitionFinished);
        shown = values[0].As<Godot.Environment>();
    }
    if (shown == city) // false: another look arrived.
    {
        OpenGate(); // Your own method.
    }
}
```

Keep both questions: no signal comes if the city look is shown already, and another look arrives if the player walks into another place. To start one change after another: [transition_finished](Class-WorldEnvironment#transition_finishedenvironment-environment).

### After a load or a teleport

A load or a teleport into the city counts as walking in, so the fog of the field would still fade. Set the look in the same step, and nothing fades:

**GDScript**
```gdscript
func teleport_into_city(player: CharacterBody3D, spot: Vector3) -> void:
	player.global_position = spot
	$WorldEnvironment.environment = preload("res://looks/city.tres")
```

**C#**
```csharp
public void TeleportIntoCity(CharacterBody3D player, Vector3 spot)
{
    player.GlobalPosition = spot;
    GetNode<WorldEnvironment>(path: "WorldEnvironment").Environment = GD.Load<Godot.Environment>(path: "res://looks/city.tres");
}
```

### A second look for a place

At night the city shows `city_night.tres`. Every house in it names the city look in **On Exit** too. Add their areas to the group `house_areas` and call this at nightfall:

**GDScript**
```gdscript
func start_night() -> void:
	var world: WorldEnvironment = $WorldEnvironment
	var night: Environment = preload("res://looks/city_night.tres")

	get_tree().set_group("house_areas", "exit_environment", night)
	$CityArea.enter_environment = night
	if world.environment == preload("res://looks/city.tres"): # The day look is shown or coming.
		world.transition_to(night, preload("res://looks/out_8s.tres"))
```

**C#**
```csharp
public void StartNight()
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var night = GD.Load<Godot.Environment>(path: "res://looks/city_night.tres");
    var out8s = GD.Load<EnvironmentTransition>(path: "res://looks/out_8s.tres");

    GetTree().SetGroup(group: "house_areas", property: "exit_environment", value: night);
    GetNode<EnvironmentTransitionArea3D>(path: "CityArea").EnterEnvironment = night;
    if (world.Environment == GD.Load<Godot.Environment>(path: "res://looks/city.tres")) // The day look is shown or coming.
    {
        world.TransitionTo(environment: night, transition: out8s);
    }
}
```

A house that loads later still names the day look: set its field then.

## When something goes wrong

A warning sign in the Scene dock says what an area lacks:

![Sketch of the Scene dock with warning signs and the three warnings: no Environment set, a hollow shape, and in 2D a background that is not Canvas](images/Environment-Transition-Areas/warnings-v2.png)

<!-- phase 2: screenshot images/Environment-Transition-Areas/warnings-v2.png -->

| What you see | Why |
|---|---|
| Nothing changes when you walk in | **Collision > Mask** does not hold the layer of the body, **Required Bodies** is above 1, or the camera has its own Environment. |
| A waiting script does not go on | No change started. Ask `is_transitioning()` first. |
| The look changes back in the middle of the place | The shape is hollow. Take a **CollisionPolygon3D** or a box. |
| The old look stays after you walk out | **On Exit** has no Environment. |

A pause, a freed body, a removed level: [What starts in which case?](Class-EnvironmentTransitionArea3D#what-starts-in-which-case)

## Further

- Platforms: Windows, Linux, macOS, Android, iOS and the web export.
- Limits: one look for all cameras, also in split screen. No priority between areas.
- Related: [[Stream-Transition-Areas]], [[Render-Effect-Settings]], [[Scene-Transitions]]
- Issue: [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

# Stream Transition Areas

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010)

Your player walks out of the rain into a city: the city music comes in and the rain goes out. On the way out the music fades away and the rain comes back. A stream transition area does that for a whole place. You lay one area over the city, say per audio player what happens when somebody walks in or out, and write no script. This page builds the city, then a forest beside it and a tavern inside it. Every name is explained in [[Class-AudioStreamTransitionArea3D]] and [[Class-AudioStreamTransitionArea2D]]. How a change sounds is the job of a transition, see [[Stream-Transitions]].

<!-- toc -->
**Contents**

1\. [The area](#the-area)<br>
2\. [On Enter](#on-enter)<br>
3\. [On Exit](#on-exit)<br>
4\. [Required Bodies](#required-bodies)<br>
5\. [Several places](#several-places)<br>
&emsp;5.1\. [Places side by side](#places-side-by-side)<br>
&emsp;5.2\. [A place inside a place](#a-place-inside-a-place)<br>
&emsp;5.3\. [The same music in two places](#the-same-music-in-two-places)<br>
6\. [In a script](#in-a-script)<br>
7\. [When it starts, and when not](#when-it-starts-and-when-not)<br>
8\. [When something goes wrong](#when-something-goes-wrong)<br>
9\. [Further](#further)
<!-- /toc -->

## The area

The area is an `Area3D` with two lists of changes, in a 2D game an `Area2D`. Everything on this page works the same in both.

The scene of this page is `City`. It has two plain `AudioStreamPlayer` nodes: `Rain` plays `rain.ogg` from the start, `Music` is silent.

1. Select `City`, press **Add Child Node** and search for **AudioStreamTransitionArea3D**. Name it `CityArea`. In a 2D game take **AudioStreamTransitionArea2D**.
2. Give it a shape over the whole city, not only over its gate. Add a **CollisionPolygon3D** below it and click the outline point by point. A **CollisionShape3D** with one box is the simplest.
3. Under **Collision > Mask** choose the layer of your player character. Then an enemy or a crate does not change the music. Only bodies count, other areas never do.

![Sketch of the 3D view: the area is a volume over the whole city, the body walks in on the road](images/Stream-Transition-Areas/view-3d.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/view-3d.png -->

The same city in 2D, with a **CollisionPolygon2D**:

![Sketch of the 2D view: the area lies over the whole city, the body crosses its edge](images/Stream-Transition-Areas/view-2d.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/view-2d.png -->

The legend in each picture names its numbers.

> [!NOTE]
> The edge of the shape is the border of the sound. Put it where the player should hear the change, a few steps before the gate. Several shapes in one area are one place: walking from one shape into the next starts nothing.

> [!TIP]
> A `CollisionPolygon3D` grows along its Z axis. Turn the node by 90 degrees, then **Depth** is the height of the place.

> [!WARNING]
> Take solid shapes. A hollow shape finds a body only at its surface, so the place counts as empty while somebody stands in the middle. The editor warns you, see [When something goes wrong](#when-something-goes-wrong).

## On Enter

**On Enter** says what happens when somebody walks in. Select `CityArea`: **On Enter** and **On Exit** are open in the Inspector, each with the button **Add Player**.

![Sketch of the Inspector of a new area in four steps: empty lists, a new row, the node picker, the row with city.ogg](images/Stream-Transition-Areas/inspector-new-node.png)

1. A new node has no rows. Press **Add Player** under **On Enter**.
2. A row appears. Its **Action** is **Change Stream**.
3. Click **Assign...** and pick `Music`. Only audio players can be picked: `AudioStreamPlayer`, `AudioStreamPlayer2D` and `AudioStreamPlayer3D`.
4. Drag `city.ogg` from the FileSystem dock into **Stream**.

<!-- phase 2: screenshot images/Stream-Transition-Areas/inspector-new-node.png -->

That is a working gate. Start the game and walk in: the city music comes. **Transition** may stay empty. Then the change is a crossfade of 1 second, unless a list of transitions of the player or of the project has a rule for it.

Now give each change its own time. Make four `AudioStreamTransition` files as in [Make the files](Stream-Transitions#1-make-the-files):

- `in_1s.tres` with **Fade In Duration** 1, and `in_8s.tres` with 8
- `out_2s.tres` with **Fade Out Duration** 2, and `out_5s.tres` with 5

Drag `in_1s.tres` into **Transition** of the `Music` row. Then let the rain go:

1. Press **Add Player** again and pick `Rain`.
2. Set **Action** to **Fade Out**. The row hides **Stream**, because a fade out needs none.
3. Drag `out_2s.tres` into **Transition**.

![Sketch of the Scene dock and the Inspector of CityArea: On Enter and On Exit with two rows each, below them the group Trigger](images/Stream-Transition-Areas/inspector-filled-v2.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/inspector-filled-v2.png -->

The legend in the picture names its numbers. The tags at the right name the type of each field. They are not a part of the editor.

What the two actions do:

- **Change Stream:** the player changes to **Stream**. A silent player starts it with its fade in. A player that plays this stream already goes on and does not start again.
- **Fade Out:** the player gets silent and stops. Of its transition only **Fade Out Duration** and **Curve** count, and the mode **Cut** means at once. Without a transition it takes 1 second. A player that plays nothing gives no error.

> [!NOTE]
> All rows of **On Enter** start in the same moment, each with its own time: the music is in after 1 second, the rain is out after 2. The change runs over time, so your player may stand still.

> [!TIP]
> One area changes any number of players, and the three kinds of players may be mixed: music without a position, a fountain in 2D, a bell tower in 3D.

## On Exit

**On Exit** has the same rows, for walking out. A new row starts as **Fade Out** here.

1. Press **Add Player** under **On Exit** and pick `Music`. Leave **Fade Out** and drag `out_5s.tres` into **Transition**.
2. Press **Add Player** again and pick `Rain`. Set **Action** to **Change Stream**, drag `rain.ogg` into **Stream** and `in_8s.tres` into **Transition**.

Walk out: the music fades for 5 seconds, and the rain comes back over 8.

- **Nothing is remembered.** The area does not know what played before. What should come back stands in **On Exit**, as `rain.ogg` here.
- **No row, no change.** A player that **On Exit** does not name plays on. An empty **On Exit** is no mistake.
- **Turning around is safe.** Walk back in 2 seconds into the fade out: the city music gets loud again from the volume it has, and it does not start again. In and out ten times in a second still leaves one stream per player, and the last event counts.

> [!NOTE]
> The rows are saved with the scene, and the paths to the players start at the area. Place the city scene twice in a level, and each copy changes its own players.

## Required Bodies

The group **Trigger** holds **Required Bodies**: how many bodies must be inside. **On Enter** starts when that many are inside, **On Exit** when fewer are inside again.

- With 1, the default, the first body starts **On Enter**. A second body starts nothing.
- With 2, a co-op gate waits for both players. **On Exit** starts when one of them leaves.

**GDScript**
```gdscript
$GateArea.required_bodies = 2 # The music changes when both players are inside.
```

**C#**
```csharp
var gateArea = GetNode<AudioStreamTransitionArea3D>(path: "GateArea");
gateArea.RequiredBodies = 2; // The music changes when both players are inside.
```

> [!NOTE]
> Setting it checks at once. From 2 to 1 with one body inside starts **On Enter**, from 1 to 2 starts **On Exit**. A value below 1 is stored as 1.

## Several places

An area knows no neighbour. Every event is one call to its players, and the event that came last wins. That also holds for two areas that overlap and change the same player: there is no priority.

### Places side by side

A forest lies beside the city. Each place gets its own area, and the music stands in **On Enter** only: `ForestArea` changes `Music` to `forest.ogg`, `CityArea` changes it to `city.ogg`. **On Exit** has no row for `Music`, so the last music plays on between the places. Leave a gap between the two areas that is wider than the body.

![Sketch of a forest area and a city area with a gap between them, the Inspector of both, and the wrong setup with an overlap](images/Stream-Transition-Areas/places-side-by-side.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/places-side-by-side.png -->

> [!WARNING]
> Areas that touch or overlap are a wrong setup. Who turns around in the overlap never left the forest. So the forest starts no new **On Enter**, and the city music stays.

### A place inside a place

A tavern stands in the city. `TavernArea` lies inside `CityArea` and names both ways: **On Enter** changes `Music` to `tavern.ogg`, **On Exit** changes it back to `city.ogg`.

![Sketch of a tavern area inside the city area and the Inspector of both: On Exit of the tavern changes the music to city.ogg](images/Stream-Transition-Areas/place-inside-a-place.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/place-inside-a-place.png -->

Walking into the tavern starts only the tavern. The body is still inside the city, so the city starts nothing.

### The same music in two places

Two forest areas change `Music` to `forest.ogg`. Walk from one into the other: the song goes on at its position, with no restart and no fade. You switch nothing on for it.

- It must be the same player and the same stream. A duplicate of the stream counts as another one and starts from the beginning.
- With a **Fade Out** for that player in **On Exit** of the first area, the song gets quiet in the gap and loud again in the next area. Once the fade is over, it starts again.
- After other music played in between, a song starts from the beginning.

## In a script

A script sets the same changes, for example for a level that is built in code. It names the player by its path from the area, never by a row number.

**GDScript**
```gdscript
@onready var city_area: AudioStreamTransitionArea3D = $CityArea

func _ready() -> void:
	var city: AudioStream = preload("res://music/city.ogg")
	var rain: AudioStream = preload("res://ambience/rain.ogg")

	city_area.set_enter_change(^"../Music", city, preload("res://music/in_1s.tres"))
	city_area.set_enter_fade_out(^"../Rain", preload("res://music/out_2s.tres"))
	city_area.set_exit_fade_out(^"../Music", preload("res://music/out_5s.tres"))
	city_area.set_exit_change(^"../Rain", rain, preload("res://music/in_8s.tres"))

	print(city_area.get_enter_change_stream(^"../Music") == city) # true
```

**C#**
```csharp
public override void _Ready()
{
    var cityArea = GetNode<AudioStreamTransitionArea3D>(path: "CityArea");
    var city = GD.Load<AudioStream>(path: "res://music/city.ogg");
    var rain = GD.Load<AudioStream>(path: "res://ambience/rain.ogg");

    cityArea.SetEnterChange(player: "../Music", stream: city, transition: Transition(name: "in_1s"));
    cityArea.SetEnterFadeOut(player: "../Rain", transition: Transition(name: "out_2s"));
    cityArea.SetExitFadeOut(player: "../Music", transition: Transition(name: "out_5s"));
    cityArea.SetExitChange(player: "../Rain", stream: rain, transition: Transition(name: "in_8s"));

    GD.Print(cityArea.GetEnterChangeStream(player: "../Music") == city); // True
}

private static AudioStreamTransition Transition(string name)
{
    return GD.Load<AudioStreamTransition>(path: $"res://music/{name}.tres");
}
```

In 2D only the class name differs: `AudioStreamTransitionArea2D`.

- **Once per player.** A second `set_enter_change()` for `^"../Music"` replaces the first. `set_enter_fade_out()` replaces it too.
- **Paths as written.** `^"../Music"` and `^"../../City/Music"` count as two players.
- **From the next event.** A change that you set while somebody is inside counts the next time.
- **No signal.** The player tells you when its stream changed, see [Know when it is done](Stream-Transitions#7-know-when-it-is-done).

> [!WARNING]
> In a C# script that extends the node, the word `Action` means the enum of the node. Write `System.Action` for the delegate of .NET.

## When it starts, and when not

Walking in and out is the common case. These are the others a level meets:

- **The game starts inside**, for example at a save point in the city: it counts as walking in. **On Enter** starts with its transition, not as a cut.
- **A teleport** counts as walking in or out.
- **The pause menu** starts nothing. A fade that runs stands still and goes on at the same volume afterwards.
- **A level that is switched off** (**Process > Mode** set to **Disabled**) and on again behaves like a pause.
- **A body that leaves or is freed during the pause** starts **On Exit** once, after the game goes on.
- **A body that is freed inside** counts as walking out.
- **The area or its level is removed** with the player inside: no **On Exit** starts, and the music plays on.
- **The area comes into the tree again**, also below another parent: a body inside starts **On Enter** again. The same stream goes on, so nothing restarts.
- **`monitoring` set to `false`** by a script, with a body inside, counts as walking out. Set to `true` again with the body still inside: **On Enter** starts once.
- **In the editor** nothing plays and no player changes.

All cases stand in the table of [[Class-AudioStreamTransitionArea3D]].

## When something goes wrong

A warning sign in the Scene dock says what an area lacks, one line per problem:

![Sketch of the Scene dock with warning signs and the three warnings: no rows, incomplete rows, a hollow shape](images/Stream-Transition-Areas/warnings.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/warnings.png -->

In 2D two kinds of shapes are hollow:

![Sketch of the 2D warnings: a hollow shape and a polygon in the build mode Segments, and the same outline built both ways](images/Stream-Transition-Areas/warnings-2d.png)

<!-- phase 2: screenshot images/Stream-Transition-Areas/warnings-2d.png -->

| What you see or hear | Why |
|---|---|
| "On Enter and On Exit have no rows, so this area changes nothing. Add a player to one of them." | A new node. Press **Add Player**. |
| "On Enter, row 1: no player is set." | The row has no player, its node was deleted, or the node is no audio player. Rows count from the top, starting at 1. |
| "On Exit, row 2: no stream is set." | A **Change Stream** row needs a stream. Choose one, or set **Action** to **Fade Out**. |
| "The shape of "Walls" is a ConcavePolygonShape3D. It is hollow: ..." | Only its surface is found. Take a **CollisionPolygon3D** or a box. |
| "The shape of "Walls" is a ConcavePolygonShape2D. It is hollow: ..." | Only its edges are found. Take a **CollisionPolygon2D** or a rectangle. |
| ""Outline" is a CollisionPolygon2D in the build mode Segments. It is hollow: ..." | Set **Build Mode** of the polygon to **Solids**. |
| The music stops in the middle of the place | A hollow shape: the body counts as outside there. See the three lines above. |
| An error in the game names the area, and one player does not change | A row has no player or no stream, for example because the player was freed. That row is skipped, the others still start. |
| Nothing changes when you walk in | **Collision > Mask** of the area does not hold the layer of the body, or **Required Bodies** is above 1. |
| The music stays the same after you turn around between two places | The two areas touch or overlap. Leave a gap that is wider than the body. |
| A song starts again in the next place | Another player, a duplicate of the stream, or a fade out that was over. See [The same music in two places](#the-same-music-in-two-places). |
| Two rows of one event name the same player | The Inspector allows it. Both start, and the lower row wins. |

## Further

- Platforms: works on Windows, Linux, macOS, Android, iOS and in the web export. The 3D node needs an engine with 3D physics, the 2D node one with 2D physics.
- Limits: no priority between areas, no change that starts only once, no signal of the area. The sound does not depend on the position inside the area.
- A hollow shape warning comes for concave polygon shapes only, not for a height map.
- Related: [[Stream-Transitions]], [[Audio-Player-Fades-And-Playlists]]
- Issue: [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010)

<!-- phase 2: link to the folder stream-transition-areas in the test project -->

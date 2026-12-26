# Free Sprites

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

A `SpriteLayer` draws thousands of sprites at free positions. Each one stands in front of or behind tiles, nodes and other sprites, as its feet say. This page builds a forest with an army that walks through it. Every name is explained in [[Class-SpriteLayer]], [[Class-PlacedSprites]], [[Class-SpriteSet]] and [[Class-SpriteSetEntry]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Put the images into one file](#1-put-the-images-into-one-file)<br>
&emsp;4.2\. [2. Create the layer](#2-create-the-layer)<br>
&emsp;4.3\. [3. Say where a figure stands](#3-say-where-a-figure-stands)<br>
&emsp;4.4\. [4. Place and scatter](#4-place-and-scatter)<br>
&emsp;4.5\. [5. Place in code](#5-place-in-code)<br>
&emsp;4.6\. [6. Let an army walk](#6-let-an-army-walk)<br>
&emsp;4.7\. [7. Click on a soldier](#7-click-on-a-soldier)<br>
&emsp;4.8\. [8. Turn a part of the map off](#8-turn-a-part-of-the-map-off)<br>
&emsp;4.9\. [9. Save the army](#9-save-the-army)<br>
&emsp;4.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.11\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You have | Take |
|---|---|
| Hundreds or thousands of trees, stones, people or units | `SpriteLayer` |
| Figures on a grid | `TileMapLayer` |
| A figure with a script, collision or child nodes | A node of its own. It is sorted together with the sprites |
| Thousands of equal things where the order does not matter, such as snow | `MultiMeshInstance2D` or particles |
| A few dozen sprites | `Sprite2D`, it is simpler |

A crowd that stands still costs almost nothing. A crowd that moves is sorted again in every frame, so it gains little.

## Where you see it

On the left all soldiers are drawn over all trees. On the right, each one is in its place.

![Sketch of a crowd between trees, once unsorted and once sorted, a click on a soldier, and a quadrant that is off](images/Free-Sprites/game.png)

<!-- chapter 3: screenshot images/Free-Sprites/forest.png -->

## Data model and files

- `nature.tres`, a `SpriteSet`: what can be drawn. Entries 0 `oak`, 1 `pine`, 2 `stone`, 3 `soldier`.
- `PlacedSprites`: what stands where. It is inside the scene, or in a file of its own if several scenes need it.
- The scene:
  - `World` (Node2D)
    - `Ground` (TileMapLayer)
    - `Trees` (SpriteLayer)
    - `Army` (SpriteLayer)
    - `Player` (CharacterBody2D)

Trees and soldiers have layers of their own, because only the soldiers move. Both use `nature.tres`.

## Use it

### 1. Put the images into one file

Each change of the image file costs a draw call. This matters most on the web and on old phones.

1. Select all images in the FileSystem dock.
2. In the Import dock, choose `TextureAtlas` under "Import As", set an "Atlas File" and click "Reimport".

A finished sheet works too: cut it with a [`SpriteSheet`](Sprite-Sheet).

### 2. Create the layer

1. Add a `SpriteLayer` below `World`.
2. Turn on "Y Sort Enabled" in `World` and in `Ground`. The new layer has it already.
3. Select the layer. In the Inspector, choose "New SpriteSet" in the field "Sprite Set".
4. Drag the images into the Sprite Layer dock. Each one becomes an entry.
5. For the soldier, drag his `SpriteFrames` with the animations `walk` and `attack`. Turn the loop of `attack` off there, otherwise it never ends.

![Sketch of the Sprite Layer dock in all states](images/Free-Sprites/dock.png)

### 3. Say where a figure stands

Click on an entry. The Inspector shows its values, and a cross shows the point where it stands.

![Sketch of the Inspector with the layer and an entry, and of the warnings in the Scene dock](images/Free-Sprites/inspector.png)

- "Origin Ratio" `(0.5, 1)` is the middle of the lower edge. With a shadow below the feet, take `(0.5, 0.9)`.
- "Y Sort Origin": a negative number for something flat that everyone walks on, such as a carpet. The tiles of `Ground` are flat too: set theirs in the `TileSet`, the example uses `-5000`.
- "Size" draws the figure larger or smaller than its image, "Material" gives it a shader.
- "Name" is the name that `find_entry()` looks for, such as `oak`.

A node such as `Player` is sorted at its own position. Move its image up until the feet are there.

### 4. Place and scatter

- **Place:** choose an entry and click into the 2D view. With snap, the feet jump to the grid. X and Y flip the figure.
- **Scatter:** choose several entries with Ctrl+click, take the brush and draw. They appear at random.
- **Select:** drag a rectangle, then move, copy or delete.
- **Undo:** works for every step. One stroke of the brush is one step.

![Sketch of the 2D view while placing, selecting and scattering, and with a quadrant that is off](images/Free-Sprites/viewport.png)

### 5. Place in code

**GDScript**
```gdscript
# World.gd
extends Node2D

func _ready() -> void:
	var oak: int = $Trees.sprite_set.find_entry("oak")
	var positions := PackedVector2Array()
	for i in 5000:
		positions.append(Vector2(randf() * 4000.0, randf() * 4000.0).round())
	$Trees.placed_sprites.add_sprites(positions, oak)
```

**C#**
```csharp
using Godot;

public partial class World : Node2D
{
    public override void _Ready()
    {
        var trees = GetNode<SpriteLayer>(path: "Trees");
        int oak = trees.SpriteSet.FindEntry(name: "oak");
        var positions = new Vector2[5000];
        for (int i = 0; i < positions.Length; i++)
        {
            positions[i] = new Vector2(x: GD.Randf() * 4000.0f, y: GD.Randf() * 4000.0f).Round();
        }
        trees.PlacedSprites.AddSprites(positions: positions, entry: oak);
    }
}
```

`round()` puts the trees on whole pixels, where the order is exact. Between two pixels, it is exact to 1 pixel.

### 6. Let an army walk

Keep the numbers and the positions, and move all soldiers with one call. `poison()` takes the place of a soldier in the list: he walks half as fast, and his legs move half as fast too.

**GDScript**
```gdscript
# Army.gd
extends SpriteLayer

var soldiers := PackedInt32Array()
var positions := PackedVector2Array()


func _ready() -> void:
	for i in 500:
		positions.append(Vector2((i % 25) * 20, (i / 25) * 24))
	soldiers = placed_sprites.add_sprites(positions, sprite_set.find_entry("soldier"))
	for soldier in soldiers:
		placed_sprites.set_sprite_animation(soldier, &"walk", -randf())


func poison(index: int) -> void:
	set_sprite_animation_speed(soldiers[index], 0.5)


func _process(delta: float) -> void:
	for i in positions.size():
		positions[i].x += 40.0 * delta * placed_sprites.get_sprite_animation_speed(soldiers[i])
	placed_sprites.set_sprite_positions(soldiers, positions)
```

**C#**
```csharp
using Godot;

public partial class Army : SpriteLayer
{
    private int[] _soldiers;
    private Vector2[] _positions = new Vector2[500];

    public override void _Ready()
    {
        for (int i = 0; i < _positions.Length; i++)
        {
            _positions[i] = new Vector2(x: i % 25 * 20, y: i / 25 * 24);
        }
        _soldiers = PlacedSprites.AddSprites(positions: _positions, entry: SpriteSet.FindEntry(name: "soldier"));
        foreach (int soldier in _soldiers)
        {
            PlacedSprites.SetSpriteAnimation(sprite: soldier, animation: "walk", startTime: -GD.Randf());
        }
    }

    public void Poison(int index)
    {
        SetSpriteAnimationSpeed(sprite: _soldiers[index], speed: 0.5);
    }

    public override void _Process(double delta)
    {
        for (int i = 0; i < _positions.Length; i++)
        {
            double speed = PlacedSprites.GetSpriteAnimationSpeed(sprite: _soldiers[i]);
            _positions[i].X += (float)(40.0 * delta * speed);
        }
        PlacedSprites.SetSpritePositions(sprites: _soldiers, positions: _positions);
    }
}
```

- The different start times keep the army from walking in step.
- How fast the legs move at speed `1.0` is set in the `SpriteFrames`, as for an `AnimatedSprite2D`.
- With speed `1.0` a soldier is healthy again, with `0.0` he stands still. The picture never jumps.

### 7. Click on a soldier

The front soldier under the mouse attacks. When the animation is over, he walks on.

**GDScript**
```gdscript
# Added to Army.gd
func _enter_tree() -> void:
	animation_finished.connect(_on_animation_finished)


func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		var soldier := get_sprite_at(get_local_mouse_position())
		if soldier != -1:
			placed_sprites.set_sprite_modulate(soldier, Color.ORANGE)
			play_sprite(soldier, &"attack")


func _on_animation_finished(soldier: int) -> void:
	placed_sprites.set_sprite_modulate(soldier, Color.WHITE)
	play_sprite(soldier, &"walk")
```

**C#**
```csharp
// Added to Army.cs
public override void _EnterTree()
{
    AnimationFinished += OnAnimationFinished;
}

public override void _UnhandledInput(InputEvent @event)
{
    if (@event is InputEventMouseButton { Pressed: true })
    {
        int soldier = GetSpriteAt(position: GetLocalMousePosition());
        if (soldier != -1)
        {
            PlacedSprites.SetSpriteModulate(sprite: soldier, modulate: Colors.Orange);
            PlaySprite(sprite: soldier, animation: "attack");
        }
    }
}

private void OnAnimationFinished(long soldier)
{
    PlacedSprites.SetSpriteModulate(sprite: (int)soldier, modulate: Colors.White);
    PlaySprite(sprite: (int)soldier, animation: "walk");
}
```

For a selection box, take [`get_sprites_in_rect()`](Class-SpriteLayer#get_sprites_in_rect). [`remove_sprite()`](Class-PlacedSprites#remove_sprite) removes a soldier who has fallen, and his number is not used again. Take him out of `soldiers` and `positions` too, otherwise `set_sprite_positions()` moves nobody.

### 8. Turn a part of the map off

In the Inspector, set "First Quadrant" to `(0, 0, 400, 250)`. Every quadrant is now 400 x 250 pixels. Turn them on and off in code:

**GDScript**
```gdscript
# Added to World.gd
func hide_fog(position_in_fog: Vector2) -> void:
	$Trees.set_quadrant_enabled($Trees.get_quadrant_at(position_in_fog), false)


func show_start_area() -> void:
	$Trees.set_quadrants_enabled(Rect2i(0, 0, 4, 4), true)
```

**C#**
```csharp
// Added to World.cs
public void HideFog(Vector2 positionInFog)
{
    var trees = GetNode<SpriteLayer>(path: "Trees");
    trees.SetQuadrantEnabled(quadrant: trees.GetQuadrantAt(position: positionInFog), enabled: false);
}

public void ShowStartArea()
{
    GetNode<SpriteLayer>(path: "Trees").SetQuadrantsEnabled(quadrants: new Rect2I(x: 0, y: 0, width: 4, height: 4), enabled: true);
}
```

- A figure belongs to the quadrant where it stands and is hidden as a whole. Its number and its animation go on.
- Set "First Quadrant" first: a later change turns all quadrants on again.
- A block of more than 1024 x 1024 quadrants is not saved as a whole. Turn it off again after loading, see [`disabled_quadrants`](Class-SpriteLayer#disabled_quadrants).
- The numbering can swap X and Y or run backwards, see [TileSet Coordinate Axes](TileSet-Coordinate-Axes).

### 9. Save the army

`sprite_data` holds all sprites as bytes. Keep the clock next to it, so that running animations go on at the same place.

**GDScript**
```gdscript
# Added to Army.gd
func save_army() -> Dictionary:
	return {"sprites": placed_sprites.sprite_data, "time": animation_time}


func load_army(data: Dictionary) -> void:
	placed_sprites.sprite_data = data["sprites"]
	animation_time = data["time"]
	soldiers = placed_sprites.get_sprite_ids()
	positions.clear()
	for soldier in soldiers:
		positions.append(placed_sprites.get_sprite_position(soldier))
```

**C#**
```csharp
// Added to Army.cs
public Godot.Collections.Dictionary SaveArmy()
{
    return new Godot.Collections.Dictionary { { "sprites", PlacedSprites.SpriteData }, { "time", AnimationTime } };
}

public void LoadArmy(Godot.Collections.Dictionary data)
{
    PlacedSprites.SpriteData = data["sprites"].AsByteArray();
    AnimationTime = data["time"].AsDouble();
    _soldiers = PlacedSprites.GetSpriteIds();
    _positions = new Vector2[_soldiers.Length];
    for (int i = 0; i < _soldiers.Length; i++)
    {
        _positions[i] = PlacedSprites.GetSpritePosition(sprite: _soldiers[i]);
    }
}
```

If the loaded time is past the end of an animation that plays once, its last frame is shown and `animation_finished` does not come, see [`animation_time`](Class-SpriteLayer#animation_time).

### When something goes wrong

| What you see | Why |
|---|---|
| All sprites are in front of the player, or all behind | "Y Sort Enabled" is off in the parent. The Scene dock shows a warning. |
| Sprites are missing, "12 sprites use entry 2" | The entry was deleted. Add it again with the same number. |
| Two sprites change places while one walks past the other | They stand between two pixels. Round the positions. |
| Thousands of draw calls | The entries use different image files, see step 1. |
| Painting in one layer changes another | They share their `PlacedSprites`, and the dock says "Shared by 2 layers". Choose "Make Unique" in the Inspector. |
| The whole forest is slow since soldiers walk in it | Trees and soldiers are in one layer. Give the soldiers their own. |
| The game changed the sprites, and after a new start all is as before | That is meant. Use step 9 for a save game. |

### C++ (GDExtension)

godot-cpp knows `SpriteLayer`, `PlacedSprites` and `SpriteSet` by name only if you regenerate `extension_api.json` with this engine. Without that, reach them with `call()`, `get()`, `set()` and `connect()`. All steps above work this way, here step 6:

```cpp
#include <godot_cpp/classes/node2d.hpp>
#include <godot_cpp/classes/resource.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

// The parent of the layer "Army". Register it in your extension like any other class.
class ArmyWalk : public Node2D {
	GDCLASS(ArmyWalk, Node2D)

	Ref<Resource> army;
	PackedInt32Array soldiers;
	PackedVector2Array positions;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Node *layer = get_node<Node>("Army");
		army = layer->get("placed_sprites");
		Ref<Resource> sprite_set = layer->get("sprite_set");
		for (int i = 0; i < 500; i++) {
			positions.push_back(Vector2((i % 25) * 20, (i / 25) * 24));
		}
		soldiers = army->call("add_sprites", positions, sprite_set->call("find_entry", "soldier"));
		for (int soldier : soldiers) {
			army->call("set_sprite_animation", soldier, "walk", -UtilityFunctions::randf());
		}
	}

	void _process(double delta) override {
		Vector2 *write = positions.ptrw();
		for (int i = 0; i < positions.size(); i++) {
			double speed = army->call("get_sprite_animation_speed", soldiers[i]);
			write[i].x += 40.0 * delta * speed;
		}
		army->call("set_sprite_positions", soldiers, positions);
	}
};
```

Signals: `layer->connect("animation_finished", callable_mp(this, &ArmyWalk::_on_animation_finished))`, with a method that takes an `int`.

## Example

The forest from above, with 5,000 trees, 500 soldiers and a player who walks between them. `Army` has the code of steps 6, 7 and 9. `World` has the code of steps 5 and 8, and the part below. `Player` has a `Sprite2D`, a `CollisionShape2D` and a `Camera2D`.

Add these actions in **Project > Project Settings > Input Map**:

| Action | Key | What happens |
|---|---|---|
| `forest_left`, `forest_right`, `forest_up`, `forest_down` | A, D, W, S | The player walks |
| `forest_hide_fog` | F | The quadrant around the player is turned off |
| `forest_show_start_area` | G | The first 16 quadrants are turned on |
| `forest_poison` | P | The first soldier is poisoned |
| `forest_save`, `forest_load` | K, L | The army is saved, and loaded again |

**GDScript**
```gdscript
# Added to World.gd
var _saved_army: Dictionary


func _physics_process(_delta: float) -> void:
	$Player.velocity = Input.get_vector(&"forest_left", &"forest_right", &"forest_up", &"forest_down") * 120.0
	$Player.move_and_slide()


func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_action_pressed(&"forest_hide_fog"):
		hide_fog($Player.position)
	elif event.is_action_pressed(&"forest_show_start_area"):
		show_start_area()
	elif event.is_action_pressed(&"forest_poison"):
		$Army.poison(0)
	elif event.is_action_pressed(&"forest_save"):
		_saved_army = $Army.save_army()
	elif event.is_action_pressed(&"forest_load") and not _saved_army.is_empty():
		$Army.load_army(_saved_army)
```

**C#**
```csharp
// Added to World.cs
private Godot.Collections.Dictionary _savedArmy = new();

public override void _PhysicsProcess(double delta)
{
    var player = GetNode<CharacterBody2D>("Player");
    player.Velocity = Input.GetVector("forest_left", "forest_right", "forest_up", "forest_down") * 120.0f;
    player.MoveAndSlide();
}

public override void _UnhandledKeyInput(InputEvent @event)
{
    var army = GetNode<Army>("Army");
    if (@event.IsActionPressed("forest_hide_fog"))
    {
        HideFog(GetNode<CharacterBody2D>("Player").Position);
    }
    else if (@event.IsActionPressed("forest_show_start_area"))
    {
        ShowStartArea();
    }
    else if (@event.IsActionPressed("forest_poison"))
    {
        army.Poison(0);
    }
    else if (@event.IsActionPressed("forest_save"))
    {
        _savedArmy = army.SaveArmy();
    }
    else if (@event.IsActionPressed("forest_load") && _savedArmy.Count > 0)
    {
        army.LoadArmy(_savedArmy);
    }
}
```

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with every renderer.
- Sprites have no collision and no navigation. For walls between the trees, see [Collision Chunks](Collision-Chunks).
- Single sprites cannot be turned or scaled.
- Move sprites in `_process()`. Physics interpolation does not smooth them.
- The same idea for tiles: [Shared Tile Cells](Shared-Tile-Cells), [Tile map quadrants](Tile-Map-Quadrants)
- Issue: [#932](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/932)

## Measurements

10,000 sprites with one image file, where the row names no other number, renderer Forward+. "Nodes" are `Sprite2D` or `AnimatedSprite2D` nodes.

"Without the renderer" is the frame of a run without a window (editor build, Windows 11, median of three rounds). The engine then skips sorting and drawing, so these numbers judge no expected value.

| Case | Expected | Measured |
|---|---|---|
| All stand still, time of the renderer | at most 0.5 ms, nodes 2.0 to 2.5 ms | not measured yet |
| All stand still and are animated, whole frame | less than nodes, which are measured first | not measured yet. Without the renderer: nodes 0.7 to 1.0 ms, layer 1.7 to 2.0 ms |
| All move, whole frame | at most 5 ms, a goal and not a promise, nodes 6.0 to 7.4 ms | not measured yet. Without the renderer: nodes 2.5 to 2.8 ms, layer 2.4 to 2.7 ms |
| 10 % move, whole frame | no value yet, nodes are measured first | not measured yet. Without the renderer: nodes 0.2 to 0.3 ms, layer 0.4 to 0.5 ms |
| 100,000 stand still | no value yet, nodes are measured first | not measured yet |

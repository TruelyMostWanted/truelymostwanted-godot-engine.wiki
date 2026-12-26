# Draw Batches

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

A draw batch sends many shapes to the GPU together. Your drawing code stays the same, you only add one line before and one after it. This page does it for a star map. Every name is explained in [[Class-CanvasItem]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Look at the draw calls](#1-look-at-the-draw-calls)<br>
&emsp;4.2\. [2. Put the shapes into a batch](#2-put-the-shapes-into-a-batch)<br>
&emsp;4.3\. [3. Draw text after the shapes](#3-draw-text-after-the-shapes)<br>
&emsp;4.4\. [4. Give every ring a width](#4-give-every-ring-a-width)<br>
&emsp;4.5\. [5. Turn and scale single shapes](#5-turn-and-scale-single-shapes)<br>
&emsp;4.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.7\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You draw in one node | Take |
|---|---|
| Many circles, rings, outlines or style boxes, or different shapes in turn | A draw batch |
| Only filled rectangles, or only lines | Nothing, Godot joins them already |
| Thousands of equal shapes | `MultiMesh` with `draw_multimesh()` |
| Tens of thousands of shapes | One batch. If it gets too large, the engine splits it by itself, and the picture stays the same |
| Shapes on a map much larger than the screen | Draw only what is visible, then a batch |
| Many small nodes with one shape each | One node that draws them all in a batch |
| Shapes in 3D | `ImmediateMesh` or `MultiMesh` |

Also call `queue_redraw()` only when something has changed. A picture that stays the same is kept, with or without a batch.

## Where you see it

Both pictures are the same. Only the number of draw calls is different.

![Sketch of a star map without and with a batch, and of text between the shapes](images/Draw-Batches/game-star-map.png)

<!-- chapter 3: screenshot images/Draw-Batches/star-map.png -->

## Data model and files

- Nothing is saved. A batch lives only while the node draws.
- The example needs one node:
  - `StarMap` (Control) with the script below

## Use it

### 1. Look at the draw calls

1. Run the game with the map.
2. Open the debugger, tab Monitors, and turn on "Total Draw Calls".
3. 500 stars with a circle, a ring and a bar cost about 1500 draw calls.

![Sketch of the Monitors tab with the draw calls before and after, and of the errors for wrong use](images/Draw-Batches/debugger.png)

### 2. Put the shapes into a batch

The script editor completes both names:

![Sketch of the script editor with completion and help](images/Draw-Batches/script-editor.png)

**GDScript**
```gdscript
extends Control

var stars: PackedVector2Array = []

func _ready() -> void:
	for i in 500:
		stars.append(Vector2(randf() * size.x, randf() * size.y))

func _draw() -> void:
	draw_batch_start()
	for star in stars:
		draw_circle(star, 6.0, Color.GOLD)
		draw_circle(star, 9.0, Color.WHITE, false, 2.0)
		draw_rect(Rect2(star + Vector2(-10, 12), Vector2(20, 4)), Color.LIME_GREEN)
	draw_batch_end()
```

**C#**
```csharp
using Godot;

public partial class StarMap : Control
{
    private Vector2[] _stars = new Vector2[500];

    public override void _Ready()
    {
        for (int i = 0; i < _stars.Length; i++)
            _stars[i] = new Vector2(x: GD.Randf() * Size.X, y: GD.Randf() * Size.Y);
    }

    public override void _Draw()
    {
        DrawBatchStart();
        foreach (Vector2 star in _stars)
        {
            DrawCircle(position: star, radius: 6.0f, color: Colors.Gold);
            DrawCircle(position: star, radius: 9.0f, color: Colors.White, filled: false, width: 2.0f);
            DrawRect(rect: new Rect2(position: star + new Vector2(x: -10, y: 12), size: new Vector2(x: 20, y: 4)), color: Colors.LimeGreen);
        }
        DrawBatchEnd();
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/control.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class StarMap : public Control {
	GDCLASS(StarMap, Control)

	PackedVector2Array stars;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		for (int i = 0; i < 500; i++) {
			stars.push_back(Vector2(UtilityFunctions::randf() * get_size().x, UtilityFunctions::randf() * get_size().y));
		}
	}

	void _draw() override {
		call("draw_batch_start");
		for (const Vector2 &star : stars) {
			draw_circle(star, 6.0, Color("gold"));
			draw_circle(star, 9.0, Color("white"), false, 2.0);
			draw_rect(Rect2(star + Vector2(-10, 12), Vector2(20, 4)), Color("lime_green"));
		}
		call("draw_batch_end");
	}
};
```

All shapes of the map now share one draw call (not measured in a window yet).

### 3. Draw text after the shapes

Text and textures cannot join. Inside the loop, every name would split the batch. So use a second loop:

**GDScript**
```gdscript
func _draw() -> void:
	draw_batch_start()
	for star in stars:
		draw_circle(star, 6.0, Color.GOLD)
	draw_batch_end()
	for i in stars.size():
		draw_string(ThemeDB.fallback_font, stars[i] + Vector2(12, 5), "Star %d" % i, HORIZONTAL_ALIGNMENT_LEFT, -1, 10)
```

**C#**
```csharp
public override void _Draw()
{
    DrawBatchStart();
    foreach (Vector2 star in _stars)
        DrawCircle(position: star, radius: 6.0f, color: Colors.Gold);
    DrawBatchEnd();
    for (int i = 0; i < _stars.Length; i++)
        DrawString(font: ThemeDB.FallbackFont, pos: _stars[i] + new Vector2(x: 12, y: 5), text: $"Star {i}", fontSize: 10);
}
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/font.hpp> and <godot_cpp/classes/theme_db.hpp>.
void StarMap::_draw() {
	call("draw_batch_start");
	for (const Vector2 &star : stars) {
		draw_circle(star, 6.0, Color("gold"));
	}
	call("draw_batch_end");
	for (int i = 0; i < stars.size(); i++) {
		draw_string(ThemeDB::get_singleton()->get_fallback_font(), stars[i] + Vector2(12, 5), "Star " + String::num_int64(i), HORIZONTAL_ALIGNMENT_LEFT, -1, 10);
	}
}
```

The names now lie above all stars.

### 4. Give every ring a width

A ring without a width is a thin line, and thin lines cannot share a draw call with filled shapes. With a width, such as `2.0`, it joins.

### 5. Turn and scale single shapes

`draw_set_transform()` works for each shape and does not split the batch:

**GDScript**
```gdscript
func _draw() -> void:
	draw_batch_start()
	for i in stars.size():
		draw_set_transform(stars[i], i * 0.1, Vector2(1.0, 0.5))
		draw_circle(Vector2.ZERO, 6.0, Color.GOLD)
	draw_batch_end()
```

**C#**
```csharp
public override void _Draw()
{
    DrawBatchStart();
    for (int i = 0; i < _stars.Length; i++)
    {
        DrawSetTransform(position: _stars[i], rotation: i * 0.1f, scale: new Vector2(x: 1.0f, y: 0.5f));
        DrawCircle(position: Vector2.Zero, radius: 6.0f, color: Colors.Gold);
    }
    DrawBatchEnd();
}
```

**C++ (GDExtension)**
```cpp
void StarMap::_draw() {
	call("draw_batch_start");
	for (int i = 0; i < stars.size(); i++) {
		draw_set_transform(stars[i], i * 0.1, Vector2(1.0, 0.5));
		draw_circle(Vector2(), 6.0, Color("gold"));
	}
	call("draw_batch_end");
}
```

### When something goes wrong

| What you see | Why |
|---|---|
| The number of draw calls hardly falls | Text, textures or thin lines stand between the shapes. |
| "There is no open batch. Call draw_batch_start() first." | One `draw_batch_end()` too many. |
| "Drawing is only allowed inside this node's `_draw()`" | The batch was opened outside of `_draw()`. |
| A shader on the node looks different | It uses `VERTEX_ID`, or `VERTEX` together with `draw_set_transform()`. |

A forgotten `draw_batch_end()` is no problem. The batch is closed when `_draw()` ends.

### C++ (GDExtension)

The C++ examples above open and close the batch with `call()`. godot-cpp knows `draw_batch_start()` and `draw_batch_end()` by name only if you regenerate `extension_api.json` with this engine. Register `StarMap` in your extension like any other class.

<!-- chapter 3: embed of the C++ example -->

## Example

<!-- chapter 3: embed of the star map from the test project, GDScript and C# -->

The star map from above, with a switch for the batch and the number of draw calls on the screen.

## Further

- Drawing without nodes: [[Class-RenderingServer]] has the same two calls.
- Made for Windows, Linux, macOS, Android, iOS and the web, with every renderer. Tested so far: Windows, without a window.
- A batch holds the shapes of one node. It does not join several nodes.
- Issue: [#935](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/935)

## Measurements

| Star map, draw calls | Expected | Measured |
|---|---|---|
| Without a batch | about 1500 | 1504 |
| With a batch | far fewer | not measured yet |

Times are not measured yet ([#1314](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1314)).

<!-- chapter 3: draw calls and times with and without a batch -->

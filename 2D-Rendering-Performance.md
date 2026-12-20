# 2D rendering performance

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#620](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/620) [!625](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/625)

The 2D renderer skips work for canvas items that are off screen. Nothing has to be turned on; this page explains what is skipped, so you can build scenes that profit from it. Issue: [#620](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/620).

<!-- toc -->
**Contents**

1\. [What is skipped](#what-is-skipped)<br>
2\. [How to profit from it](#how-to-profit-from-it)<br>
3\. [Platforms](#platforms)<br>
4\. [Measurements](#measurements)
<!-- /toc -->

## What is skipped

- **Off-screen leaf items:** a node without children (a `Sprite2D`, a `Polygon2D`) under a parent with 8 or more children is tested against the view in its parent's space. Its rect is cached until it moves or its drawing changes, so an off-screen leaf costs one rect test per frame.
- **Off-screen draw commands:** for an item larger than the view (a Y-sorted `TileMapLayer` row, a big `draw_*` canvas), only the rect commands on screen are recorded. Applies to items without a material.
- **Y-sorting:** a Y-sorted parent drops off-screen plain items before it sorts, so only the visible items are sorted.
- **Texture lookups:** consecutive rects with the same texture share one lookup (Forward+ and Mobile).

## How to profit from it

- Keep many small nodes as leaves (no children) under one parent.
- Items with these keep the exact per-item test: clip children, a `VisibleOnScreenNotifier2D`, `BackBufferCopy`, `CanvasGroup`, repeat (`Parallax2D` repeat), physics interpolation, "snap 2D transforms to pixel".
- A material on a large item turns off command culling for that item.

GDScript:

```gdscript
var parent := Node2D.new()
add_child(parent)
for i in 10000:
	var sprite := Sprite2D.new()
	sprite.texture = preload("res://icon.svg")
	sprite.position = Vector2(i % 100, i / 100) * 64.0
	parent.add_child(sprite)
```

C#:

```csharp
var parent = new Node2D();
AddChild(parent);
var texture = GD.Load<Texture2D>("res://icon.svg");
for (int i = 0; i < 10000; i++)
{
    var sprite = new Sprite2D();
    sprite.Texture = texture;
    sprite.Position = new Vector2(i % 100, i / 100) * 64.0f;
    parent.AddChild(sprite);
}
```

C++ (GDExtension):

```cpp
Node2D *parent = memnew(Node2D);
add_child(parent);
Ref<Texture2D> texture = ResourceLoader::get_singleton()->load("res://icon.svg");
for (int i = 0; i < 10000; i++) {
	Sprite2D *sprite = memnew(Sprite2D);
	sprite->set_texture(texture);
	sprite->set_position(Vector2(i % 100, i / 100) * 64.0);
	parent->add_child(sprite);
}
```

![Running game: grid of 10 000 blue rounded squares with the camera on about 1 percent of them, overlay 'render CPU 0.173 ms per frame, nodes: 10005'](images/2D-Rendering-Performance/offscreen-sprites.png)

## Platforms

All platforms and both renderers (Forward+/Mobile and Compatibility). On the web the renderer runs on the main thread, so the saved time goes straight to the frame.

## Measurements

Ryzen 9 9900X, RTX 3080, Windows 11, editor build with debug symbols (no Mono), Forward+, render CPU in ms, 120-frame mean. Scenes in the test project: `canvas-culling/` (10 000 sprites, camera on 1 %) and `tile-map-quadrants/` (2000 × 2000 tiles).

| Scene | Expected | Before | After |
|---|---|---|---|
| tiles, Y-sorted | ~3.5 | 9.030 | 4.554 |
| tiles | ~2.5 | 4.593 | 1.798 |
| 10 000 sprites, 1 % on screen | ~0.30 | 0.815 | 0.175 |
| 10 000 Y-sorted sprites, 1 % on screen | ~0.57 | 0.845 | 0.483 |
| 10 000 Y-sorted sprites, all on screen | no change | 1.268 | 1.472 |

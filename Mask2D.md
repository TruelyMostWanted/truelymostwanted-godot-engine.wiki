# Mask2D

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#405](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/405)

Cut 2D children with a texture: alpha or luminance, inverted, movable.

![The four mask modes: alpha, inverted alpha, luminance, inverted luminance](images/Mask2D/modes_fwd.png)

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Basic use](#basic-use)<br>
3\. [Mask a subtree](#mask-a-subtree)<br>
4\. [Limits](#limits)<br>
5\. [Performance](#performance)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

- `clip_children` can only use the parent's own drawing. `Mask2D` takes any `Texture2D`, can invert it, read luminance and move on its own.
- Same path in Forward+, Mobile and Compatibility (Web). Engine feature of this fork.

## Basic use

Children of the node are the masked content.

GDScript:
```gdscript
var mask := Mask2D.new()
add_child(mask)
mask.add_child(sprite)
mask.mask = preload("res://mask.png")
mask.mode = Mask2D.MASK_MODE_INVERTED_ALPHA
mask.mask_transform = Transform2D(0.0, Vector2(16, 0))
```

C#:
```csharp
var mask = new Mask2D();
AddChild(mask);
mask.AddChild(sprite);
mask.Mask = GD.Load<Texture2D>("res://mask.png");
mask.Mode = Mask2D.MaskMode.InvertedAlpha;
mask.MaskTransform = new Transform2D(0.0f, new Vector2(16, 0));
```

C++ (GDExtension):
```cpp
Mask2D *mask = memnew(Mask2D);
add_child(mask);
mask->add_child(sprite);
mask->set_mask(texture);
mask->set_mode(Mask2D::MASK_MODE_INVERTED_ALPHA);
mask->set_mask_transform(Transform2D(0.0, Vector2(16, 0)));
```

## Mask a subtree

- Use the `ViewportTexture` of a `SubViewport` as `mask`. Masks nest this way, because a `SubViewport` has its own back buffer.

## Limits

- No nesting in one tree (`CanvasGroup` warning).
- Not on viewports with `render_direct_to_screen`.
- The material is owned by the node. Put effects on the children.

## Performance

- Each `Mask2D` costs one back-buffer copy, like a `CanvasGroup`.
- Use a few large `Mask2D` nodes, not many small ones.
- Moving `mask_transform` costs nothing per frame.

## Measurements

Windows, RTX 3080, editor Mono build, standalone window, vsync off, 100 nodes, mean of 3.

| Case | Expected | Measured |
|---|---|---|
| Forward+, 100 Sprite2D | baseline | ~0.15 ms |
| Forward+, 100 Mask2D | a few times a Sprite2D | 2.42 ms (~15x) |
| Compatibility, 100 Sprite2D | baseline | ~0.17 ms |
| Compatibility, 100 Mask2D | a few times a Sprite2D | 1.92 ms (~11x) |
| CPU per frame | 0 | not measured |

Nested `Mask2D` in one tree shows only the outer mask (documented, nest via `SubViewport`).

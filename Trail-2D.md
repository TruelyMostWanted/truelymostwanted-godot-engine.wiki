# Trail 2D

> [!IMPORTANT]
> **VERSION:** [0.3.2](Whats-New-0.3.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#788](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/788) [!795](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/795)

`Trail2D` draws a fading line behind a moving 2D node: a sword swing, a projectile, a dash. It is a `Line2D` that records its own position, so width, color and texture work as you know them from `Line2D`. It is the 2D counterpart of `Trail3D`.

It draws on the CPU, needs no shader and works on all platforms, including the single-threaded Web export, in the editor and in the game.

<!-- toc -->
**Contents**

1\. [Add a trail to a moving sprite](#add-a-trail-to-a-moving-sprite)<br>
2\. [Choose how long the trail is](#choose-how-long-the-trail-is)<br>
3\. [Fade width and color along the trail](#fade-width-and-color-along-the-trail)<br>
4\. [Start, stop and clear](#start-stop-and-clear)<br>
5\. [Global or local points](#global-or-local-points)<br>
6\. [Differences to Trail3D](#differences-to-trail3d)<br>
7\. [Platforms](#platforms)<br>
8\. [Tested](#tested)
<!-- /toc -->

## Add a trail to a moving sprite

Make the `Trail2D` a child of the node that moves. The trail follows its parent.

```
Sprite2D
└── Trail2D
```

![Scene tree with Level, Sprite2D and Trail2D, and the Trail2D inspector: Limit Mode Time, Lifetime 0.5 s, Max Length 200 px, Width 16 px](images/Trail-2D/trail-inspector.png)

**GDScript**

```gdscript
var sprite: Sprite2D = Sprite2D.new()
sprite.texture = PlaceholderTexture2D.new()
add_child(sprite)

var trail: Trail2D = Trail2D.new()
trail.width = 16.0
sprite.add_child(trail)
```

**C#**

```csharp
var sprite = new Sprite2D();
sprite.Texture = new PlaceholderTexture2D();
AddChild(sprite);

var trail = new Trail2D();
trail.Width = 16.0f;
sprite.AddChild(trail);
```

![Plain white trail curving behind a glowing blue sprite](images/Trail-2D/trail-plain.png)

## Choose how long the trail is

`limit_mode` decides how the trail is cut off.

| Mode | Property | Meaning |
|---|---|---|
| `LIMIT_MODE_LIFETIME` (default) | `lifetime` (seconds, default 0.5) | a point stays this long |
| `LIMIT_MODE_MAX_LENGTH` | `max_length` (pixels, default 200) | the trail is at most this long |

`min_section_length` (pixels, default 4) is how far the node has to move before a new point is added. A larger value gives a coarser and cheaper trail.

**GDScript**

```gdscript
trail.limit_mode = Trail2D.LIMIT_MODE_LIFETIME
trail.lifetime = 0.6
```

**C#**

```csharp
trail.LimitMode = Trail2D.LimitModeEnum.Lifetime;
trail.Lifetime = 0.6f;
```

## Fade width and color along the trail

Width and color over the trail length use the curve and the gradient of `Line2D`. Offset `0` is the head (at the node), offset `1` is the tail.

**GDScript**

```gdscript
var width_curve: Curve = Curve.new()
width_curve.add_point(Vector2(0.0, 1.0))
width_curve.add_point(Vector2(1.0, 0.0))
trail.width_curve = width_curve

var gradient: Gradient = Gradient.new()
gradient.set_color(0, Color(1.0, 0.8, 0.2, 1.0))
gradient.set_color(1, Color(1.0, 0.2, 0.0, 0.0))
trail.gradient = gradient
```

**C#**

```csharp
var widthCurve = new Curve();
widthCurve.AddPoint(new Vector2(0.0f, 1.0f));
widthCurve.AddPoint(new Vector2(1.0f, 0.0f));
trail.WidthCurve = widthCurve;

var gradient = new Gradient();
gradient.SetColor(0, new Color(1.0f, 0.8f, 0.2f, 1.0f));
gradient.SetColor(1, new Color(1.0f, 0.2f, 0.0f, 0.0f));
trail.Gradient = gradient;
```

![Tapering trail from orange-yellow at the sprite to transparent brown at the tail](images/Trail-2D/trail-tapered.png)

## Start, stop and clear

- `emitting = false` stops adding points; the existing trail runs out by `limit_mode`. Setting `emitting = true` again starts a fresh trail, so no line bridges the pause.
- `clear()` removes the trail at once.
- `get_current_length()` returns the trail length in pixels.

**GDScript**

```gdscript
trail.emitting = false
trail.clear()
print(trail.get_current_length())
```

**C#**

```csharp
trail.Emitting = false;
trail.Clear();
GD.Print(trail.GetCurrentLength());
```

## Global or local points

| `local_coords` | Points are recorded in | Use it for |
|---|---|---|
| `false` (default) | global coordinates | a trail that stays where the node has been, even when a parent moves |
| `true` | the coordinates of the parent | an effect that moves with its parent and shows only the node's movement relative to it (a swinging weapon on a moving character) |

Changing `local_coords` clears the trail.

<!-- SCREENSHOT: a swinging sword with local_coords = true on a moving character, next to the same scene with false -->

## Differences to Trail3D

| | Trail3D | Trail2D |
|---|---|---|
| Same names | `emitting`, `limit_mode`, `lifetime`, `max_length`, `min_section_length`, `width`, `width_curve`, `clear()`, `get_current_length()` | the same |
| Color | `color`, `color_gradient` | `default_color`, `gradient` (from `Line2D`) |
| Units | meters | pixels (`min_section_length` 4, `max_length` 200) |
| Drawing | ribbon mesh, billboard, material | the `Line2D` renderer: textures, joints, caps, antialiasing |
| Not in 2D | `mesh_alignment`, `material_mode`, `material`, `tiling_*`, `pin_uv` | use the `texture` and `texture_mode` of `Line2D` |
| Extra | | `local_coords` |

`points` and `closed` of `Line2D` are set by the trail every frame and are not saved.

## Platforms

All platforms, including Web (single-threaded). CPU only.

## Tested

- Unit tests: `tests/scene/test_trail_2d.cpp`
- Test project: `minimal-test-projects/trail-2d/` (Example) and `unit-test-projects/trail-2d/` (Test), GDScript and C#

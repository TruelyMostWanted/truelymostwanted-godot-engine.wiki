# TexturePath3D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954)

**Inherits:** [GeometryInstance3D](https://docs.godotengine.org/en/stable/classes/class_geometryinstance3d.html) < [VisualInstance3D](https://docs.godotengine.org/en/stable/classes/class_visualinstance3d.html) < [Node3D](https://docs.godotengine.org/en/stable/classes/class_node3d.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

A texture that lies as a flat band along the [Path3D](https://docs.godotengine.org/en/stable/classes/class_path3d.html) above it, or turns to the camera.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
&emsp;2.1\. [A shader that faces the camera](#a-shader-that-faces-the-camera)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [autoscroll](#autoscroll)<br>
&emsp;5.2\. [color](#color)<br>
&emsp;5.3\. [color_gradient](#color_gradient)<br>
&emsp;5.4\. [material](#material)<br>
&emsp;5.5\. [mesh_alignment](#mesh_alignment)<br>
&emsp;5.6\. [scroll_offset](#scroll_offset)<br>
&emsp;5.7\. [shaded](#shaded)<br>
&emsp;5.8\. [texture](#texture)<br>
&emsp;5.9\. [tile_length](#tile_length)<br>
&emsp;5.10\. [tiling_mode](#tiling_mode)<br>
&emsp;5.11\. [width](#width)<br>
&emsp;5.12\. [width_curve](#width_curve)<br>
6\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** draws a texture along its parent path, and moves the texture on request.
- **Does not:** hold the curve (that is [Path3D](https://docs.godotengine.org/en/stable/classes/class_path3d.html)), move objects along it (that is [PathFollow3D](https://docs.godotengine.org/en/stable/classes/class_pathfollow3d.html)), leave a trail (that is [Trail3D](https://docs.godotengine.org/en/stable/classes/class_trail3d.html)) or build solid shapes and collision (that is [CSGPolygon3D](https://docs.godotengine.org/en/stable/classes/class_csgpolygon3d.html)).
- **Used by:** the 3D view of the editor and the user's scripts.
- **Data model:** [#1485](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1485), `TexturePath3D` and `BandVertex`.

## Description

Add it as a child of a `Path3D` and choose a [texture](#texture). The band has the shape of the path and follows every change of it, in the editor and in the game.

- **Direction:** a flat band lies on the up direction of the curve and leans with its tilt. With [mesh_alignment](#mesh_alignment) Billboard it turns to the camera.
- **Place:** its own transform counts from the path. Move it up by a few centimeters, so that it does not flicker on the ground.
- **Closed path:** the band is closed too. A repeated texture is stretched a little, so that it fits a whole number of times.
- **Bends:** if a bend is tighter than half the width, the inside of the band covers itself. A hard corner gets longer at its outside, at most twice the width.
- **Shader:** `UV.x` runs from 0 to 1 along the path with Stretch, `UV.y` from 0 to 1 across it. With Tile, `UV.x` counts the repeats.
- **Cost:** the band is built once per frame at most, and not while it is hidden. `Curve3D.bake_interval` sets how fine it is.

Visible from both sides. Shadows, layers and the visibility range come from `GeometryInstance3D`.

**GDScript**
```gdscript
var rails := TexturePath3D.new()
rails.texture = preload("res://rails.png")
rails.tiling_mode = LineBase3D.TILING_MODE_TILE
rails.width = 2.0
rails.position.y = 0.03
$Track.add_child(rails) # Track is a Path3D.
```

**C#**
```csharp
var rails = new TexturePath3D();
rails.Texture = GD.Load<Texture2D>(path: "res://rails.png");
rails.TilingMode = LineBase3D.TilingModeEnum.ModeTile;
rails.Width = 2.0f;
rails.Position = new Vector3(x: 0.0f, y: 0.03f, z: 0.0f);
GetNode<Path3D>(path: "Track").AddChild(node: rails);
```

The Scene dock shows a warning at the node in these cases:

| Warning | What happens |
|---|---|
| The parent is not a `Path3D` | Nothing is drawn. |
| The path has no curve, fewer than two points or no length | Nothing is drawn. |
| `texture` is an `AtlasTexture` | The band shows the whole atlas. |
| "Up Vector" is off in the curve, and the band is flat | The Y axis of the path is up. |
| The band faces the camera, and it has an own `material` that is not a `ShaderMaterial` | The band has no width and cannot be seen. |

None of them prints an error. Call it from the main thread. It works the same on all platforms and on the web.

### A shader that faces the camera

The built-in material can face the camera. With Billboard, a shader of your own needs this `vertex()`. `CUSTOM0` holds the direction of the path and the distance to the side:

```glsl
shader_type spatial;
render_mode unshaded, cull_disabled, depth_draw_never;

void vertex() {
	vec3 camera = (inverse(MODELVIEW_MATRIX) * vec4(0.0, 0.0, 0.0, 1.0)).xyz;
	vec3 side = normalize(cross(VERTEX - camera, CUSTOM0.xyz));
	VERTEX += CUSTOM0.w * side;
	NORMAL = normalize(cross(CUSTOM0.xyz, side));
}

void fragment() {
	ALBEDO = COLOR.rgb;
	ALPHA = COLOR.a;
}
```

## Tutorials

- [Texture paths](Texture-Paths)

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [autoscroll](#autoscroll) = `0.0` |
| 0.4.0 | `Color` | [color](#color) = `Color(1, 1, 1, 1)` |
| 0.4.0 | `Gradient` | [color_gradient](#color_gradient) = `null` |
| 0.4.0 | `Material` | [material](#material) = `null` |
| 0.4.0 | `LineBase3D.MeshAlignment` | [mesh_alignment](#mesh_alignment) = `MESH_ALIGNMENT_LOCAL` |
| 0.4.0 | `float` | [scroll_offset](#scroll_offset) = `0.0` |
| 0.4.0 | `bool` | [shaded](#shaded) = `true` |
| 0.4.0 | `Texture2D` | [texture](#texture) = `null` |
| 0.4.0 | `float` | [tile_length](#tile_length) = `0.0` |
| 0.4.0 | `LineBase3D.TilingMode` | [tiling_mode](#tiling_mode) = `TILING_MODE_STRETCH` |
| 0.4.0 | `float` | [width](#width) = `1.0` |
| 0.4.0 | `Curve` | [width_curve](#width_curve) = `null` |

Every property has a setter `set_<name>()` and a getter `get_<name>()`. The getter of `shaded` is `is_shaded()`.

## Property Descriptions

### autoscroll
`float` **autoscroll** = `0.0`

Speed of the texture along the path, in meters per second. A negative value runs backwards. It adds to [scroll_offset](#scroll_offset) every frame. It stands still in the editor and while the node is paused, and goes on while the band is hidden.

On invalid input: a number that is not finite gives an error, and the old value stays.

### color
`Color` **color** = `Color(1, 1, 1, 1)`

Multiplied with the texture. A shader gets it as `COLOR`. A `StandardMaterial3D` uses it only with "Use as Albedo" under "Vertex Color".

On invalid input: a color with a number that is not finite gives an error, and the old value stays.

### color_gradient
`Gradient` **color_gradient**

Colors from the start to the end of the path, multiplied with [color](#color). `null` is allowed.

### material
`Material` **material**

Replaces the built-in material, and with it [texture](#texture) and [shaded](#shaded). The inspector hides both then, their values stay saved. `null` is allowed: the built-in material is used.

A band that faces the camera needs a `ShaderMaterial`, see [A shader that faces the camera](#a-shader-that-faces-the-camera). With another material there is a warning in the Scene dock.

### mesh_alignment
`LineBase3D.MeshAlignment` **mesh_alignment** = `MESH_ALIGNMENT_LOCAL`

`MESH_ALIGNMENT_LOCAL`: flat on the path, with its tilt. `MESH_ALIGNMENT_BILLBOARD`: the width always faces the camera, in every view at once.

On invalid input: an unknown number gives an error, and the old value stays.

### scroll_offset
`float` **scroll_offset** = `0.0`

How far the texture is moved along the path, in meters. This is the unit of `PathFollow3D.progress`. It never jumps back to 0, and the picture stays exact after many hours. With Stretch, what leaves at the end comes back in at the start.

On invalid input: a number that is not finite gives an error, and the old value stays.

### shaded
`bool` **shaded** = `true`

If `true`, lamps and the sun light the band. If `false`, it has the brightness of its texture, for energy and displays. Counts only without an own [material](#material).

### texture
`Texture2D` **texture**

The picture along the path. Its left side is at the start, its top side is on the left when you look along the path from above. Transparent parts are see-through. `null` is allowed: the band has only its color.

### tile_length
`float` **tile_length** = `0.0`

Length of one repeat in meters. 0 keeps the proportions of the texture: a square texture on a band of 2 m repeats every 2 m. Only for `TILING_MODE_TILE`, hidden otherwise.

On invalid input: a negative value counts as 0. A number that is not finite gives an error, and the old value stays.

### tiling_mode
`LineBase3D.TilingMode` **tiling_mode** = `TILING_MODE_STRETCH`

`TILING_MODE_STRETCH`: the texture lies once from start to end. `TILING_MODE_TILE`: it repeats.

On invalid input: an unknown number gives an error, and the old value stays.

### width
`float` **width** = `1.0`

Width of the band in meters. With 0 nothing is drawn.

On invalid input: a negative value counts as 0. A number that is not finite gives an error, and the old value stays.

### width_curve
`Curve` **width_curve**

Width from the start to the end of the path, multiplied with [width](#width). `null` is allowed.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why this name? | It is the picture along a path. `SpriteSheet.texture_path` is something else, the file of a texture. (decided by me, 2026-12-20) | `TexturePath3D.new()` |
| Why a child of the path? | Rails and train use the same curve. (decided by the agent, 2026-12-20) | `$Track.add_child(rails)` |
| Why is it not a `LineBase3D`, as `Trail3D` is? | That class is experimental, and Godot still changes it. Only its two enums are used. (decided by the agent, 2026-12-20) | `LineBase3D.TILING_MODE_TILE` |
| Why other names than in `TexturePath2D`? | Each has the names of its neighbors: `Line2D` in 2D, `Trail3D` in 3D. (decided by the agent, 2026-12-20) | `rails.color`, `band.default_color` |
| Why `tile_length` and not `tiling_multiplier` as in `Trail3D`? | A length can be measured in the level, and 0 fits most textures. (decided by the agent, 2026-12-20) | `rails.tile_length = 1.5` |
| Why is it lit by default? | Rails and belts are part of the level. (decided by the agent, 2026-12-20) | `spark.shaded = false` |
| Why no setting for transparency? | The built-in material can do both, holes and solid parts. (decided by the agent, 2026-12-20) | `rails.texture = preload("res://rails.png")` |

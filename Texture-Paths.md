# Texture Paths

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954)

A texture path is a picture that follows a path: a conveyor belt, rails, an electric line. You draw the path once, and everything on it stays together. Related: [[Class-TexturePath2D]], [[Class-TexturePath3D]], [[Audio-Spectrum-Texture]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Draw the belt](#1-draw-the-belt)<br>
&emsp;4.2\. [2. Let the belt run](#2-let-the-belt-run)<br>
&emsp;4.3\. [3. Make it thinner and change its color](#3-make-it-thinner-and-change-its-color)<br>
&emsp;4.4\. [4. Lay rails in 3D](#4-lay-rails-in-3d)<br>
&emsp;4.5\. [5. Draw an electric line for a voice](#5-draw-an-electric-line-for-a-voice)<br>
&emsp;4.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.7\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A picture along a `Path2D` or `Path3D` | `TexturePath2D`, `TexturePath3D` |
| A line through points from a script, without a path | `Line2D` |
| A trail behind something that moves | [[Trail-2D]], `Trail3D` |
| A pipe, a wall or a road with collision in 3D | `CSGPolygon3D` in path mode |

## Where you see it

The band is a child of the path and follows every point you move.

![Sketch of the 2D view with a belt along a path, the inspector and the Scene dock](images/Texture-Paths/editor-2d-view.png)

![Sketch of three games: a conveyor belt, rails and an electric line](images/Texture-Paths/game-belt-rails-arc.png)

## Data model and files

- The band saves only its own values. Its shape comes from the curve of the path.
- The factory:
  - `Factory` (Node2D)
    - `Belt` (Path2D)
      - `Band` (TexturePath2D) with `belt.png`, a square picture of one plate
      - `Box` (PathFollow2D)
- The valley:
  - `Valley` (Node3D)
    - `Track` (Path3D)
      - `Rails` (TexturePath3D) with `rails.png`, two rails and their sleepers
      - `Wagon` (PathFollow3D)

## Use it

### 1. Draw the belt

1. Add a `Path2D` and name it `Belt`. Draw the line with "Add Point" in the toolbar, from left to right.
2. Add a `TexturePath2D` as its child and name it `Band`.
3. Choose `belt.png` as "Texture". It lies once from start to end.
4. Set "Texture Mode" to Tile and "Width" to 64. Now plate follows plate.

![Sketch of the shapes: once, repeated, width and color, closed, bends](images/Texture-Paths/band-shapes.png)

For a ring, put the last point on the first one: the plates fit without a seam. A click on the belt selects it in the 2D view, and one path can have several bands.

The same by script:

**GDScript**
```gdscript
# factory.gd
extends Node2D

func add_band(belt: Path2D) -> TexturePath2D:
	var band := TexturePath2D.new()
	band.texture = preload("res://belt.png")
	band.texture_mode = Line2D.LINE_TEXTURE_TILE
	band.width = 64.0
	belt.add_child(band)
	return band
```

**C#**
```csharp
// Factory.cs
using Godot;

public partial class Factory : Node2D
{
    public TexturePath2D AddBand(Path2D belt)
    {
        var band = new TexturePath2D();
        band.Texture = GD.Load<Texture2D>(path: "res://belt.png");
        band.TextureMode = Line2D.LineTextureMode.Tile;
        band.Width = 64.0f;
        belt.AddChild(node: band);
        return band;
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp>, line2d.hpp, path2d.hpp, resource_loader.hpp and texture2d.hpp.
Line2D *Factory::add_band(Path2D *belt) {
	Object *created = ClassDBSingleton::get_singleton()->instantiate("TexturePath2D");
	Line2D *band = Object::cast_to<Line2D>(created);
	ERR_FAIL_NULL_V(band, nullptr);
	band->set_texture(ResourceLoader::get_singleton()->load("res://belt.png"));
	band->set_texture_mode(Line2D::LINE_TEXTURE_TILE);
	band->set_width(64.0);
	belt->add_child(band);
	return band;
}
```

### 2. Let the belt run

Set "Autoscroll" to 64. The belt runs with 64 pixels per second in the game, and stands still in the editor and while the game is paused. A negative value runs backwards. It runs as evenly after many hours as at the start.

The offset of the belt has the same unit as the progress of a box, so a script on `Belt` moves the box with it. The process priority 1 lets this script run after the band has moved. Without it the box is one frame behind.

**GDScript**
```gdscript
# belt.gd
extends Path2D

@export var start := 120.0
@onready var band: TexturePath2D = $Band
@onready var box: PathFollow2D = $Box

func _ready() -> void:
	process_priority = 1

func _process(_delta: float) -> void:
	box.progress = start + band.scroll_offset
```

**C#**
```csharp
// Belt.cs
using Godot;

public partial class Belt : Path2D
{
    [Export] public float Start { get; set; } = 120.0f;

    private TexturePath2D _band;
    private PathFollow2D _box;

    public override void _Ready()
    {
        _band = GetNode<TexturePath2D>(path: "Band");
        _box = GetNode<PathFollow2D>(path: "Box");
        ProcessPriority = 1;
    }

    public override void _Process(double delta)
    {
        _box.Progress = Start + (float)_band.ScrollOffset;
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/path2d.hpp> and <godot_cpp/classes/path_follow2d.hpp>.
void Belt::_ready() {
	set_process_priority(1);
}

void Belt::_process(double delta) {
	PathFollow2D *box = get_node<PathFollow2D>("Box");
	Node *band = get_node<Node>("Band");
	box->set_progress(start + double(band->get("scroll_offset")));
}
```

Stop the belt with `autoscroll = 0`, and the box stops with it. To move it only a little, for example with a hand wheel, set `scroll_offset` yourself.

The belt is a picture and does not push bodies. For that, give a `StaticBody2D` a `constant_linear_velocity`.

### 3. Make it thinner and change its color

"Width Curve" and "Gradient" go from the start to the end of the path. They also work on a straight path with two points.

### 4. Lay rails in 3D

1. Add a `Path3D` named `Track` and draw it.
2. Add a `TexturePath3D` as its child and name it `Rails`. Choose `rails.png`, set "Tiling Mode" to Tile and "Width" to 2.
3. Move the node up by 0.03 m, so that it does not flicker on the ground.
4. To let the rails lean in a bend, turn the tilt of a point of the path.

![Sketch of the 3D view with rails, the inspector and the Scene dock](images/Texture-Paths/editor-3d-view.png)

**GDScript**
```gdscript
# valley.gd
extends Node3D

func add_rails(track: Path3D) -> TexturePath3D:
	var rails := TexturePath3D.new()
	rails.texture = preload("res://rails.png")
	rails.tiling_mode = LineBase3D.TILING_MODE_TILE
	rails.width = 2.0
	rails.position.y = 0.03
	track.add_child(rails)
	return rails
```

**C#**
```csharp
// Valley.cs
using Godot;

public partial class Valley : Node3D
{
    public TexturePath3D AddRails(Path3D track)
    {
        var rails = new TexturePath3D();
        rails.Texture = GD.Load<Texture2D>(path: "res://rails.png");
        rails.TilingMode = LineBase3D.TilingModeEnum.ModeTile;
        rails.Width = 2.0f;
        rails.Position = new Vector3(x: 0.0f, y: 0.03f, z: 0.0f);
        track.AddChild(node: rails);
        return rails;
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp>, path3d.hpp and resource_loader.hpp.
Node3D *Valley::add_rails(Path3D *track) {
	Object *created = ClassDBSingleton::get_singleton()->instantiate("TexturePath3D");
	Node3D *rails = Object::cast_to<Node3D>(created);
	ERR_FAIL_NULL_V(rails, nullptr);
	rails->set("texture", ResourceLoader::get_singleton()->load("res://rails.png"));
	rails->set("tiling_mode", 1); // LineBase3D.TILING_MODE_TILE
	rails->set("width", 2.0);
	rails->set_position(Vector3(0.0, 0.03, 0.0));
	track->add_child(rails);
	return rails;
}
```

The texture repeats every 2 m, because it is square and the band is 2 m wide. For another length, set "Tile Length".

- Lamps and the sun light the rails. For something that has its own brightness, such as a display, turn off "Shaded".
- Transparent parts of the texture are see-through.
- A click on the rails selects them in the 3D view.

### 5. Draw an electric line for a voice

> [!NOTE]
> This step needs `AudioSpectrumTexture` of [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928), which is not in the engine yet.

[[Audio-Spectrum-Texture]] gives a live texture of a sound, and a band shows it along a path. The shader gets the place on the band as `UV`, so the band itself needs no texture.

**In 2D:** leave "Texture Mode" on Stretch and give the band the `ShaderMaterial` with the template `Audio Line` from that page.

**In 3D:** the line should face the camera. Set "Mesh Alignment" to Billboard and use this shader as "Material":

```glsl
shader_type spatial;
render_mode unshaded, cull_disabled, depth_draw_never, blend_add;

uniform sampler2D audio_texture : hint_default_black, filter_linear, repeat_disable;
uniform vec4 line_color : source_color = vec4(0.28, 0.84, 1.0, 1.0);
uniform float thickness : hint_range(0.001, 0.2) = 0.03;

void vertex() {
	// Turns the band to the camera. CUSTOM0: direction of the path, distance to the side.
	vec3 camera = (inverse(MODELVIEW_MATRIX) * vec4(0.0, 0.0, 0.0, 1.0)).xyz;
	vec3 side = normalize(cross(VERTEX - camera, CUSTOM0.xyz));
	VERTEX += CUSTOM0.w * side;
}

void fragment() {
	float wave = texture(audio_texture, vec2(UV.x, 0.5)).r;
	float from_line = abs(1.0 - UV.y - wave);
	ALBEDO = line_color.rgb;
	ALPHA = line_color.a * thickness / (from_line + thickness) * (1.0 - smoothstep(0.35, 0.5, abs(UV.y - 0.5)));
}
```

**GDScript**
```gdscript
# laboratory.gd
extends Node3D

func add_spark(wire: Path3D, spark_material: ShaderMaterial) -> void:
	var audio_texture := AudioSpectrumTexture.new()
	audio_texture.bus = &"Voice"
	audio_texture.mode = AudioSpectrumTexture.MODE_WAVEFORM
	audio_texture.width = 256
	spark_material.set_shader_parameter("audio_texture", audio_texture)
	var spark := TexturePath3D.new()
	spark.mesh_alignment = LineBase3D.MESH_ALIGNMENT_BILLBOARD
	spark.material = spark_material
	wire.add_child(spark)
```

**C#**
```csharp
// Laboratory.cs
using Godot;

public partial class Laboratory : Node3D
{
    public void AddSpark(Path3D wire, ShaderMaterial sparkMaterial)
    {
        var audioTexture = new AudioSpectrumTexture();
        audioTexture.Bus = "Voice";
        audioTexture.Mode = AudioSpectrumTexture.DataMode.Waveform;
        audioTexture.Width = 256;
        sparkMaterial.SetShaderParameter(param: "audio_texture", value: audioTexture);
        var spark = new TexturePath3D();
        spark.MeshAlignment = LineBase3D.MeshAlignmentEnum.Billboard;
        spark.Material = sparkMaterial;
        wire.AddChild(node: spark);
    }
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/class_db_singleton.hpp>, path3d.hpp, shader_material.hpp and texture2d.hpp.
void Laboratory::add_spark(Path3D *wire, const Ref<ShaderMaterial> &spark_material) {
	ClassDBSingleton *class_db = ClassDBSingleton::get_singleton();
	Ref<Texture2D> audio_texture = class_db->instantiate("AudioSpectrumTexture");
	Object *created = class_db->instantiate("TexturePath3D");
	Node3D *spark = Object::cast_to<Node3D>(created);
	ERR_FAIL_COND(audio_texture.is_null() || spark == nullptr);
	audio_texture->set("bus", "Voice");
	audio_texture->set("mode", 1); // AudioSpectrumTexture.MODE_WAVEFORM
	audio_texture->set("width", 256);
	spark_material->set_shader_parameter("audio_texture", audio_texture);
	spark->set("mesh_alignment", 1); // LineBase3D.MESH_ALIGNMENT_BILLBOARD
	spark->set("material", spark_material);
	wire->add_child(spark);
}
```

### When something goes wrong

The Scene dock shows a yellow sign at the band:

![Sketch of the Scene dock with every warning](images/Texture-Paths/scene-dock-warnings.png)

| What you see | Why |
|---|---|
| Nothing | The band is not a child of a path, or the path has no line. |
| The texture is upside down | The path was drawn from right to left. Draw it from left to right. |
| The inside of a bend covers itself | The bend is tighter than half the width. Make the bend wider or the band thinner. |
| The whole atlas on the band | A part of an atlas cannot repeat. Save the part as a picture of its own. |
| A flat or thin line in 3D, with a material of your own | With Billboard the material needs the `vertex()` from [[Class-TexturePath3D]]. |
| Rails are drawn, but with a yellow sign | "Up Vector" is off in the curve. The band uses the Y axis of the path instead. |
| An error in the debugger, and the value stays the old one | The number is not finite, for example after a division by 0. |
| Corners in 3D look rough | Make "Bake Interval" of the curve smaller. |

![Sketch of the script editor and of the errors in the debugger](images/Texture-Paths/script-and-errors.png)

### C++ (GDExtension)

The C++ examples create the nodes by name, because godot-cpp knows `TexturePath2D` and `TexturePath3D` as classes only if you regenerate `extension_api.json` with this engine. Register `Factory`, `Belt`, `Valley` and `Laboratory` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/texture-paths`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/texture-paths)

- `scenes/example_gd.tscn`, `example_cs.tscn`: the factory of steps 1 to 3 with five boxes and a switch.
- `scenes/valley_gd.tscn`, `valley_cs.tscn`: the valley of step 4 with a train.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with every renderer.
- Every band is one draw call. Textures do not join a batch, see [[Draw-Batches]].
- Very long paths: a larger "Bake Interval" of the curve saves memory, above all on phones and the web.
- Roads with crossroads: [[Free-Paths-In-2D]] finds the way. Draw each road as a path with a band.
- Issue: [#954](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/954)

## Measurements

Time per frame while one point of the path moves in every frame:

| What | Expected | Measured |
|---|---|---|
| `TexturePath2D`, 2,241 points | as `Line2D`, 0.6 ms | 0.475 ms, `Line2D` 0.470 ms |
| `TexturePath3D`, 103 m | below the same mesh built in GDScript, 1.1 ms | 0.232 ms, GDScript 1.196 ms |
| `CSGPolygon3D`, the same path | 9.8 ms | 10.817 ms |
| `Line2D` without a band | as in the engine before this feature | 0.470 ms, before 0.465 ms |
| `Path2D` without a band | as in the engine before this feature | 0.001 ms, before 0.001 ms |
| `Path3D` without a band | as in the engine before this feature | 0.000 ms, before 0.001 ms |

Windows editor build without a window, AMD Ryzen 9 9900X, middle of three rounds. This is the work of the CPU only: drawing, shaders and the upload to the graphics card are not measured.

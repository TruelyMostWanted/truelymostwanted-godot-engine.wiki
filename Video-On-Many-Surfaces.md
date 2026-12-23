# Video On Many Surfaces

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)

One film runs on every TV of your level, on a billboard and in the menu. The video is decoded once. This page builds it for a music video in a club. Related: [[Class-VideoStreamPlayer]], [[WebM-Video]], [[Video-Files]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Add the player](#1-add-the-player)<br>
&emsp;4.2\. [2. Give it a texture](#2-give-it-a-texture)<br>
&emsp;4.3\. [3. Put the texture on your surfaces](#3-put-the-texture-on-your-surfaces)<br>
&emsp;4.4\. [4. The same with a script](#4-the-same-with-a-script)<br>
&emsp;4.5\. [5. Show the next film](#5-show-the-next-film)<br>
&emsp;4.6\. [6. Use a screen with its own shape](#6-use-a-screen-with-its-own-shape)<br>
&emsp;4.7\. [7. Change the channel, or show different films](#7-change-the-channel-or-show-different-films)<br>
&emsp;4.8\. [8. Far screens, and the end of the film](#8-far-screens-and-the-end-of-the-film)<br>
&emsp;4.9\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.10\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A film on the whole screen | A `VideoStreamPlayer` alone, without a texture |
| One film on many surfaces, set up in the inspector | `target_texture`, this page |
| One surface, set by a script, and never another film | `get_video_texture()` is enough |
| A film together with text or other nodes on one surface | A `SubViewport` |

## Where you see it

![Sketch of a club with the same music video on three TVs, on a billboard and in the menu](images/Video-On-Many-Surfaces/game-club.png)

## Data model and files

- The film is a file, such as `res://videos/music.webm`.
- The texture is part of the scene. It is saved empty, without a picture of the film.
- The example needs these nodes:
  - `Club` (Node3D) with the script below
    - `Player` (VideoStreamPlayer)
    - `TV1`, `TV2`, `TV3` (MeshInstance3D with a `QuadMesh`)
    - `Menu` (CanvasLayer) with `NowPlaying` (TextureRect)

## Use it

### 1. Add the player

1. Add a `VideoStreamPlayer` to your scene and name it `Player`.
2. Drag `music.webm` into "Stream".
3. Turn on "Autoplay" and "Loop".

### 2. Give it a texture

![Sketch of the inspector with the group Video Output, and the list of the output mode](images/Video-On-Many-Surfaces/inspector-player.png)

1. Open the group "Video Output".
2. At "Target Texture", choose "New DrawableTexture2D".

That is all for the player. It no longer draws itself, because "Output Mode" is "Auto". Choose "Direct And Texture" if you want to see it in both places.

### 3. Put the texture on your surfaces

1. Right click the texture at the player and choose "Copy".
2. **In the menu or in 2D:** right click "Texture" of a `TextureRect` or `Sprite2D` and choose "Paste".
3. **In 3D:** give the TV a new `StandardMaterial3D`. Paste the texture into "Albedo > Texture", and choose "Shading Mode: Unshaded", so the TV is bright in a dark room.
4. Run the game.

![Sketch of a screen in the editor, before the start, while playing, paused and at the end](images/Video-On-Many-Surfaces/screen-states.png)

In the editor, the film does not play. The surface already has the right size and is transparent. A 3D material shows this as black.

### 4. The same with a script

**GDScript**
```gdscript
extends Node3D

@onready var player: VideoStreamPlayer = $Player
var screen := DrawableTexture2D.new()

func _ready() -> void:
	player.stream = load("res://videos/music.webm")
	player.target_texture = screen
	var material := StandardMaterial3D.new()
	material.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	material.albedo_texture = screen
	for tv: MeshInstance3D in [$TV1, $TV2, $TV3]:
		tv.material_override = material
	$Menu/NowPlaying.texture = screen
	player.play()
```

**C#**
```csharp
using Godot;

public partial class Club : Node3D
{
    private VideoStreamPlayer _player;
    private DrawableTexture2D _screen = new();

    public override void _Ready()
    {
        _player = GetNode<VideoStreamPlayer>(path: "Player");
        _player.Stream = GD.Load<VideoStream>(path: "res://videos/music.webm");
        _player.TargetTexture = _screen;
        var material = new StandardMaterial3D();
        material.ShadingMode = BaseMaterial3D.ShadingModeEnum.Unshaded;
        material.AlbedoTexture = _screen;
        foreach (string tv in new[] { "TV1", "TV2", "TV3" })
            GetNode<MeshInstance3D>(path: tv).MaterialOverride = material;
        GetNode<TextureRect>(path: "Menu/NowPlaying").Texture = _screen;
        _player.Play();
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/base_material3d.hpp>
#include <godot_cpp/classes/drawable_texture2d.hpp>
#include <godot_cpp/classes/mesh_instance3d.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/standard_material3d.hpp>
#include <godot_cpp/classes/texture_rect.hpp>
#include <godot_cpp/classes/video_stream.hpp>
#include <godot_cpp/classes/video_stream_player.hpp>

using namespace godot;

class Club : public Node3D {
	GDCLASS(Club, Node3D)

	VideoStreamPlayer *player = nullptr;
	Ref<DrawableTexture2D> screen;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		screen.instantiate();
		player = get_node<VideoStreamPlayer>("Player");
		player->set_stream(ResourceLoader::get_singleton()->load("res://videos/music.webm"));
		player->set("target_texture", screen);
		Ref<StandardMaterial3D> material;
		material.instantiate();
		material->set_shading_mode(BaseMaterial3D::SHADING_MODE_UNSHADED);
		material->set_texture(BaseMaterial3D::TEXTURE_ALBEDO, screen);
		for (const char *tv : { "TV1", "TV2", "TV3" }) {
			get_node<MeshInstance3D>(tv)->set_material_override(material);
		}
		get_node<TextureRect>("Menu/NowPlaying")->set_texture(screen);
		player->play();
	}
};
```

### 5. Show the next film

Only the player changes. Every surface shows the next film, also if it has another size.

**GDScript**
```gdscript
player.stream = load("res://videos/next.webm")
player.play()
```

**C#**
```csharp
_player.Stream = GD.Load<VideoStream>(path: "res://videos/next.webm");
_player.Play();
```

**C++ (GDExtension)**
```cpp
player->set_stream(ResourceLoader::get_singleton()->load("res://videos/next.webm"));
player->play();
```

### 6. Use a screen with its own shape

![Sketch of one film in a texture without an own size, in a square one and in a wide one](images/Video-On-Many-Surfaces/fit-video.png)

Without `setup()`, the texture is always as large as the film. If your screen is a square, give the texture its size. The whole film is visible in the middle, and the rest is transparent.

**GDScript**
```gdscript
screen.setup(1024, 1024, DrawableTexture2D.DRAWABLE_FORMAT_RGBA8, Color.TRANSPARENT)
```

**C#**
```csharp
_screen.Setup(width: 1024, height: 1024, format: DrawableTexture2D.DrawableFormat.Rgba8, color: Colors.Transparent);
```

**C++ (GDExtension)**
```cpp
screen->setup(1024, 1024, DrawableTexture2D::DRAWABLE_FORMAT_RGBA8, Color(0, 0, 0, 0));
```

### 7. Change the channel, or show different films

**One TV, two channels:** give two players the same texture. The one you start last is visible. The sound of the other one goes on, so pause it.

**GDScript**
```gdscript
$News.target_texture = screen
$News.play()
player.paused = true
```

**C#**
```csharp
var news = GetNode<VideoStreamPlayer>(path: "News");
news.TargetTexture = _screen;
news.Play();
_player.Paused = true;
```

**C++ (GDExtension)**
```cpp
VideoStreamPlayer *news = get_node<VideoStreamPlayer>("News");
news->set("target_texture", screen);
news->play();
player->set_paused(true);
```

**A TV scene with its own player, used several times:** all copies share one texture, so they all show one film. If each TV should show its own film, turn on "Resource > Local to Scene" at the texture and at the material that uses it.

### 8. Far screens, and the end of the film

A TV that is far away can flicker. Turn on mipmaps for the texture. The player then calculates them for every picture.

When the film ends, the last picture stays. Hide the screens if they should go off:

**GDScript**
```gdscript
screen.set_use_mipmaps(true)
player.loop = false
player.finished.connect(func() -> void: $TV1.hide())
```

**C#**
```csharp
_screen.SetUseMipmaps(mipmaps: true);
_player.Loop = false;
_player.Finished += () => GetNode<MeshInstance3D>(path: "TV1").Hide();
```

**C++ (GDExtension)**
```cpp
screen->set_use_mipmaps(true);
player->set_loop(false);
player->connect("finished", Callable(get_node<MeshInstance3D>("TV1"), "hide"));
```

### When something goes wrong

![Sketch of two players with one texture, the warnings in the Scene dock and the errors in the console](images/Video-On-Many-Surfaces/two-players-and-errors.png)

| What you see | Why | What to do |
|---|---|---|
| The film covers the menu | "Output Mode" is "Direct And Texture" | Choose "Auto" |
| You hear the film, but see nothing | "Output Mode" is "Texture Only" without a texture, or no surface uses the texture | Set "Target Texture", and paste it into a surface |
| A pink pattern | No player writes into this texture, or its scene is not loaded | Use the same texture at the player and at the surface. For two scenes, save it as a file, such as `screen.tres` |
| All copies of a TV show the same film | They share the texture | Step 7, "Local to Scene" |
| "The video needs a DrawableTexture2D with the format RGBA8." | Another format was used in `setup()` | Step 6 |
| "... is a painted texture." | The texture was made with the paint tool | Use a new `DrawableTexture2D` |
| The TV is dark in a dark room | The material is lit by the lamps of the level | "Shading Mode: Unshaded", step 3 |

### C++ (GDExtension)

The C++ examples above set `target_texture` with `set()`. godot-cpp knows `set_target_texture()` by name only if you regenerate `extension_api.json` with this engine. Register `Club` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/video-on-many-surfaces`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/video-on-many-surfaces)

The club from above, with two channels and a square screen.

## Further

- Works on Windows, Linux, macOS, Android, iOS and the web, with every renderer.
- Decoding is the slow part on phones and on the web. Use small videos there, and play only one at a time.
- A hidden player goes on with the film. Pause it if nobody sees the surfaces.
- The sound goes to the bus of the player. Sound from several places is planned in [#926](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/926).
- Pictures of the film are never saved. For one picture as a file, use `get_image()` of the texture.
- Issue: [#951](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/951)

## Measurements

- Ryzen 9 9900X, GeForce RTX 3080, Windows 11, editor build, five runs per renderer. Phone and web are not measured.

| What | Expected | Measured, Forward+ | Measured, Mobile | Measured, Compatibility |
|---|---|---|---|---|
| Clear and copy, 1920 x 1080 | at most 0.03 ms | 0.0156 (0.0146 to 0.0160) | 0.0159 (0.0155 to 0.0162) | 0.0179 (0.0179 to 0.0183) |
| Clear and copy, 3840 x 2160 | at most 0.11 ms | 0.0558 (0.0551 to 0.0571) | 0.0557 (0.0550 to 0.0561) | 0.0602 (0.0600 to 0.0611) |
| Clear, copy and mipmaps, 1920 x 1080 | at most 0.23 ms | 0.0353 (0.0351 to 0.0363) | 0.0272 (0.0271 to 0.0284) | 0.1537 (0.1485 to 0.1547) |
| Copies while paused for 10 s | 0 | 0 | 0 | 0 |
| Copies compared with new pictures in 10 s | the same number | the same | the same | the same |
| Memory while a film plays, with mipmaps | at most 8 MiB more | not repeated after #2645 | not repeated after #2645 | not repeated after #2645 |

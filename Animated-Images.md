# Animated images

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931)

Put a GIF or an animated PNG into your project and it moves: in menus, on sprites and in 3D. Related: [AnimatedImageTexture](Class-AnimatedImageTexture), [AnimatedImage](Class-AnimatedImage), [WebM video](WebM-Video).

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [Show it](#show-it)<br>
&emsp;3.2\. [Control it](#control-it)<br>
&emsp;3.3\. [Keep it moving in the pause menu](#keep-it-moving-in-the-pause-menu)<br>
&emsp;3.4\. [Play it once](#play-it-once)<br>
&emsp;3.5\. [Many enemies](#many-enemies)<br>
&emsp;3.6\. [Look into it](#look-into-it)<br>
4\. [Example](#example)<br>
5\. [If something is wrong](#if-something-is-wrong)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Drop `fire.gif` into your project. The FileSystem dock shows its first frame, the Import dock its options.

![FileSystem dock and Import dock](images/Animated-Images/import.png)

Click the file. The Inspector plays it and shows size, number of frames and length.

![Inspector](images/Animated-Images/inspector.png)

<!-- chapter 3: replace the sketches by screenshots -->

## Data model and files

| File | What you get |
|---|---|
| `.gif`, `.apng` | [AnimatedImageTexture](Class-AnimatedImageTexture) |
| `.png` with an animation inside | [AnimatedImageTexture](Class-AnimatedImageTexture) |
| any other `.png` | a normal texture, as before |

An animated PNG that you imported with an older version stays a still picture. Select it, choose `AnimatedImageTexture` under `Import As` and click `Reimport`.

Options in the Import dock:

| Option | What it does |
|---|---|
| Loop Mode | As often as the file says, forever or once |
| Speed Scale | How fast it plays |
| Clock | `game` stops with the game, `always` runs on |
| Mipmaps | Less flicker in 3D and when it is shown small |

## Use it

### Show it

Drag `fire.gif` from the FileSystem dock into the 2D view, or onto the `Texture` property of a `TextureRect`, `Sprite2D` or `Sprite3D`. It moves at once, no code needed.

The same in code:

**GDScript**
```gdscript
$CampFire.texture = load("res://fire.gif")
```

**C#**
```csharp
GetNode<Sprite2D>(path: "CampFire").Texture = GD.Load<Texture2D>(path: "res://fire.gif");
```

### Control it

**GDScript**
```gdscript
var fire: AnimatedImageTexture = load("res://fire.gif")
fire.speed_scale = 0.5
fire.paused = true         # holds the frame
fire.paused = false        # goes on
fire.current_frame = 3
fire.restart()
```

**C#**
```csharp
AnimatedImageTexture fire = GD.Load<AnimatedImageTexture>(path: "res://fire.gif");
fire.SpeedScale = 0.5f;
fire.Paused = true;         // holds the frame
fire.Paused = false;        // goes on
fire.CurrentFrame = 3;
fire.Restart();
```

### Keep it moving in the pause menu

A paused game stops the camp fire. A loading circle in the menu should go on, so give it another clock. You can also set it in the Import dock.

**GDScript**
```gdscript
var circle: AnimatedImageTexture = load("res://loading.gif")
circle.clock = &"always"
```

**C#**
```csharp
AnimatedImageTexture circle = GD.Load<AnimatedImageTexture>(path: "res://loading.gif");
circle.Clock = "always";
```

### Play it once

**GDScript**
```gdscript
func explode() -> void:
	var explosion: AnimatedImageTexture = load("res://explosion.gif").duplicate()
	explosion.loop_mode = AnimatedImageTexture.LOOP_ONCE
	explosion.finished.connect($Explosion.queue_free)
	$Explosion.texture = explosion
```

**C#**
```csharp
private void Explode()
{
    Sprite2D sprite = GetNode<Sprite2D>(path: "Explosion");
    AnimatedImageTexture explosion = (AnimatedImageTexture)GD.Load<AnimatedImageTexture>(path: "res://explosion.gif").Duplicate();
    explosion.LoopMode = AnimatedImageTexture.LoopModeEnum.Once;
    explosion.Finished += sprite.QueueFree;
    sprite.Texture = explosion;
}
```

`duplicate()` gives this explosion its own time. Without it, all explosions would show the same frame.

### Many enemies

For many sprites that start at different times, use `SpriteFrames`. Select the file, choose `SpriteFrames` under `Import As` and click `Reimport`. Then put it on an `AnimatedSprite2D` or `AnimatedSprite3D`. All frames are unpacked, so take it for small pictures.

**GDScript**
```gdscript
$Enemy.sprite_frames = load("res://enemy_walk.gif")
$Enemy.play("default")
```

**C#**
```csharp
AnimatedSprite2D enemy = GetNode<AnimatedSprite2D>(path: "Enemy");
enemy.SpriteFrames = GD.Load<SpriteFrames>(path: "res://enemy_walk.gif");
enemy.Play(name: "default");
```

### Look into it

**GDScript**
```gdscript
var image: AnimatedImage = load("res://fire.gif").animated_image
print(image.get_size(), " ", image.get_frame_count())
var still: Image = image.get_frame_image(0)
still.save_png("user://fire_still.png")
```

**C#**
```csharp
AnimatedImage image = GD.Load<AnimatedImageTexture>(path: "res://fire.gif").AnimatedImage;
GD.Print(image.GetSize(), " ", image.GetFrameCount());
Image still = image.GetFrameImage(frame: 0);
still.SavePng(path: "user://fire_still.png");
```

## Example

A chat downloads an emote that a player has sent. A broken file gives a text instead of a picture.

![Chat with emotes](images/Animated-Images/game.png)

**GDScript**
```gdscript
func _on_request_completed(result: int, code: int, headers: PackedStringArray, body: PackedByteArray) -> void:
	var emote := AnimatedImage.load_from_buffer(body)
	if emote == null:
		$Text.text = "This picture cannot be shown."
		return
	$Emote.texture = AnimatedImageTexture.create_from_animated_image(emote)
```

**C#**
```csharp
private void OnRequestCompleted(long result, long code, string[] headers, byte[] body)
{
    AnimatedImage emote = AnimatedImage.LoadFromBuffer(buffer: body);
    if (emote == null)
    {
        GetNode<Label>(path: "Text").Text = "This picture cannot be shown.";
        return;
    }
    GetNode<TextureRect>(path: "Emote").Texture = AnimatedImageTexture.CreateFromAnimatedImage(animatedImage: emote);
}
```

A file on disk works the same way with `AnimatedImage.load_from_file("user://emotes/wave.gif")`.

Run it: [the example in the test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/931-feature-animated-images/minimal-test-projects/animated-images).

## If something is wrong

![Errors in the Output panel](images/Animated-Images/output.png)

| You see | Why | What to do |
|---|---|---|
| It stands still | The game is paused, or the file has one frame | Set `clock` to `always`, or check `get_frame_count()` |
| It is slower than in the browser | The device reads the frames too slowly | Make the picture smaller, or use a WebM video |
| An error and no picture | The file is broken, empty or no GIF or PNG | Export it again |
| A warning, and it ends early | The file is cut off | Download or export it again |

## Further

- Windows, Linux, macOS, Android, iOS and web work the same. On the web the main thread reads the frames, so keep pictures below about 480 x 270 px.
- At most 4096 x 4096 px.
- Lights, decals and the mouse cursor show a still frame.
- Writing a GIF is not part of this, see [#958](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/958). Issue: [#931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/931)

## Measurements

| What | Expected | Measured |
|---|---|---|
| Memory of a playing 480 x 270 animation with 10 frames | 1519 KiB (3 x 506) | 1018 KiB |
| The same with 300 frames | 1519 KiB, as with 10 | 1018 KiB |

Windows, editor debug build, without a window. CPU memory only: without a window the texture memory of the graphics card is not in the number. Time per frame: not measured.

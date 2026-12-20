# Audio Spectrum Texture

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

Let a shader move to the sound that plays right now: bars behind a menu, the display of a radio, an electric line for a voice. Related: [[Class-AudioSpectrumTexture]], [[Audio-Waveform]] for the picture of a whole sound file.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [Step 1: Bars behind the main menu](#step-1-bars-behind-the-main-menu)<br>
&emsp;3.2\. [Step 2: The same in code](#step-2-the-same-in-code)<br>
&emsp;3.3\. [Step 3: A radio that shows only its own sound](#step-3-a-radio-that-shows-only-its-own-sound)<br>
&emsp;3.4\. [Step 4: An electric line for a voice](#step-4-an-electric-line-for-a-voice)<br>
&emsp;3.5\. [Step 5: Tune the bars](#step-5-tune-the-bars)<br>
&emsp;3.6\. [Step 6: A lamp that pulses with the bass](#step-6-a-lamp-that-pulses-with-the-bass)<br>
&emsp;3.7\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Web](#web)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

The inspector of the texture shows what it hears. While nothing plays, it shows an example.

![The live preview in the inspector](images/Audio-Spectrum-Texture/inspector-live-preview.png)

<!-- chapter 3: replace the sketches with screenshots -->

## Data model and files

The texture is saved with its scene or as a `.tres` file. Only the settings are saved, never the picture.

```ini
[sub_resource type="AudioSpectrumTexture" id="AudioSpectrumTexture_menu"]
bus = &"Music"
width = 32
```

| Channel | Spectrum | Waveform |
|---|---|---|
| Red | both sides, 0 to 1 | both sides, 0.5 is silence |
| Green, blue | left, right | left, right |

## Use it

### Step 1: Bars behind the main menu

1. Add a `ColorRect` named `Bars` and give it a new `ShaderMaterial`.
2. In its field Shader choose New Shader. In the dialog choose Mode `CanvasItem` and Template `Audio Bars`.
3. In the material open Shader Parameters and set Audio Texture to New AudioSpectrumTexture.
4. Open the texture. Set Bus to `Music` and Width to `32`.

![The template menu](images/Audio-Spectrum-Texture/create-shader-templates.png)

The 2D view shows example bars at once. Run the game, and they follow the music.

This is what the template writes:

```glsl
shader_type canvas_item;

uniform sampler2D audio_texture : hint_default_black, filter_nearest, repeat_disable;
uniform vec4 bar_color : source_color = vec4(0.3, 0.8, 1.0, 1.0);
uniform float gap : hint_range(0.0, 0.9) = 0.2;

void fragment() {
	float bands = float(textureSize(audio_texture, 0).x);
	float level = texture(audio_texture, vec2(UV.x, 0.5)).r;
	float inside_bar = step(fract(UV.x * bands), 1.0 - gap);
	float filled = step(1.0 - UV.y, level);
	COLOR = vec4(bar_color.rgb, bar_color.a * inside_bar * filled);
}
```

### Step 2: The same in code

**GDScript**
```gdscript
extends Control

@onready var bars: ColorRect = $Bars

func _ready() -> void:
	var audio_texture := AudioSpectrumTexture.new()
	audio_texture.bus = &"Music"
	audio_texture.width = 32
	bars.material.set_shader_parameter("audio_texture", audio_texture)
```

**C#**
```csharp
using Godot;

public partial class MainMenu : Control
{
    public override void _Ready()
    {
        var audioTexture = new AudioSpectrumTexture();
        audioTexture.Bus = "Music";
        audioTexture.Width = 32;
        var material = (ShaderMaterial)GetNode<ColorRect>(path: "Bars").Material;
        material.SetShaderParameter(param: "audio_texture", value: audioTexture);
    }
}
```

### Step 3: A radio that shows only its own sound

The templates are for 2D. For a radio in 3D, put the `ColorRect` into a `SubViewport` and show that on a `Sprite3D`.

In the editor: set Player Path of the texture to the player of the radio. Turn on Local to Scene for the material too. Then every radio in the level shows its own sound.

In code, hand over the player:

**GDScript**
```gdscript
var audio_texture := AudioSpectrumTexture.new()
audio_texture.set_player($Radio/Player)
```

**C#**
```csharp
var audioTexture = new AudioSpectrumTexture();
audioTexture.SetPlayer(player: GetNode<AudioStreamPlayer3D>(path: "Radio/Player"));
```

The display moves the same, however far away the listener is.

### Step 4: An electric line for a voice

Choose the template `Audio Line` and switch the texture to the waveform.

**GDScript**
```gdscript
audio_texture.mode = AudioSpectrumTexture.MODE_WAVEFORM
audio_texture.width = 256
audio_texture.waveform_length = 0.02
```

**C#**
```csharp
audioTexture.Mode = AudioSpectrumTexture.DataMode.Waveform;
audioTexture.Width = 256;
audioTexture.WaveformLength = 0.02f;
```

```glsl
shader_type canvas_item;

uniform sampler2D audio_texture : hint_default_black, filter_linear, repeat_disable;
uniform vec4 line_color : source_color = vec4(0.28, 0.84, 1.0, 1.0);
uniform float thickness : hint_range(0.001, 0.1) = 0.01;
uniform float glow : hint_range(0.0, 1.0) = 0.5;
uniform float crackle : hint_range(0.0, 1.0) = 0.2;

float random(vec2 seed) {
	return fract(sin(dot(seed, vec2(12.9898, 78.233))) * 43758.5453);
}

void fragment() {
	float wave = texture(audio_texture, vec2(UV.x, 0.5)).r;
	float noise = random(vec2(floor(UV.x * 200.0), floor(TIME * 30.0))) - 0.5;
	wave += noise * crackle * abs(wave - 0.5);
	float from_line = abs(1.0 - UV.y - wave);
	float core = 1.0 - smoothstep(thickness * 0.5, thickness, from_line);
	float halo = glow * thickness * 2.0 / (from_line + thickness * 2.0);
	COLOR = vec4(mix(line_color.rgb, vec3(1.0), core), line_color.a * max(core, halo));
}
```

### Step 5: Tune the bars

| You want | Change |
|---|---|
| Bars fall more slowly | `fall_time` up, for example 0.8 |
| Bars are too small | `max_db` down, for example -20 |
| Quiet sounds disappear | `min_db` down, for example -80 |
| Only the bass | `max_frequency` down, for example 250 |
| Deep bars move together | `fft_size` up |

### Step 6: A lamp that pulses with the bass

The values are there for scripts too. `get_image()` returns the picture of the last drawn frame.

**GDScript**
```gdscript
extends OmniLight3D

var bass := AudioSpectrumTexture.new()

func _ready() -> void:
	bass.bus = &"Music"
	bass.width = 1
	bass.min_frequency = 40.0
	bass.max_frequency = 120.0

func _process(_delta: float) -> void:
	light_energy = 1.0 + 4.0 * bass.get_image().get_pixel(0, 0).r
```

**C#**
```csharp
using Godot;

public partial class BassLamp : OmniLight3D
{
    private readonly AudioSpectrumTexture _bass = new AudioSpectrumTexture();

    public override void _Ready()
    {
        _bass.Bus = "Music";
        _bass.Width = 1;
        _bass.MinFrequency = 40.0f;
        _bass.MaxFrequency = 120.0f;
    }

    public override void _Process(double delta)
    {
        LightEnergy = 1.0f + 4.0f * _bass.GetImage().GetPixel(x: 0, y: 0).R;
    }
}
```

### C++ (GDExtension)

<!-- chapter 3: example from the test project -->

## Example

<!-- chapter 3: link to the folder audio-spectrum-texture of the test project: the menu, the radio and the lamp from above -->

![A radio and a menu that move to the sound](images/Audio-Spectrum-Texture/game-radio-and-menu.png)

## Web

On the web, sounds play as samples by default. The browser plays them, and the texture gets no data. It warns once. Set the player to Stream:

**GDScript**
```gdscript
$Radio/Player.playback_type = AudioServer.PLAYBACK_TYPE_STREAM
```

**C#**
```csharp
GetNode<AudioStreamPlayer3D>(path: "Radio/Player").PlaybackType = AudioServer.PlaybackType.Stream;
```

- For all sounds of the game: project setting `audio/general/default_playback_type.web`.
- Streams can have more delay and can crackle on slow devices. Change only the players that you show.

## Further

- Volume and mute of a player or bus do not change its own picture. A player that is turned down is small on its bus.
- A bus that does not exist gives silence and a warning. A stopped or deleted player gives silence without a message.
- Do not add the hint `source_color` to the texture in a shader. It would change the values.
- Surround sound: the front left and right are used.
- All platforms and all renderers. On a dedicated server nothing is drawn, so the picture stays silent.
- Issue: [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

## Measurements

<!-- chapter 3: time per frame with 1 and 8 textures, mixer time before and after -->

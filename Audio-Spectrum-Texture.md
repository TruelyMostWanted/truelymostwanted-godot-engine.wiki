# Audio Spectrum Texture

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

Let a shader move to the sound that plays right now: bars behind a menu, the display of a radio, an electric line for a voice. Related: [[Class-AudioSpectrumTexture]], [[Audio-Waveform]] for the picture of a whole sound file.

<!-- toc -->
**Contents**

1\. [Use it](#use-it)<br>
&emsp;1.1\. [Step 1: Bars behind the main menu](#step-1-bars-behind-the-main-menu)<br>
&emsp;1.2\. [Step 2: The same in code](#step-2-the-same-in-code)<br>
&emsp;1.3\. [Step 3: A radio that shows only its own sound](#step-3-a-radio-that-shows-only-its-own-sound)<br>
&emsp;1.4\. [Step 4: An electric line for a voice](#step-4-an-electric-line-for-a-voice)<br>
&emsp;1.5\. [Step 5: Tune the bars](#step-5-tune-the-bars)<br>
&emsp;1.6\. [Step 6: A lamp that pulses with the bass](#step-6-a-lamp-that-pulses-with-the-bass)<br>
2\. [Example](#example)<br>
3\. [Web](#web)<br>
4\. [Further](#further)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Use it

### Step 1: Bars behind the main menu

1. Add a `ColorRect` named `Bars` and give it a new `ShaderMaterial`.
2. In its field Shader choose New Shader. In the dialog choose Mode `CanvasItem` and Template `Audio Bars`.
3. In the material open Shader Parameters and set Audio Texture to New AudioSpectrumTexture.
4. Open the texture. Set Bus to `Music` and Width to `32`.

![The template menu](images/Audio-Spectrum-Texture/create-shader-templates.png)

The 2D view shows example bars at once. Run the game, and they follow the music. The inspector of the texture shows what it hears:

![The live preview in the inspector](images/Audio-Spectrum-Texture/inspector-live-preview-v2.png)

This is what the template writes. In a shader of your own, do not add the hint `source_color` to the texture, it would change the values. Red is both sides, green the left and blue the right one.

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

Choose the template `Audio Line` and switch the texture to the waveform. There, 0.5 is silence.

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

In the material, `thickness` and `glow` shape the line. `crackle` makes it tremble where the voice is loud.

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

## Example

![A radio and a menu that move to the sound](images/Audio-Spectrum-Texture/game-radio-and-menu-v2.png)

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
- The picture stays silent? [What Applies When](Class-AudioSpectrumTexture#what-applies-when) lists every reason and its message.
- It works on all platforms and with all renderers.
- Issue: [#928](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/928)

## Measurements

Debug build of the editor, headless, Ryzen 9 9900X, two builds, one start each. One run of `AudioEffectSpectrumAnalyzer` took 56 to 57 us.

| What | Expected | Measured |
|---|---|---|
| Frame with 1 texture | at most 2 runs of the analyzer | 1.22 and 1.58 runs, 70 and 88 us |
| Frame with 8 textures | at most 2 runs per texture | 1.01 and 1.33 runs per texture, 462 and 592 us |

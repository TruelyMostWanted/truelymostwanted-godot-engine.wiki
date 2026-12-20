# Audio Waveform

> [!IMPORTANT]
> **VERSION:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#749](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/749) [!773](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/773)

Show the waveform of a sound in a game or a tool: a music player, a voice-line review tool, a rhythm game seek bar.

- `AudioWaveform` is a `Control` that draws the waveform of an `AudioStream` or of the stream of an `AudioStreamPlayer` (2D, 3D).
- `AudioWaveformData` holds the min/max peaks; scripts can use it without drawing.
- `AudioWaveformTexture` is a `Texture2D` of the waveform for `TextureRect`, `Sprite2D`, button icons and materials.
- Godot's editor waveform (Inspector, Animation audio track) stays as it is; these classes are separate and work in exported games.
- Class reference: [Class-AudioWaveform](Class-AudioWaveform), [Class-AudioWaveformData](Class-AudioWaveformData), [Class-AudioWaveformTexture](Class-AudioWaveformTexture).

<!-- toc -->
**Contents**

1\. [Showing the waveform of a player](#showing-the-waveform-of-a-player)<br>
2\. [Reacting to a click](#reacting-to-a-click)<br>
3\. [Showing a part of the stream](#showing-a-part-of-the-stream)<br>
4\. [Reading the peaks without a control](#reading-the-peaks-without-a-control)<br>
5\. [Showing the waveform as a texture](#showing-the-waveform-as-a-texture)<br>
6\. [Behaviour](#behaviour)<br>
7\. [Theme](#theme)<br>
8\. [Platforms](#platforms)<br>
9\. [Test project](#test-project)
<!-- /toc -->

## Showing the waveform of a player

- Set `player` to an `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D`.
- The control draws the player's current stream and moves a playhead with its playback position.
- Without a player, set `stream` instead. When both are set, the player wins.

**GDScript**
```gdscript
var music := AudioStreamPlayer.new()
music.stream = load("res://music.ogg")
add_child(music)
var waveform := AudioWaveform.new()
waveform.custom_minimum_size = Vector2(400, 80)
add_child(waveform)
waveform.player = waveform.get_path_to(music)
```

**C#**
```csharp
var music = new AudioStreamPlayer();
music.Stream = GD.Load<AudioStream>("res://music.ogg");
AddChild(music);
var waveform = new AudioWaveform();
waveform.CustomMinimumSize = new Vector2(400, 80);
AddChild(waveform);
waveform.Player = waveform.GetPathTo(music);
```

**C++ (GDExtension)**
```cpp
AudioWaveform *waveform = memnew(AudioWaveform);
waveform->set_custom_minimum_size(Vector2(400, 80));
add_child(waveform);
waveform->set_player(waveform->get_path_to(music));
```

![An AudioWaveform control in a scene and its Inspector](images/Audio-Waveform/insp-audio-waveform.png)

## Reacting to a click

- A left click emits `position_clicked(time)` with the clicked time in seconds.
- With `seek_on_click` (on by default) the click also seeks a playing player (a stopped player does not move).

```gdscript
waveform.position_clicked.connect(func(time: float) -> void: print("Clicked at ", time, " s"))
```

```csharp
waveform.PositionClicked += (time) => GD.Print("Clicked at ", time, " s");
```

```cpp
waveform->connect("position_clicked", callable_mp(this, &MyPlayer::_on_position_clicked));
```

## Showing a part of the stream

- `start_time` and `end_time` (seconds) limit the drawn part; `end_time = 0` draws to the end.
- `mirror` draws the classic symmetric look.

```gdscript
waveform.start_time = 0.0
waveform.end_time = 0.5
waveform.mirror = true
```

```csharp
waveform.StartTime = 0.0f;
waveform.EndTime = 0.5f;
waveform.Mirror = true;
```

```cpp
waveform->set_start_time(0.0);
waveform->set_end_time(0.5);
waveform->set_mirror(true);
```

## Reading the peaks without a control

- `AudioWaveformData.create(stream, frames_per_peak = 20)` starts the generation and emits `generated` when done.
- `get_min(from, to)` and `get_max(from, to)` return the lowest and highest sample in a time range, from -1 to 1.
- Keep a reference while it generates; dropping the last one stops the generation.

```gdscript
var data := AudioWaveformData.create(music.stream)
if not data.is_ready():
	await data.generated
print("Length: ", data.get_length(), " s, loudest peak: ", data.get_max(0.0, data.get_length()))
```

```csharp
var data = AudioWaveformData.Create(music.Stream);
if (!data.IsReady())
{
    await ToSignal(data, AudioWaveformData.SignalName.Generated);
}
GD.Print("Length: ", data.GetLength(), " s, loudest peak: ", data.GetMax(0.0f, data.GetLength()));
```

```cpp
Ref<AudioWaveformData> data = AudioWaveformData::create(stream);
data->connect("generated", callable_mp(this, &MyTool::_on_generated));
```

## Showing the waveform as a texture

- `AudioWaveformTexture` draws the waveform into an image, like `NoiseTexture2D`: set `stream`, `width` and `height`.
- `mode`: `MODE_WAVEFORM` draws the peaks around a centre line, `MODE_VOLUME` the RMS volume as bars from the bottom.
- `channels`: `CHANNELS_MIXED` draws one waveform, `CHANNELS_SEPARATE` one band per channel (left on top).
- `color`, `background_color` (transparent by default), `start_time` and `end_time` (0 = up to the end) choose the look and the part.
- The stream decodes once in the background; `changed` is emitted when the image is ready. Other settings only draw again.
- A saved `.tres` keeps only the settings; the image is generated again on load.

```gdscript
var texture := AudioWaveformTexture.new()
texture.stream = music.stream
texture.width = 256
texture.height = 64
texture.mode = AudioWaveformTexture.MODE_VOLUME
texture.color = Color.ORANGE
var icon := TextureRect.new()
icon.texture = texture
add_child(icon)
await texture.changed
```

```csharp
var texture = new AudioWaveformTexture();
texture.Stream = music.Stream;
texture.Width = 256;
texture.Height = 64;
texture.Mode = AudioWaveformTexture.DrawMode.Volume;
texture.Color = Colors.Orange;
var icon = new TextureRect();
icon.Texture = texture;
AddChild(icon);
await ToSignal(texture, Resource.SignalName.Changed);
```

```cpp
Ref<AudioWaveformTexture> texture;
texture.instantiate();
texture->set_stream(stream);
texture->set_mode(AudioWaveformTexture::MODE_VOLUME);
texture->connect_changed(callable_mp(this, &MyTool::_on_texture_ready));
```

![An AudioWaveformTexture on a TextureRect, drawn in orange](images/Audio-Waveform/insp-audio-waveform-texture.png)

The same clip imported as WAV, MP3, Ogg Vorbis and Opus gives the same picture in all three views. The Inspector preview of the stream resource:

![The Inspector preview of a WAV, MP3, Ogg Vorbis and Opus stream](images/Audio-Waveform/inspector-all-formats.png)

The AudioWaveform control with each stream:

![An AudioWaveform control showing a WAV, MP3, Ogg Vorbis and Opus stream](images/Audio-Waveform/control-all-formats.png)

An AudioWaveformTexture with each stream:

![An AudioWaveformTexture showing a WAV, MP3, Ogg Vorbis and Opus stream](images/Audio-Waveform/texture-all-formats.png)

## Behaviour

- Each peak covers `frames_per_peak` frames (default 20). Memory: 6 bytes per peak (min, max and RMS per channel), about 13 KB per second at 44.1 kHz.
- The waveform fills in while it is generated.
- Streams without a length (`AudioStreamGenerator`, `AudioStreamMicrophone`, interactive streams) show the text "No waveform", without an error.
- The control follows the player each frame: a new stream on the player is drawn at once.

## Theme

| Item | Type | Use |
|---|---|---|
| `waveform_color` | Color | the waveform and the empty-state text |
| `played_color` | Color | the part before the playhead |
| `playhead_color` | Color | the playhead line |
| `background` | StyleBox | the background; its margins inset the waveform |

## Platforms

- Windows, Linux, macOS, Android, iOS: the generation runs in a `WorkerThreadPool` task.
- Web (single-threaded): the generation runs in slices of about 4 ms per frame, so a long stream fills in over several frames.
- Memory grows with the length: use `end_time`, a shorter clip or a larger `frames_per_peak` for long streams.
- `AudioWaveformTexture` without threads: the texture stays a placeholder until the stream is decoded, then the image is drawn on the main thread.

## Test project

- [`audio-waveform`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-waveform): `Example` and `Test` in GDScript and C#.

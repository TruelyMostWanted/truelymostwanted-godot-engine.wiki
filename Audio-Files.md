# Audio files

Audio files that are not imported (sounds and music in `user://`, a mod folder, an absolute path, raw files in a PCK) load through `ResourceLoader.load()`: `.wav` as `AudioStreamWAV`, `.ogg` as `AudioStreamOggVorbis`, `.mp3` as `AudioStreamMP3`. The resource cache, `exists()`, `get_resource_type()`, `load_threaded_request()` and path prefixes work for them; before, each class needed its own `load_from_file()`. WAV can also be saved. Which files the runtime loader takes and which stay with the importer: [Loader-Index](Loader-Index#load-runtime-files-next-to-imported-ones).

Full API: [AudioStreamWAV](Class-AudioStreamWAV), [AudioStreamOggVorbis](Class-AudioStreamOggVorbis), [AudioStreamMP3](Class-AudioStreamMP3).

<!-- toc -->
**Contents**

1\. [Load sounds and music at runtime](#load-sounds-and-music-at-runtime)<br>
2\. [Supported audio formats](#supported-audio-formats)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Load sounds and music at runtime

**GDScript**
```gdscript
var click := load("user://sounds/click.wav") as AudioStreamWAV
var music := load("user://music/theme.ogg") as AudioStreamOggVorbis   # or .mp3 as AudioStreamMP3
music.loop = true
$Music.stream = music
$Music.play()

# In the background:
ResourceLoader.load_threaded_request("user://music/level2.ogg", "AudioStreamOggVorbis")

# Save a WAV (8 or 16 bit).
var stream := AudioStreamWAV.new()
stream.format = AudioStreamWAV.FORMAT_16_BITS
stream.mix_rate = 44100
stream.data = recorded_pcm
var err := ResourceSaver.save(stream, "user://recordings/take1.wav")
```

**C#**
```csharp
var click = GD.Load<AudioStreamWav>("user://sounds/click.wav");
var music = GD.Load<AudioStreamOggVorbis>("user://music/theme.ogg");   // or .mp3 as AudioStreamMP3
music.Loop = true;
var player = GetNode<AudioStreamPlayer>("Music");
player.Stream = music;
player.Play();

ResourceLoader.LoadThreadedRequest("user://music/level2.ogg", "AudioStreamOggVorbis");

var stream = new AudioStreamWav { Format = AudioStreamWav.FormatEnum.Format16Bits, MixRate = 44100, Data = recordedPcm };
Error err = ResourceSaver.Save(stream, "user://recordings/take1.wav");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_ogg_vorbis.hpp>
#include <godot_cpp/classes/audio_stream_wav.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/resource_saver.hpp>

using namespace godot;

Ref<AudioStreamWAV> click = ResourceLoader::get_singleton()->load("user://sounds/click.wav");
Ref<AudioStreamOggVorbis> music = ResourceLoader::get_singleton()->load("user://music/theme.ogg");
if (music.is_valid()) {
	music->set_loop(true);
	player->set_stream(music);
	player->play();
}

Ref<AudioStreamWAV> stream;
stream.instantiate();
stream->set_format(AudioStreamWAV::FORMAT_16_BITS);
stream->set_mix_rate(44100);
stream->set_data(recorded_pcm);
Error err = ResourceSaver::get_singleton()->save(stream, "user://recordings/take1.wav");
```

## Supported audio formats

| Format | Class | Load | Save | Notes |
|---|---|---|---|---|
| WAV (`.wav`) | `AudioStreamWAV` | ✔ 8, 16, 24, 32-bit PCM and IEEE float, mono or stereo | ✔ `FORMAT_8_BITS`, `FORMAT_16_BITS` | Fully decoded into memory. `FORMAT_IMA_ADPCM` and `FORMAT_QOA` return `ERR_UNAVAILABLE`. Loop points and tags are not written. |
| Ogg Vorbis (`.ogg`) | `AudioStreamOggVorbis` | ✔ | ✘ (no encoder) | Stays compressed, decoded while playing. Only Vorbis; Opus and FLAC fail. |
| MP3 (`.mp3`) | `AudioStreamMP3` | ✔ | ✘ (no encoder) | Stays compressed, decoded while playing. `.mp1` and `.mp2` with `mp3_extra_formats=yes` (off by default). `get_length()` can include encoder delay and padding (a few ms). |

- **Import options:** the loaders use the importer defaults (WAV: no compression, loop points from the file, no trim; Ogg and MP3: `loop` off, no `bpm`). Set the properties after loading, or use `AudioStreamWAV.load_from_file(path, options)`.
- **Saving** a format without encoder fails; save as `.tres` or `.res` instead. `ResourceSaver.get_recognized_extensions(stream)` lists `wav` only for streams that can be written.

## Platforms

Works on Windows, Linux, macOS, Android, iOS.

- **Web**: Files only in `user://` (IndexedDB) and the PCK. Single-threaded export: `load_threaded_request()` loads on the main thread.

## Limitations

- WAV is read completely and decoded once; peak memory is about three times the PCM size for 16-bit files. Prefer Ogg Vorbis for long music, especially on the Web.
- No saver for Ogg Vorbis and MP3.

Issues: #102, #103, #104

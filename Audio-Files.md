# Audio files

Play music and sounds that the editor never imported: a player's own music folder, sounds of a mod, recordings in `user://`. `load()` reads `.wav`, `.ogg`, `.mp3` and `.opus` files at runtime, and `ResourceSaver.save()` writes WAV files.

To follow along, open the folder `audio-files/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/guides/audio-files): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`imported_tone.mp3`, `imported_tone.ogg`, `imported_tone.wav`, `kept_tone.mp3`, `kept_tone.ogg`, `kept_tone.opus`, `kept_tone.wav`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Play music from the player's folder](#play-music-from-the-players-folder)<br>
3\. [Save a recording as WAV](#save-a-recording-as-wav)<br>
4\. [Choose a format](#choose-a-format)<br>
5\. [Further](#further)
<!-- /toc -->

## How it works

Runtime loaders turn `.wav` into `AudioStreamWAV`, `.ogg` into `AudioStreamOggVorbis`, `.mp3` into `AudioStreamMP3` and `.opus` into `AudioStreamOpus`. Before, each class needed its own `load_from_file()`; now the cache, `exists()`, background loading and [path prefixes](Path-Prefixes) work as for any resource. The loaders use the importer's defaults (no loop for Ogg, MP3 and Opus); set properties such as `loop` after loading. Imported audio in `res://` keeps loading through the importer ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)).

Audio files in `res://` appear in the FileSystem dock and are imported as before. The runtime loaders add everything outside the project's imported files.

![FileSystem dock with .wav, .mp3, .ogg and .opus files](images/Audio-Files/filesystem-audio.png)

The Import dock options (here those of a WAV) apply to imported files only; a runtime load uses the importer's defaults.

![Import dock of a WAV file](images/Audio-Files/import-wav.png)

## Play music from the player's folder

**GDScript**
```gdscript
var music := load("user://music/theme.ogg") as AudioStreamOggVorbis
music.loop = true
$Music.stream = music
$Music.play()
```

**C#**
```csharp
var music = GD.Load<AudioStreamOggVorbis>("user://music/theme.ogg");
music.Loop = true;
var player = GetNode<AudioStreamPlayer>("Music");
player.Stream = music;
player.Play();
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamOggVorbis> music = ResourceLoader::get_singleton()->load("user://music/theme.ogg");
if (music.is_valid()) {
	music->set_loop(true);
	player->set_stream(music);
	player->play();
}
```

An `.mp3` loads the same way as `AudioStreamMP3`, an `.opus` as `AudioStreamOpus`. For long files, use `ResourceLoader.load_threaded_request()`.

## Save a recording as WAV

Fill an `AudioStreamWAV` with 8- or 16-bit PCM data and save it with the extension `.wav`.

**GDScript**
```gdscript
var stream := AudioStreamWAV.new()
stream.format = AudioStreamWAV.FORMAT_16_BITS
stream.mix_rate = 44100
stream.data = recorded_pcm
ResourceSaver.save(stream, "user://recordings/take1.wav")
```

**C#**
```csharp
var stream = new AudioStreamWav
{
    Format = AudioStreamWav.FormatEnum.Format16Bits,
    MixRate = 44100,
    Data = recordedPcm,
};
ResourceSaver.Save(stream, "user://recordings/take1.wav");
```

**C++ (GDExtension)**
```cpp
Ref<AudioStreamWAV> stream;
stream.instantiate();
stream->set_format(AudioStreamWAV::FORMAT_16_BITS);
stream->set_mix_rate(44100);
stream->set_data(recorded_pcm);
ResourceSaver::get_singleton()->save(stream, "user://recordings/take1.wav");
```

IMA ADPCM and QOA streams can't be written (`ERR_UNAVAILABLE`).

The editor's **Save As** dialog for an `AudioStreamWAV` offers only `.wav`; `.tres` and `.res` are not offered, because a stream has one file format. `AudioStreamMP3`, `AudioStreamOggVorbis` and `AudioStreamOpus` have no encoder, so the dialog offers nothing: **Save As** shows "has no file format that can be saved" instead. Generated streams (`AudioStreamGenerator`, `AudioStreamPlaylist`, `AudioStreamRandomizer`, `AudioStreamSynchronized`, `AudioStreamInteractive`) have no file format and keep `.tres` and `.res`. The importer's own files (`.sample`, `.mp3str`, `.oggvorbisstr`, `.oggopusstr` in `.godot/imported/`) are not affected.

## Choose a format

| Format | Load | Save | Memory |
|---|---|---|---|
| WAV | 8, 16, 24, 32-bit PCM and float, mono or stereo | 8 and 16 bit | fully decoded |
| Ogg Vorbis | yes (not FLAC) | no | compressed, decoded while playing |
| MP3 | yes | no | compressed, decoded while playing |
| Opus | yes, see [Opus Audio](Opus-Audio#load-at-runtime) | no | compressed, decoded while playing |

Use Ogg Vorbis for long music, WAV for short sounds.

## Further

**Platforms.** All platforms. On the Web, files come from `user://` (IndexedDB) and the PCK, and the single-threaded export loads background requests on the main thread. Prefer Ogg Vorbis there: WAV needs about three times its PCM size while it loads.

**Limits**

- Ogg Vorbis, MP3 and Opus can't be saved (no encoder).
- WAV loop points and tags are not written.
- `.mp1` and `.mp2` load only in a build with `mp3_extra_formats=yes`.

Class reference: [AudioStreamWAV](Class-AudioStreamWAV), [AudioStreamOggVorbis](Class-AudioStreamOggVorbis), [AudioStreamMP3](Class-AudioStreamMP3), [AudioStreamOpus](Class-AudioStreamOpus). See also [Opus Audio](Opus-Audio) and [Audio Mixer](Audio-Mixer).

Issues: #102, #103, #104, #199

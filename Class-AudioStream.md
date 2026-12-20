# AudioStream

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#363](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/363) [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322) [#505](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/505) [!761](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/761) [!510](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/510) [!506](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/506)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Base class for audio streams.

> This page lists only what this engine adds to `AudioStream`. Everything else is described in the official [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [album](#album)<br>
&emsp;4.2\. [album_artist](#album_artist)<br>
&emsp;4.3\. [artist](#artist)<br>
&emsp;4.4\. [comment](#comment)<br>
&emsp;4.5\. [composer](#composer)<br>
&emsp;4.6\. [copyright](#copyright)<br>
&emsp;4.7\. [cover](#cover)<br>
&emsp;4.8\. [cover_data](#cover_data)<br>
&emsp;4.9\. [disc_count](#disc_count)<br>
&emsp;4.10\. [disc_number](#disc_number)<br>
&emsp;4.11\. [genre](#genre)<br>
&emsp;4.12\. [subtitle_path](#subtitle_path)<br>
&emsp;4.13\. [title](#title)<br>
&emsp;4.14\. [track_count](#track_count)<br>
&emsp;4.15\. [track_number](#track_number)<br>
&emsp;4.16\. [year](#year)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [_get_bar_beats](#_get_bar_beats)<br>
&emsp;5.2\. [_get_beat_count](#_get_beat_count)<br>
&emsp;5.3\. [_get_bpm](#_get_bpm)<br>
&emsp;5.4\. [_get_length](#_get_length)<br>
&emsp;5.5\. [_get_parameter_list](#_get_parameter_list)<br>
&emsp;5.6\. [_get_stream_name](#_get_stream_name)<br>
&emsp;5.7\. [_get_tags](#_get_tags)<br>
&emsp;5.8\. [_has_loop](#_has_loop)<br>
&emsp;5.9\. [_instantiate_playback](#_instantiate_playback)<br>
&emsp;5.10\. [_is_monophonic](#_is_monophonic)<br>
&emsp;5.11\. [can_be_sampled](#can_be_sampled)<br>
&emsp;5.12\. [generate_sample](#generate_sample)<br>
&emsp;5.13\. [get_bitrate](#get_bitrate)<br>
&emsp;5.14\. [get_channel_count](#get_channel_count)<br>
&emsp;5.15\. [get_codec](#get_codec)<br>
&emsp;5.16\. [get_length](#get_length)<br>
&emsp;5.17\. [get_sample_rate](#get_sample_rate)<br>
&emsp;5.18\. [instantiate_playback](#instantiate_playback)<br>
&emsp;5.19\. [is_meta_stream](#is_meta_stream)<br>
&emsp;5.20\. [is_monophonic](#is_monophonic)<br>
&emsp;5.21\. [load_info](#load_info)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

Base class for audio streams. Audio streams are used for sound effects and music playback, and support WAV (via [AudioStreamWAV](Class-AudioStreamWAV)), Ogg (via [AudioStreamOggVorbis](Class-AudioStreamOggVorbis)), and MP3 (via [AudioStreamMP3](Class-AudioStreamMP3)) file formats.

Every stream also carries optional track information such as `title`, `artist`, `album` and `cover`. It is read from the tags of the audio file (ID3, RIFF INFO, Vorbis comments) when the file is loaded or imported, unless `ProjectSettings.audio/general/read_file_tags` is disabled. Use `load_info()` to read only the information of a file without loading its audio data. Empty strings and `0` mean unknown.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.0 | `String` | [album](#album) | `""` |
| 0.2.0 | `String` | [album_artist](#album_artist) | `""` |
| 0.2.0 | `String` | [artist](#artist) | `""` |
| 0.2.0 | `String` | [comment](#comment) | `""` |
| 0.2.0 | `String` | [composer](#composer) | `""` |
| 0.2.0 | `String` | [copyright](#copyright) | `""` |
| 0.2.0 | `Texture2D` | [cover](#cover) |  |
| 0.2.0 | `PackedByteArray` | [cover_data](#cover_data) | `PackedByteArray()` |
| 0.2.0 | `int` | [disc_count](#disc_count) | `0` |
| 0.2.0 | `int` | [disc_number](#disc_number) | `0` |
| 0.2.0 | `String` | [genre](#genre) | `""` |
| 0.2.0 | `String` | [subtitle_path](#subtitle_path) | `""` |
| 0.2.0 | `String` | [title](#title) | `""` |
| 0.2.0 | `int` | [track_count](#track_count) | `0` |
| 0.2.0 | `int` | [track_number](#track_number) | `0` |
| 0.2.0 | `int` | [year](#year) | `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `int` | [_get_bar_beats](#_get_bar_beats)() virtual const |
| Godot | `int` | [_get_beat_count](#_get_beat_count)() virtual const |
| Godot | `float` | [_get_bpm](#_get_bpm)() virtual const |
| Godot | `float` | [_get_length](#_get_length)() virtual const |
| Godot | `Dictionary[]` | [_get_parameter_list](#_get_parameter_list)() virtual const |
| Godot | `String` | [_get_stream_name](#_get_stream_name)() virtual const |
| 0.2.0 | `Dictionary` | [_get_tags](#_get_tags)() virtual const |
| Godot | `bool` | [_has_loop](#_has_loop)() virtual const |
| Godot | `AudioStreamPlayback` | [_instantiate_playback](#_instantiate_playback)() virtual required const |
| Godot | `bool` | [_is_monophonic](#_is_monophonic)() virtual const |
| Godot | `bool` | [can_be_sampled](#can_be_sampled)() const |
| Godot | `AudioSample` | [generate_sample](#generate_sample)() const |
| 0.2.0 | `int` | [get_bitrate](#get_bitrate)() const |
| 0.2.0 | `int` | [get_channel_count](#get_channel_count)() const |
| 0.2.0 | `String` | [get_codec](#get_codec)() const |
| Godot | `float` | [get_length](#get_length)() const |
| 0.2.0 | `int` | [get_sample_rate](#get_sample_rate)() const |
| Godot | `AudioStreamPlayback` | [instantiate_playback](#instantiate_playback)() |
| Godot | `bool` | [is_meta_stream](#is_meta_stream)() const |
| Godot | `bool` | [is_monophonic](#is_monophonic)() const |
| 0.2.0 | `AudioStream` | [load_info](#load_info)(path: `String`) static |

## Property Descriptions

### album
`String` **album** = `""`
- `void set_album(value: String)`
- `String get_album()`

The album this track belongs to. Read from ID3 `TALB`, RIFF `IPRD` or the Vorbis comment `ALBUM`. Empty if unknown.

### album_artist
`String` **album_artist** = `""`
- `void set_album_artist(value: String)`
- `String get_album_artist()`

The artist of the whole album, which can differ from `artist` on compilations. Read from ID3 `TPE2` or the Vorbis comment `ALBUMARTIST`. Empty if unknown.

### artist
`String` **artist** = `""`
- `void set_artist(value: String)`
- `String get_artist()`

The artist of this track. Read from ID3 `TPE1`, RIFF `IART` or the Vorbis comment `ARTIST`. Empty if unknown. Multiple values are joined with `", "`.

### comment
`String` **comment** = `""`
- `void set_comment(value: String)`
- `String get_comment()`

A free text comment. Read from ID3 `COMM` (the one without description is preferred), RIFF `ICMT` or the Vorbis comment `COMMENT` or `DESCRIPTION`. Empty if unknown.

### composer
`String` **composer** = `""`
- `void set_composer(value: String)`
- `String get_composer()`

The composer of this track. Read from ID3 `TCOM`, RIFF `IMUS` or the Vorbis comment `COMPOSER`. Empty if unknown.

### copyright
`String` **copyright** = `""`
- `void set_copyright(value: String)`
- `String get_copyright()`

The copyright notice. Read from ID3 `TCOP`, RIFF `ICOP` or the Vorbis comment `COPYRIGHT`. Empty if unknown.

### cover
`Texture2D` **cover**
- `void set_cover(value: Texture2D)`
- `Texture2D get_cover()`

The cover art of this track. If `cover_data` is set, the texture is decoded from it on the first access and then cached, so call this where the texture is needed (for example on the main thread). Setting a texture by hand clears `cover_data`, and the texture is then saved with the resource itself. `null` if there is no cover.

### cover_data
`PackedByteArray` **cover_data** = `PackedByteArray()`
- `void set_cover_data(value: PackedByteArray)`
- `PackedByteArray get_cover_data()`

The encoded cover image (PNG, JPEG or WebP bytes) as stored in the file. Read from the ID3 `APIC` frame (the front cover is preferred) or the Vorbis comment `METADATA_BLOCK_PICTURE`. Setting it clears the cached `cover`. Empty if there is no cover. Not shown in the inspector.

### disc_count
`int` **disc_count** = `0`
- `void set_disc_count(value: int)`
- `int get_disc_count()`

The total number of discs of the release. `0` if unknown. Read from the part after the slash of ID3 `TPOS` or from the Vorbis comments `DISCTOTAL` and `TOTALDISCS`.

### disc_number
`int` **disc_number** = `0`
- `void set_disc_number(value: int)`
- `int get_disc_number()`

The number of the disc this track is on. `0` if unknown. Read from ID3 `TPOS` or the Vorbis comment `DISCNUMBER`.

### genre
`String` **genre** = `""`
- `void set_genre(value: String)`
- `String get_genre()`

The genre of this track. Read from ID3 `TCON`, RIFF `IGNR` or the Vorbis comment `GENRE`. ID3 genre codes such as `"(17)"` or `"17"` are converted to their name (here `"Rock"`). Empty if unknown.

### subtitle_path
`String` **subtitle_path** = `""`
- `void set_subtitle_path(value: String)`
- `String get_subtitle_path()`

Path of the subtitle file for this stream: a `.srt`, `.vtt`, `.ttml`, `.dfxp`, `.ass`, `.ssa` or `.sbv` file, or a saved [Subtitle](Class-Subtitle) resource. The Inspector stores it as a `uid://` path if the file has a UID. This is only a path: a [SubtitlePlayer](Class-SubtitlePlayer) loads it when the stream plays.

The path is kept in the track information of the stream, which is allocated on first use, so streams without a subtitle path need no memory. `clear_track_info()` clears it too. Imported audio sets it with the import option `subtitle_path`.

### title
`String` **title** = `""`
- `void set_title(value: String)`
- `String get_title()`

The title of this track. Read from ID3 `TIT2` (or the ID3v1 tag), RIFF `INAM` or the Vorbis comment `TITLE`. Empty if unknown. To show a localized title, use it as a key, for example with `Object.tr()`.

### track_count
`int` **track_count** = `0`
- `void set_track_count(value: int)`
- `int get_track_count()`

The total number of tracks of the release. `0` if unknown. Read from the part after the slash of ID3 `TRCK` or from the Vorbis comments `TRACKTOTAL` and `TOTALTRACKS`.

### track_number
`int` **track_number** = `0`
- `void set_track_number(value: int)`
- `int get_track_number()`

The number of this track on the release. `0` if unknown. Read from ID3 `TRCK`, RIFF `ITRK` or the Vorbis comment `TRACKNUMBER`.

### year
`int` **year** = `0`
- `void set_year(value: int)`
- `int get_year()`

The release year. `0` if unknown. Read from ID3 `TYER` or `TDRC`, RIFF `ICRD` or the Vorbis comment `DATE` or `YEAR`.

## Method Descriptions

### _get_bar_beats
`int` **_get_bar_beats**() virtual const

Override this method to return the bar beats of this stream.

### _get_beat_count
`int` **_get_beat_count**() virtual const

Overridable method. Should return the total number of beats of this audio stream. Used by the engine to determine the position of every beat.

Ideally, the returned value should be based off the stream's sample rate ([`AudioStreamWAV.mix_rate`](https://docs.godotengine.org/en/latest/classes/class_audiostreamwav.html#class-audiostreamwav-property-mix-rate), for example).

### _get_bpm
`float` **_get_bpm**() virtual const

Overridable method. Should return the tempo of this audio stream, in beats per minute (BPM). Used by the engine to determine the position of every beat.

Ideally, the returned value should be based off the stream's sample rate ([`AudioStreamWAV.mix_rate`](https://docs.godotengine.org/en/latest/classes/class_audiostreamwav.html#class-audiostreamwav-property-mix-rate), for example).

### _get_length
`float` **_get_length**() virtual const

Override this method to customize the returned value of `get_length()`. Should return the length of this audio stream, in seconds.

### _get_parameter_list
`Dictionary[]` **_get_parameter_list**() virtual const

Return the controllable parameters of this stream. This array contains dictionaries with a property info description format (see `Object.get_property_list()`). Additionally, the default value for this parameter must be added tho each dictionary in "default_value" field.

### _get_stream_name
`String` **_get_stream_name**() virtual const

**Deprecated:** This method is not used by the engine..

Override this method to customize the name assigned to this audio stream.

### _get_tags
`Dictionary` **_get_tags**() virtual const

Override this method to customize the tags for this audio stream. Should return a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of strings with the tag as the key and its content as the value.

Commonly used tags include `title`, `artist`, `album`, `tracknumber`, and `date`.

### _has_loop
`bool` **_has_loop**() virtual const

Override this method to return `true` if this stream has a loop.

### _instantiate_playback
`AudioStreamPlayback` **_instantiate_playback**() virtual required const

Override this method to customize the returned value of `instantiate_playback()`. Should return a new [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) created when the stream is played (such as by an [AudioStreamPlayer](Class-AudioStreamPlayer)).

### _is_monophonic
`bool` **_is_monophonic**() virtual const

Override this method to customize the returned value of `is_monophonic()`. Should return `true` if this audio stream only supports one channel.

### can_be_sampled
`bool` **can_be_sampled**() const

**Experimental:** May change or be removed..

Returns if the current `AudioStream` can be used as a sample. Only static streams can be sampled.

### generate_sample
`AudioSample` **generate_sample**() const

**Experimental:** May change or be removed..

Generates an [AudioSample](https://docs.godotengine.org/en/stable/classes/class_audiosample.html) based on the current stream.

### get_bitrate
`int` **get_bitrate**() const

Returns the average bitrate of the audio data in bits per second, or `0` if unknown or not applicable (for example for generators). For [AudioStreamMP3](Class-AudioStreamMP3) the tag bytes are not counted.

### get_channel_count
`int` **get_channel_count**() const

Returns the number of channels of the audio data, or `0` if unknown or not applicable (for example for [AudioStreamGenerator](https://docs.godotengine.org/en/stable/classes/class_audiostreamgenerator.html), playlists or [AudioStreamMicrophone](https://docs.godotengine.org/en/stable/classes/class_audiostreammicrophone.html)).

### get_codec
`String` **get_codec**() const

Returns the name of the audio format: `"PCM"`, `"IMA ADPCM"` or `"QOA"` for [AudioStreamWAV](Class-AudioStreamWAV), `"MP3"`, `"Vorbis"` or `"Opus"`. Returns an empty string for streams without a file format, such as generators, playlists and the microphone.

### get_length
`float` **get_length**() const

Returns the length of the audio stream in seconds. If this stream is an [AudioStreamRandomizer](https://docs.godotengine.org/en/stable/classes/class_audiostreamrandomizer.html), returns the length of the last played stream. If this stream has an indefinite length (such as for [AudioStreamGenerator](https://docs.godotengine.org/en/stable/classes/class_audiostreamgenerator.html) and [AudioStreamMicrophone](https://docs.godotengine.org/en/stable/classes/class_audiostreammicrophone.html)), returns `0.0`.

### get_sample_rate
`int` **get_sample_rate**() const

Returns the sample rate of the audio data in Hz, or `0` if unknown or not applicable (for example for generators, playlists or [AudioStreamMicrophone](https://docs.godotengine.org/en/stable/classes/class_audiostreammicrophone.html)).

### instantiate_playback
`AudioStreamPlayback` **instantiate_playback**()

Returns a newly created [AudioStreamPlayback](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayback.html) intended to play this audio stream. Useful for when you want to extend `_instantiate_playback()` but call `instantiate_playback()` from an internally held AudioStream subresource. An example of this can be found in the source code for `AudioStreamRandomPitch::instantiate_playback`.

### is_meta_stream
`bool` **is_meta_stream**() const

Returns `true` if the stream is a collection of other streams, `false` otherwise.

### is_monophonic
`bool` **is_monophonic**() const

Returns `true` if this audio stream only supports one channel (*monophony*), or `false` if the audio stream supports two or more channels (*polyphony*).

### load_info
`AudioStream` **load_info**(path: `String`) static

Returns a stream of the matching class ([AudioStreamMP3](Class-AudioStreamMP3), [AudioStreamWAV](Class-AudioStreamWAV), [AudioStreamOggVorbis](Class-AudioStreamOggVorbis) or [AudioStreamOpus](Class-AudioStreamOpus), detected from the file content, not the extension) with the track information and the format values filled in, but **without any audio data**. Only the headers and tags are read (for MP3 the ID3v2 tag, the last 128 bytes and the first frame; for WAV the RIFF chunks, skipping the audio data; for Ogg the first pages and the last page for the length). This is much faster and uses less memory than loading the file, so it suits music libraries and playlists. The returned stream cannot be played, load the file for that.

If `path` is not a readable file (for example in an exported project, where only the imported resource exists), the resource is loaded with [`ResourceLoader.load()`](Class-ResourceLoader#load) instead, which contains the track information saved at import. Returns `null` and prints an error if the file is unknown or broken. The track information stays empty if `ProjectSettings.audio/general/read_file_tags` is `false`.

**GDScript**
```gdscript
for file in DirAccess.get_files_at("user://music"):
	var info = AudioStream.load_info("user://music/" + file)
	if info:
		print("%d. %s - %s" % [info.track_number, info.artist, info.title])
```

**C#**
```csharp
foreach (string file in DirAccess.GetFilesAt("user://music"))
{
	AudioStream info = AudioStream.LoadInfo("user://music/" + file);
	if (info != null)
	{
		GD.Print($"{info.TrackNumber}. {info.Artist} - {info.Title}");
	}
}
```

## Example

**GDScript**
```gdscript
var s := AudioStream.load_info("user://music/song.mp3")
print("%s - %s (%d:%02d)" % [s.artist, s.title, int(s.get_length()) / 60, int(s.get_length()) % 60])
$TextureRect.texture = s.cover
```

**C#**
```csharp
AudioStream s = AudioStream.LoadInfo("user://music/song.mp3");
GD.Print($"{s.Artist} - {s.Title}, track {s.TrackNumber}, {s.GetCodec()}");
GetNode<TextureRect>("TextureRect").Texture = s.Cover;
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

Ref<AudioStream> s = AudioStream::load_info("user://music/song.mp3");
UtilityFunctions::print(s->get_artist(), " - ", s->get_title(), ", track ", s->get_track_number());
```

## Guides

- [Guide: 363-feature-audio-stream-track-info](Audio-Track-Information)
- [Subtitle Player](Subtitle-Player)

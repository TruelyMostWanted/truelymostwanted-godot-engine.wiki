# Audio Stream Track Info

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#363](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/363) [!372](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/372) [!377](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/377) [!382](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/382)

Every `AudioStream` now carries the track information of its file: title, artist, album, track number, year, genre, a cover image and more, plus the format (sample rate, channels, bitrate, codec). The values come from the tags inside MP3, WAV, Ogg Vorbis and Opus files. With `AudioStream.load_info(path)` you read them without loading the audio, which is what a music library list needs.

To follow along, open the folder `audio-track-information/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/audio-track-information): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`night_drive.png`, `night_drive.wav`, `test/`).

<!-- toc -->
**Contents**

1\. [See the tags of a file](#see-the-tags-of-a-file)<br>
2\. [Edit the track information in the Inspector](#edit-the-track-information-in-the-inspector)<br>
3\. [Override a tag in the Import dock](#override-a-tag-in-the-import-dock)<br>
4\. [Read the tags from code](#read-the-tags-from-code)<br>
5\. [Music library list](#music-library-list)<br>
6\. [Now playing with cover](#now-playing-with-cover)<br>
7\. [Fields and groups](#fields-and-groups)<br>
8\. [Format getters](#format-getters)<br>
9\. [Where the tags come from](#where-the-tags-come-from)<br>
10\. [Runtime and import](#runtime-and-import)<br>
11\. [Playlists and wrapper streams](#playlists-and-wrapper-streams)<br>
12\. [Localized titles](#localized-titles)<br>
13\. [Platforms](#platforms)<br>
14\. [Limitations](#limitations)<br>
15\. [Measurements](#measurements)
<!-- /toc -->

## See the tags of a file

1. Copy an MP3, WAV, Ogg Vorbis or Opus file with tags into your project and select it in the **FileSystem** dock. Here `night_drive.wav`.

   ![FileSystem dock with night_drive.wav selected next to night_drive.png and night_drive.srt](images/Audio-Track-Information/filesystem-audio.png)

2. Look at the **Inspector**. Under the waveform, one line gives the format of the audio data (`QOA · 22050 Hz · Mono · 71 kbit/s`; for an MP3 it reads like `MP3 · 44100 Hz · Stereo · 320 kbit/s`). Below the format properties of the file type, the **AudioStream** category has the groups **Track**, **Release**, **Artwork** and **Notes** with the values the importer read from the tags, and the cover as a texture. The other properties of an imported file are read-only here, but the track fields and the cover can be edited (next step).

   ![Inspector of night_drive.wav: waveform and the format line, then the groups Track (title, artist, album, track and disc numbers), Release (year, genre, composer, copyright), Artwork with the cover, Notes with the comment and Subtitle Path](images/Audio-Track-Information/insp-audio-stream-tags.png)

## Edit the track information in the Inspector

For an imported file, the fields of the groups **Track**, **Release**, **Artwork** and **Notes** in the Inspector edit the import options `info/<field>` of the file, not the imported resource. So a change survives every reimport. A note under "This object is read-only." says so in the Inspector.

![Inspector of an imported WAV: the note that the track information can be edited, then the groups Track, Release, Artwork and Notes with editable fields, while the format properties of the file stay read-only](images/Audio-Track-Information/imported-inspector.png)

1. Select `night_drive.wav` in the FileSystem dock and type `Night Drive (Radio Edit)` into **Title**. The field gets a revert arrow: it now overrides the tag of the file. Its name gets a `(*)` until you save, and the editor marks the change as unsaved.
2. Drag `night_drive.png` from the FileSystem dock onto **Cover** to replace the cover of the file (import option `info/cover`). Only saved textures and image files work here. The override stores the UID of the image, so moving the image keeps it.
3. **Undo** (Ctrl+Z) takes back one change at a time, **Redo** (Ctrl+Shift+Z) brings it back. After a save, an undo brings back the previous value as an unsaved change; save again to write it.
4. Press **Save** (Ctrl+S). The editor writes the overrides into the `.import` files of all changed audio files and reimports them at once:

   ```ini
   [params]

   info/title="Night Drive (Radio Edit)"
   info/cover="uid://b3k8x2m5n7q1w"
   ```

5. To use the tag of the file again, clear the field (empty text or `0`) or press its revert arrow, and save. For the cover, clear it in its menu.

If the `.import` file cannot be written (read-only, locked), an error toast lists the files and the changes stay unsaved. Quitting without saving drops the changes, and so does moving or deleting the audio file before saving. Streams that are not imported (`.tres` files, streams built into a scene) have no import options; there the fields are edited directly, as for any other property.

## Override a tag in the Import dock

1. Select the file in the FileSystem dock and open the **Import** dock (next to the Scene dock).
2. Scroll to the group **Info**. **Read File Tags** off stores no track info at all; the other fields override the value from the file, and an empty text or `0` keeps the value from the file. Every field shows the value read from the file as gray placeholder text, so you can see what an empty field stands for; this includes the number fields (track, disc and year), which take a whole number. With several files selected, the placeholders are those of the first file. **Cover** takes the path of an image or texture that replaces the cover of the file. Type `Midnight Roads (Remastered)` into **Album**, for example.

   ![Import dock of night_drive.wav, Info group: the tags of the file (title Night Drive, artist Example Band, album Midnight Roads) are shown as placeholders in the empty fields](images/Audio-Track-Information/import-dock-info.png)

3. Press **Reimport**. The Inspector now shows the new album.

The overrides are stored in the `.import` file next to the audio, so they survive every re-import:

```ini
[params]

info/read_file_tags=true
info/title=""
info/artist=""
info/album="Midnight Roads (Remastered)"
info/album_artist=""
info/track_number=0
info/track_count=0
info/disc_number=0
info/disc_count=0
info/year=0
info/genre=""
info/composer=""
info/copyright=""
info/comment=""
info/cover=""
```

The Inspector writes the same options (previous section). Details of all options: [Runtime and import](#runtime-and-import).

## Read the tags from code

A normal `load()` gives the fields shown in the Inspector, with the audio. (`AudioStream.load_info(path)` gives the same fields without loading the audio, see the [library list](#music-library-list).)

**GDScript**
```gdscript
var s := load("res://music/night_drive.wav") as AudioStream
print("%s - %s (%s, %d)" % [s.artist, s.title, s.album, s.year])
print("%s, %d Hz, %d ch, %d kbit/s, %.1f s" % [s.get_codec(), s.get_sample_rate(), s.get_channel_count(), s.get_bitrate() / 1000, s.get_length()])
```

**C#**
```csharp
AudioStream s = GD.Load<AudioStream>("res://music/night_drive.wav");
GD.Print($"{s.Artist} - {s.Title} ({s.Album}, {s.Year})");
GD.Print($"{s.GetCodec()}, {s.GetSampleRate()} Hz, {s.GetChannelCount()} ch, {s.GetBitrate() / 1000} kbit/s, {s.GetLength():0.0} s");
```

**C++ (GDExtension)**
```cpp
Ref<AudioStream> s = ResourceLoader::get_singleton()->load("res://music/night_drive.wav");
UtilityFunctions::print(s->get_artist(), " - ", s->get_title(), " (", s->get_album(), ", ", s->get_year(), ")");
UtilityFunctions::print(s->get_codec(), ", ", s->get_sample_rate(), " Hz, ", s->get_channel_count(), " ch, ", s->get_bitrate() / 1000, " kbit/s, ", s->get_length(), " s");
```

Output (without the album override):

```text
Example Band - Night Drive (Midnight Roads, 2026)
QOA, 22050 Hz, 1 ch, 71 kbit/s, 2.0 s
```

The next two sections build on this: a music library list and a now-playing display with the cover.

## Music library list

Scan a folder, call `AudioStream.load_info()` for every file, sort by album, disc and track, and show "artist - title (m:ss)" in an `ItemList`. `load_info()` reads only the tags and headers, so a folder with hundreds of files lists quickly. Call `load()` for the one track the player picks.

**GDScript**
```gdscript
extends Control

@onready var list: ItemList = $ItemList
@onready var player: AudioStreamPlayer = $AudioStreamPlayer

var tracks: Array[Dictionary] = [] # { "path": String, "info": AudioStream }

func scan(dir: String) -> void:
	for file in DirAccess.get_files_at(dir):
		if not file.get_extension().to_lower() in ["mp3", "ogg", "opus", "wav"]:
			continue
		var path := dir.path_join(file)
		var info := AudioStream.load_info(path)
		if info != null:
			tracks.append({"path": path, "info": info})
	tracks.sort_custom(func(a, b):
		var x: AudioStream = a["info"]
		var y: AudioStream = b["info"]
		if x.album != y.album:
			return x.album < y.album
		if x.disc_number != y.disc_number:
			return x.disc_number < y.disc_number
		return x.track_number < y.track_number)
	list.clear()
	for t in tracks:
		var s: AudioStream = t["info"]
		var length := int(s.get_length())
		list.add_item("%s - %s (%d:%02d)" % [s.artist, s.title, length / 60, length % 60])

func _on_item_list_item_activated(index: int) -> void:
	player.stream = load(tracks[index]["path"]) # the real stream, with audio
	player.play()
```

**C#**
```csharp
using System.Collections.Generic;
using System.Linq;
using Godot;

public partial class Library : Control
{
	private ItemList _list;
	private AudioStreamPlayer _player;
	private List<(string Path, AudioStream Info)> _tracks = new();

	public override void _Ready()
	{
		_list = GetNode<ItemList>("ItemList");
		_player = GetNode<AudioStreamPlayer>("AudioStreamPlayer");
		_list.ItemActivated += OnItemActivated;
	}

	public void Scan(string dir)
	{
		foreach (string file in DirAccess.GetFilesAt(dir))
		{
			string ext = file.GetExtension().ToLower();
			if (ext != "mp3" && ext != "ogg" && ext != "opus" && ext != "wav")
				continue;
			string path = dir.PathJoin(file);
			AudioStream info = AudioStream.LoadInfo(path);
			if (info != null)
				_tracks.Add((path, info));
		}
		_tracks = _tracks
			.OrderBy(t => t.Info.Album)
			.ThenBy(t => t.Info.DiscNumber)
			.ThenBy(t => t.Info.TrackNumber)
			.ToList();
		_list.Clear();
		foreach (var (_, s) in _tracks)
		{
			int length = (int)s.GetLength();
			_list.AddItem($"{s.Artist} - {s.Title} ({length / 60}:{length % 60:00})");
		}
	}

	private void OnItemActivated(long index)
	{
		_player.Stream = GD.Load<AudioStream>(_tracks[(int)index].Path);
		_player.Play();
	}
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/classes/audio_stream_player.hpp>
#include <godot_cpp/classes/dir_access.hpp>
#include <godot_cpp/classes/item_list.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

#include <algorithm>
#include <vector>

using namespace godot;

struct Track {
	String path;
	Ref<AudioStream> info;
};

std::vector<Track> tracks;

void scan(const String &p_dir, ItemList *p_list) {
	PackedStringArray exts = String("mp3,ogg,opus,wav").split(",");
	PackedStringArray files = DirAccess::get_files_at(p_dir);
	for (int i = 0; i < files.size(); i++) {
		if (!exts.has(files[i].get_extension().to_lower())) {
			continue;
		}
		String path = p_dir.path_join(files[i]);
		Ref<AudioStream> info = AudioStream::load_info(path);
		if (info.is_valid()) {
			tracks.push_back({ path, info });
		}
	}
	std::sort(tracks.begin(), tracks.end(), [](const Track &a, const Track &b) {
		if (a.info->get_album() != b.info->get_album()) {
			return a.info->get_album() < b.info->get_album();
		}
		if (a.info->get_disc_number() != b.info->get_disc_number()) {
			return a.info->get_disc_number() < b.info->get_disc_number();
		}
		return a.info->get_track_number() < b.info->get_track_number();
	});
	p_list->clear();
	for (const Track &t : tracks) {
		int length = (int)t.info->get_length();
		String secs = String::num_int64(length % 60).lpad(2, "0");
		p_list->add_item(t.info->get_artist() + " - " + t.info->get_title() + " (" + String::num_int64(length / 60) + ":" + secs + ")");
	}
}

void play(int p_index, AudioStreamPlayer *p_player) {
	p_player->set_stream(ResourceLoader::get_singleton()->load(tracks[p_index].path));
	p_player->play();
}
```

## Now playing with cover

Show the cover and the text of the stream that plays. `cover` is `null` when the file has no picture, so keep a fallback image. The cover is decoded on the first read and then cached.

**GDScript**
```gdscript
extends Control

@export var fallback_cover: Texture2D

@onready var player: AudioStreamPlayer = $AudioStreamPlayer
@onready var cover_rect: TextureRect = $Cover
@onready var label: Label = $Label

func show_track(path: String) -> void:
	var stream: AudioStream = load(path)
	player.stream = stream
	player.play()
	cover_rect.texture = stream.cover if stream.cover != null else fallback_cover
	label.text = "%s\n%s - %s" % [stream.title, stream.artist, stream.album]
```

**C#**
```csharp
using Godot;

public partial class NowPlaying : Control
{
	[Export] public Texture2D FallbackCover;

	public void ShowTrack(string path)
	{
		var player = GetNode<AudioStreamPlayer>("AudioStreamPlayer");
		var coverRect = GetNode<TextureRect>("Cover");
		var label = GetNode<Label>("Label");

		AudioStream stream = GD.Load<AudioStream>(path);
		player.Stream = stream;
		player.Play();
		coverRect.Texture = stream.Cover ?? FallbackCover;
		label.Text = $"{stream.Title}\n{stream.Artist} - {stream.Album}";
	}
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/classes/audio_stream_player.hpp>
#include <godot_cpp/classes/label.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/texture2d.hpp>
#include <godot_cpp/classes/texture_rect.hpp>

using namespace godot;

void show_track(const String &p_path, AudioStreamPlayer *p_player, TextureRect *p_cover_rect, Label *p_label, const Ref<Texture2D> &p_fallback) {
	Ref<AudioStream> stream = ResourceLoader::get_singleton()->load(p_path);
	p_player->set_stream(stream);
	p_player->play();
	Ref<Texture2D> cover = stream->get_cover();
	p_cover_rect->set_texture(cover.is_valid() ? cover : p_fallback);
	p_label->set_text(stream->get_title() + "\n" + stream->get_artist() + " - " + stream->get_album());
}
```

## Fields and groups

All fields are plain properties on `AudioStream`. Empty strings and `0` mean unknown. The Inspector lists them in the groups Track, Release, Artwork and Notes, as [shown above](#see-the-tags-of-a-file).

- **Track:** `title`, `artist`, `album` and `album_artist` (text), `track_number`, `track_count`, `disc_number` and `disc_count` (numbers).
- **Release:** `year` (number), `genre` and `composer`, `copyright` (text). ID3 genre codes like `(17)` or `17` become `Rock`.
- **Artwork:** `cover`, a `Texture2D` decoded on first read and then cached; a texture you set by hand is saved itself. `cover_data` holds the encoded PNG, JPEG or WebP bytes from the file and is not shown in the Inspector.
- **Notes:** `comment`, multiline text.

A stream without tags pays 8 bytes, one pointer. The values live in one struct that is allocated on first use.

## Format getters

Read-only values of the audio format. Streams without a codec (generators, playlists, microphone) return `0` and `""`.

- `get_sample_rate()`: Hz
- `get_channel_count()`: Channels
- `get_bitrate()`: Bits per second, the average. For MP3 the tag bytes are not counted.
- `get_codec()`: `"PCM"`, `"IMA ADPCM"`, `"QOA"` (WAV), `"MP3"`, `"Vorbis"`, `"Opus"`
- `get_length()`: Seconds (existing method)

**GDScript**
```gdscript
var s := AudioStream.load_info("user://music/song.ogg")
print("%s, %d Hz, %d ch, %d kbit/s" % [s.get_codec(), s.get_sample_rate(), s.get_channel_count(), s.get_bitrate() / 1000])
```

**C#**
```csharp
AudioStream s = AudioStream.LoadInfo("user://music/song.ogg");
GD.Print($"{s.GetCodec()}, {s.GetSampleRate()} Hz, {s.GetChannelCount()} ch, {s.GetBitrate() / 1000} kbit/s");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

Ref<AudioStream> s = AudioStream::load_info("user://music/song.ogg");
UtilityFunctions::print(s->get_codec(), ", ", s->get_sample_rate(), " Hz, ", s->get_channel_count(), " ch, ", s->get_bitrate() / 1000, " kbit/s");
```

## Where the tags come from

| Format | Source |
|---|---|
| MP3 | ID3v2.3 and 2.4 (`TIT2`, `TPE1`, `TALB`, `TPE2`, `TRCK`, `TPOS`, `TYER`/`TDRC`, `TCON`, `TCOM`, `TCOP`, `COMM`, `APIC`). ID3v1 and v1.1 as fallback, ID3v2 wins. |
| WAV | RIFF `LIST`/`INFO` (`INAM`, `IART`, `IPRD`, `ITRK`/`IPRT`, `ICRD`, `IGNR`, `ICMT`, `ICOP`, `IMUS`) and an `id3 ` chunk (read like MP3). |
| Ogg Vorbis, Opus | Vorbis comments (`TITLE`, `ARTIST`, `ALBUM`, `ALBUMARTIST`, `TRACKNUMBER`, `TRACKTOTAL`, `DISCNUMBER`, `DISCTOTAL`, `DATE`, `GENRE`, `COMPOSER`, `COPYRIGHT`, `COMMENT`) and `METADATA_BLOCK_PICTURE` for the cover. The `tags` dictionary stays as the raw view. |

Details for MP3: `TRCK` and `TPOS` can be `n/total`. For `COMM`, the frame without a description wins. For `APIC`, the front cover is preferred. Several values in one frame (ID3v2.4) are joined with `, `. The text encodings ISO-8859-1, UTF-8, UTF-16 with BOM and UTF-16BE work.

## Runtime and import

**At runtime**, `load_from_buffer()`, `load_from_file()` and `load("/path/to/x.mp3")` read the tags from the same bytes. There is no second file access. Turn it off with the project setting `audio/general/read_file_tags` (default on).

**At import**, the importers for MP3, WAV, Ogg Vorbis and Opus read the tags once and save them in the imported resource. The Import dock has a group `info/` (see the [screenshot](#override-a-tag-in-the-import-dock)):

- `info/read_file_tags`: `false` stores no track info at all.
- `info/title`, `artist`, `album`, `album_artist`, `genre`, `composer`, `copyright`, `comment`: Override text. Empty keeps the value from the file.
- `info/track_number`, `track_count`, `disc_number`, `disc_count`, `year`: Override number, typed as text in the Import dock so it can show the file value as placeholder. Empty or `0` keeps the value from the file; text that is not a whole number prints a warning on import and keeps the value from the file. An integer stored by the Inspector or an older `.import` file works too.
- `info/cover`: Path or `uid://` of an image (`.png`, `.jpg`, `.webp`, `.svg`, `.bmp`, `.tga`) or a `Texture2D` resource that replaces the cover. A PNG, JPEG or WebP file is stored as it is in `cover_data`. SVG, BMP and TGA files are decoded (also in `--headless --import`) and textures read from their image, both stored as PNG. Empty keeps the cover of the file.

Overrides live in the `.import` file, so they survive re-imports. The Inspector edits them too ([Edit the track information in the Inspector](#edit-the-track-information-in-the-inspector)).

**GDScript**
```gdscript
var s := AudioStream.load_info("res://music/theme.mp3")
print(s.title, " by ", s.artist)
```

**C#**
```csharp
AudioStream s = AudioStream.LoadInfo("res://music/theme.mp3");
GD.Print($"{s.Title} by {s.Artist}");
```

**C++ (GDExtension)**
```cpp
Ref<AudioStream> s = AudioStream::load_info("res://music/theme.mp3");
UtilityFunctions::print(s->get_title(), " by ", s->get_artist());
```

## Playlists and wrapper streams

`AudioStreamPlaylist`, `AudioStreamRandomizer`, `AudioStreamInteractive` and `AudioStreamSynchronized` have the same fields. Set them by hand, for example a playlist as an album with a title and a cover. Nothing is copied from the streams inside.

**GDScript**
```gdscript
var album := AudioStreamPlaylist.new()
album.title = "Night Drive"
album.artist = "Example Band"
album.year = 2026
album.cover = preload("res://art/night_drive.png")
```

**C#**
```csharp
var album = new AudioStreamPlaylist
{
	Title = "Night Drive",
	Artist = "Example Band",
	Year = 2026,
	Cover = GD.Load<Texture2D>("res://art/night_drive.png"),
};
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_playlist.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/classes/texture2d.hpp>

using namespace godot;

Ref<AudioStreamPlaylist> album;
album.instantiate();
album->set_title("Night Drive");
album->set_artist("Example Band");
album->set_year(2026);
album->set_cover(ResourceLoader::get_singleton()->load("res://art/night_drive.png"));
```

## Localized titles

The title is a normal string, so use it as a translation key. A title without a translation is shown as it is.

**GDScript**
```gdscript
label.text = tr(stream.title) # or TextLocalizationServer.translate(stream.title)
```

**C#**
```csharp
label.Text = TextLocalizationServer.Translate(stream.Title);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>

using namespace godot;

Variant loc = Engine::get_singleton()->call("get_singleton", "TextLocalizationServer");
p_label->set_text(loc.call("translate", stream->get_title()));
```

## Platforms

Parsing is plain C++ on bytes, with no threads and no OS API.

| Platform | Support | Notes |
|---|---|---|
| Windows | Yes | |
| Linux | Yes | |
| macOS | Yes | |
| Android | Yes | Arbitrary paths depend on storage access. |
| iOS | Yes | Arbitrary paths depend on the sandbox. |
| Web | Yes | Files only in `user://` and the PCK. |

Exported games get the tags from the import, so the source files do not need to ship.

## Limitations

- ID3v2.2 (3-character frame IDs, old iTunes files) is not read. ID3v1 is still used as fallback.
- Only one picture per file is read.
- The audio file is not reimported when the image of `info/cover` changes. Reimport it by hand.
- `load_info()` needs a readable file. In an exported project the source files are usually not in the PCK, so it falls back to `load()` of the imported resource and loads the audio.
- A stream from `load_info()` has no audio data and cannot be played. Use `load()`.
- The cover is decoded on the first read of `cover`. Read it where you need the texture. The main thread is fine.

Class reference: [AudioStream](Class-AudioStream), [AudioStreamMP3](Class-AudioStreamMP3), [AudioStreamWAV](Class-AudioStreamWAV), [AudioStreamOggVorbis](Class-AudioStreamOggVorbis), [AudioStreamOpus](Class-AudioStreamOpus).

Issues: #363, #505

## Measurements

Windows 11, editor build, 2026-11-27. 100 generated MP3 files (ID3v2.3 tag with a 500×500 JPEG cover, 40 audio frames each), 2 runs. Script: `truelymostwanted-godot-engine-testing/unit-test-projects/audio-track-information/scripts/gd/measure_track_info.gd`.

| Measurement | Run 1 (ms per file) | Run 2 (ms per file) |
|---|---|---|
| `AudioStreamMP3.load_from_file()`, `read_file_tags` on | 0.443 | 0.425 |
| `AudioStreamMP3.load_from_file()`, `read_file_tags` off | 0.319 | 0.314 |
| `AudioStream.load_info()` (no audio data) | 0.344 | 0.358 |
| First `cover` access (JPEG decode, 500×500) | 1.956 | 1.963 |

| Memory | Value |
|---|---|
| `sizeof(AudioStream)` | 600 bytes, of which 8 bytes are the new pointer to the track information |
| Stream without tags (sound effects) | +8 bytes; the track information is only allocated when a field is set |

- **Reading tags costs about 0.1 ms per file**, mostly copying the embedded cover bytes. The cover is only decoded when you access it, so a list of 100 tracks loads in about 40 ms without decoding a single picture.
- **`load_info()`** skips the audio data. With these short test files it is about as fast as a full load; with real songs (several MB of audio) the difference grows with the file size.

# Subtitles

Show subtitles and closed captions for voice lines, cutscenes and videos. A `Subtitle` resource is a timed list of texts, loaded from SubRip (`.srt`) files or edited in the Inspector, and `SubtitleServer` plays it on a track and tells you which text is visible, frame by frame.

To follow along, open the folder `subtitles/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/subtitles): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`broadcast.ttml`, `fansub.ass`, `interview.vtt`, `video_editor_export.srt`, `village_story.tres`, `voice.tres`, `youtube.sbv`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Loading a SubRip file](#loading-a-subrip-file)<br>
3\. [Subtitle formats](#subtitle-formats)<br>
4\. [Editing in the Inspector](#editing-in-the-inspector)<br>
5\. [Creating subtitles in code](#creating-subtitles-in-code)<br>
6\. [Playing subtitles with a voice line](#playing-subtitles-with-a-voice-line)<br>
7\. [Following the track](#following-the-track)<br>
8\. [Following the player's settings](#following-the-players-settings)<br>
9\. [Translating subtitles](#translating-subtitles)<br>
10\. [Checking a subtitle](#checking-a-subtitle)<br>
11\. [Further](#further)
<!-- /toc -->

## How it works

A subtitle knows nothing about audio or video. It is a list of `SubtitleSegment`s, each with a start time, an end time, a text and a kind (dialog, narration, sound, reaction, music, lyrics, on-screen text). Anything that has a time can drive it: the playback position of an `AudioStreamPlayer` or a `VideoStreamPlayer`, an `AnimationPlayer`, a script, or the track's own clock.

The text of a segment has no decoration: a sound is stored as `Applause` and shown as `[Applause]`. This keeps translations clean, and players can turn closed captions (sounds, reactions, music) off while keeping speech.

## Loading a SubRip file

Put an `.srt` file into the project and load it like any resource. It also loads from `user://`, packs and path prefixes. Formatting tags (`<i>`, `<b>`, `<u>`, `<font>`, `{\an8}`) are removed; a text fully in brackets becomes a sound, a text between music notes becomes music, a leading name in capitals (`GUARD: Who is there?`) becomes the speaker, and a text fully in italics is marked as off-screen.

Video editors often start their timeline at `01:00:00`. Set `time_offset` to `-3600` for such files; the Inspector suggests it.

![Inspector of a SubRip file exported from a video editor: six segments, the hint "The first segment starts after one hour" and the button "Set Time Offset to -01:00:00"](images/Subtitles/insp-srt-offset-hint.png)

**GDScript**
```gdscript
var subtitle: Subtitle = load("res://dialog/intro.srt")
subtitle.time_offset = -3600.0
for segment in subtitle.segments:
	print(segment.start_time, " ", segment.text)
```

**C#**
```csharp
var subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
subtitle.TimeOffset = -3600.0;
foreach (SubtitleSegment segment in subtitle.Segments)
{
    GD.Print(segment.StartTime, " ", segment.Text);
}
```

**C++ (GDExtension)**
```cpp
Ref<Subtitle> subtitle = ResourceLoader::get_singleton()->load("res://dialog/intro.srt");
subtitle->set_time_offset(-3600.0);
TypedArray<SubtitleSegment> segments = subtitle->get_segments();
for (int i = 0; i < segments.size(); i++) {
    Ref<SubtitleSegment> segment = segments[i];
    UtilityFunctions::print(segment->get_start_time(), " ", segment->get_text());
}
```

## Subtitle formats

Video editors, web players and subtitle tools exchange subtitles in a handful of text formats. All of them load as `Subtitle` with `load()` and save with `ResourceSaver.save()`; the extension picks the format. There is one `Subtitle` class for all of them, not one class per format: every format describes the same data (times, text, speaker, italics, top placement).

| Format | Extensions | Used by | Speaker | Italics (`off_screen`) | Top (`placement`) |
|---|---|---|---|---|---|
| SubRip | `.srt` | almost everything: video editors, players, social media | `NAME:` in capitals | `<i>` | `{\an8}` |
| WebVTT | `.vtt` | HTML5 video, YouTube, Vimeo, video editors | `<v Name>` | `<i>` | `line:0` |
| TTML / DFXP | `.ttml`, `.dfxp` | broadcasters, streaming services, video editors | `NAME:` in capitals | `tts:fontStyle="italic"` | — |
| Advanced SubStation Alpha | `.ass` (`.ssa` is read too) | subtitle editors such as Aegisub | `Name` field | `{\i1}` | `{\an8}` |
| YouTube SBV | `.sbv` | YouTube Studio | `NAME:` in capitals | — | — |

Sounds in brackets and music between notes are recognized in every format. TTML times can be clock times, frames (`ttp:frameRate`), offsets such as `1.5s`, `1500ms` or `90f`, ticks, or `dur`; `xml:lang` becomes `language`.

![Inspector of a WebVTT file: the speakers Host and Guest come from voice tags, [Applause] from the text](images/Subtitles/insp-webvtt-interview.png)

**GDScript**
```gdscript
var subtitle: Subtitle = load("res://dialog/interview.vtt")
ResourceSaver.save(subtitle, "user://interview.ass") # Same segments as Advanced SubStation Alpha.
var ttml := subtitle.to_text(Subtitle.FORMAT_TTML)
```

**C#**
```csharp
var subtitle = GD.Load<Subtitle>("res://dialog/interview.vtt");
ResourceSaver.Save(subtitle, "user://interview.ass");
string ttml = subtitle.ToText(Subtitle.Format.Ttml);
```

**C++ (GDExtension)**
```cpp
Ref<Subtitle> subtitle = ResourceLoader::get_singleton()->load("res://dialog/interview.vtt");
ResourceSaver::get_singleton()->save(subtitle, "user://interview.ass");
String ttml = subtitle->to_text(Subtitle::FORMAT_TTML);
```

## Editing in the Inspector

A `Subtitle` shows its segments as a table under the class header: start time and the text as the player sees it. Hover a row for end time, duration and kind; double-click it to edit the segment. Rows with problems are highlighted (invalid times, empty text, overlaps, more than 20 characters per second). **Add Segment** adds a two-second segment after the last one, **Sort by Time** sorts the list; both can be undone. Save as `.tres` to keep every property (speaker, kind, placement, translation context), or as `.srt` to share the file with video tools. Saving to a subtitle file writes the times with `time_offset` applied (the Inspector notes this), and SubRip leaves out segments without text.

![Inspector of a Subtitle with eight segments of every kind: narration, dialog with speaker, sound in brackets, reaction, music and lyrics between notes, on-screen text](images/Subtitles/insp-subtitle-table.png)

## Creating subtitles in code

**GDScript**
```gdscript
var subtitle := Subtitle.new()
var line := SubtitleSegment.new()
line.start_time = 1.5
line.end_time = 4.0
line.text = "Who is there?"
line.speaker = &"guard"
subtitle.add_segment(line)

var knock := SubtitleSegment.new()
knock.start_time = 0.5
knock.end_time = 1.5
knock.text = "Knocking"
knock.kind = SubtitleSegment.KIND_SOUND
subtitle.add_segment(knock) # Inserted before the line: the list stays sorted.

ResourceSaver.save(subtitle, "user://door.srt")
```

**C#**
```csharp
var subtitle = new Subtitle();
subtitle.AddSegment(new SubtitleSegment { StartTime = 1.5, EndTime = 4.0, Text = "Who is there?", Speaker = "guard" });
subtitle.AddSegment(new SubtitleSegment { StartTime = 0.5, EndTime = 1.5, Text = "Knocking", Kind = SubtitleSegment.KindEnum.Sound });
ResourceSaver.Save(subtitle, "user://door.srt");
```

**C++ (GDExtension)**
```cpp
Ref<Subtitle> subtitle;
subtitle.instantiate();
Ref<SubtitleSegment> line;
line.instantiate();
line->set_start_time(1.5);
line->set_end_time(4.0);
line->set_text("Who is there?");
line->set_speaker("guard");
subtitle->add_segment(line);
ResourceSaver::get_singleton()->save(subtitle, "user://door.srt");
```

## Playing subtitles with a voice line

`SubtitleServer.play()` starts a track and returns its ID. Pass a time source, a `Callable` that returns seconds, to follow a player exactly, also when it is paused or its pitch changes. `text_changed` carries the text of all visible segments of a track, one per line: connect it to a label.

**GDScript**
```gdscript
func _ready() -> void:
	SubtitleServer.text_changed.connect(_on_subtitle_text_changed)
	var subtitle: Subtitle = load("res://dialog/intro.srt")
	SubtitleServer.play(subtitle, $Voice.get_playback_position)
	$Voice.play()

func _on_subtitle_text_changed(_track_id: int, text: String) -> void:
	$SubtitleLabel.text = text
```

**C#**
```csharp
public override void _Ready()
{
    SubtitleServer.TextChanged += (trackId, text) => GetNode<Label>("SubtitleLabel").Text = text;
    var voice = GetNode<AudioStreamPlayer>("Voice");
    var subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
    SubtitleServer.Play(subtitle, Callable.From(() => (double)voice.GetPlaybackPosition()));
    voice.Play();
}
```

**C++ (GDExtension)**
```cpp
void MyScene::_ready() {
    SubtitleServer *server = SubtitleServer::get_singleton();
    server->connect("text_changed", callable_mp(this, &MyScene::_on_subtitle_text_changed));
    AudioStreamPlayer *voice = get_node<AudioStreamPlayer>("Voice");
    server->play(ResourceLoader::get_singleton()->load("res://dialog/intro.srt"), Callable(voice, "get_playback_position"));
    voice->play();
}

void MyScene::_on_subtitle_text_changed(int p_track_id, const String &p_text) {
    get_node<Label>("SubtitleLabel")->set_text(p_text);
}
```

With a `RichTextLabel`, use `segment_started` and `SubtitleServer.get_display_text(subtitle, segment, true)`: brackets are escaped and narration and off-screen voices are put in italics.

## Following the track

The signals come on the main thread, in this order within a frame: `segment_ended`, `segment_started`, `text_changed`, then `track_finished`.

| Signal | When |
|---|---|
| `track_started` | `play()` started a track, before its first segments |
| `segment_started` / `segment_ended` | a segment becomes visible / disappears |
| `text_changed` | the visible text of a track changed (empty when nothing is visible) |
| `track_paused` / `track_resumed` | `pause()` / `resume()` |
| `track_seeked` | `seek()`, or the time source jumped backwards |
| `track_finished` | the time passed the end of the subtitle |
| `track_canceled` | `stop()`, `stop_all()`, or the object of the time source was freed |

Without a time source, a track has its own clock that runs in real time and can be paused and moved:

**GDScript**
```gdscript
var track_id := SubtitleServer.play(subtitle) # Own clock from 0.
SubtitleServer.seek(track_id, 12.0)
SubtitleServer.pause(track_id)
SubtitleServer.resume(track_id)
SubtitleServer.stop(track_id)
```

**C#**
```csharp
int trackId = SubtitleServer.Play(subtitle);
SubtitleServer.Seek(trackId, 12.0);
SubtitleServer.Pause(trackId);
SubtitleServer.Resume(trackId);
SubtitleServer.Stop(trackId);
```

**C++ (GDExtension)**
```cpp
int track_id = SubtitleServer::get_singleton()->play(subtitle);
SubtitleServer::get_singleton()->seek(track_id, 12.0);
SubtitleServer::get_singleton()->stop(track_id);
```

## Following the player's settings

`SubtitleServer.enabled` hides all segments, `captions_enabled` hides sounds, reactions, music and lyrics but keeps speech. Both update running tracks at once. Connect them to the accessibility settings:

**GDScript**
```gdscript
SubtitleServer.enabled = AccessibilitySettingsServer.is_subtitles_enabled()
AccessibilitySettingsServer.subtitles_enabled_changed.connect(func(enabled: bool):
	SubtitleServer.enabled = enabled)
```

**C#**
```csharp
SubtitleServer.Enabled = AccessibilitySettingsServer.IsSubtitlesEnabled();
AccessibilitySettingsServer.SubtitlesEnabledChanged += enabled => SubtitleServer.Enabled = enabled;
```

**C++ (GDExtension)**
```cpp
SubtitleServer::get_singleton()->set_enabled(AccessibilitySettingsServer::get_singleton()->is_subtitles_enabled());
```

## Translating subtitles

Two ways, both with Godot's localization:

- **One file per language**: `intro.en.srt`, `intro.de.srt`, registered in **Project Settings > Localization > Remaps**. Each language can have its own timing. `load("res://dialog/intro.en.srt")` returns the file of the current locale.
- **Translation keys**: enable `auto_translate` on the subtitle. Each segment text is then passed through `TranslationServer.translate()` with `translation_context` as the context, so one timing serves all languages.

## Checking a subtitle

`validate()` returns a `SubtitleValidation` with the indices of segments with invalid times, empty texts, overlaps and too much text for their duration:

**GDScript**
```gdscript
var check := subtitle.validate(17.0) # Characters per second.
if not check.valid:
	print("Too fast to read: ", check.fast_reading_segments)
```

**C#**
```csharp
SubtitleValidation check = subtitle.Validate(17.0);
if (!check.Valid)
{
    GD.Print("Too fast to read: ", string.Join(", ", check.FastReadingSegments));
}
```

**C++ (GDExtension)**
```cpp
Ref<SubtitleValidation> check = subtitle->validate(17.0);
if (!check->is_valid()) {
    UtilityFunctions::print("Too fast to read: ", check->get_fast_reading_segments());
}
```

## Further

**Limits**

- A track with a time source finishes when the time passes the end of the subtitle. A stopped `AudioStreamPlayer` returns `0.0`, so call `stop()` when you stop the player early.
- Segments shorter than one frame can be missed.
- SubRip speaker names are written in capitals; on reading, only a leading name in capitals counts as a speaker, so normal text such as `Note: ...` stays text.
- Platforms: all, including the Web. A track costs one pass over its segments per frame.

**Not covered**

- Players do not start subtitle tracks by themselves yet; you pass the time source (see the tracker).
- No ready-made subtitle control: connect `text_changed` to your own `Label` or `RichTextLabel`.
- No per-language resolution of subtitle files beyond translation remaps and `auto_translate`.
- No styling: colors, fonts, pixel positions, regions and karaoke timing are dropped when a file is read. A game styles its subtitles itself.
- No binary broadcast formats (EBU STL, SCC, MCC) and no formats without end times (LRC lyrics). JSON, TOML, XML, YAML, INI and CSV work through [Text Serialization](Text-Serialization), because `Subtitle` is a plain resource.

**References**

- Play a subtitle in a scene without timing code: [Subtitle Player](Subtitle-Player)
- Classes: [Subtitle](Class-Subtitle), [SubtitleSegment](Class-SubtitleSegment), [SubtitleValidation](Class-SubtitleValidation), [SubtitleServer](Class-SubtitleServer)
- Issues: [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227), [#233](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/233) (formats), tracker [#230](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/230)
- Test project: [`subtitles`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/subtitles) (a sample file in every format)


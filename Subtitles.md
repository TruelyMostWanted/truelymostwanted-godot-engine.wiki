# Subtitles

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227) [#233](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/233) [!231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231) [!234](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/234)

Show subtitles and closed captions for voice lines, cutscenes and videos. A `Subtitle` resource is a timed list of texts, loaded from SubRip (`.srt`) files or edited in the [Subtitles Dock](Subtitles-Dock), and `SubtitleServer` plays it on a track and tells you which text is visible, frame by frame.

To follow along, open the folder `subtitles/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/subtitles): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`broadcast.ttml`, `fansub.ass`, `interview.vtt`, `video_editor_export.srt`, `village_story.tres`, `voice.tres`, `youtube.sbv`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Loading a SubRip file](#loading-a-subrip-file)<br>
3\. [Subtitle formats](#subtitle-formats)<br>
4\. [Preview in the Inspector](#preview-in-the-inspector)<br>
5\. [Creating subtitles in code](#creating-subtitles-in-code)<br>
6\. [Playing subtitles with a voice line](#playing-subtitles-with-a-voice-line)<br>
7\. [Following the track](#following-the-track)<br>
8\. [Following the player's settings](#following-the-players-settings)<br>
9\. [Translating subtitles](#translating-subtitles)<br>
&emsp;9.1\. [Voices in English, subtitles in German](#voices-in-english-subtitles-in-german)<br>
&emsp;9.2\. [Translation keys in subtitles](#translation-keys-in-subtitles)<br>
&emsp;9.3\. [One subtitle file per language](#one-subtitle-file-per-language)<br>
&emsp;9.4\. [Extracting subtitle texts (POT)](#extracting-subtitle-texts-pot)<br>
&emsp;9.5\. [Speaker names](#speaker-names)<br>
10\. [Checking a subtitle](#checking-a-subtitle)<br>
11\. [Further](#further)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## How it works

A subtitle knows nothing about audio or video. It is a list of `SubtitleSegment`s, each with a start time, an end time, a text and a kind (dialog, narration, sound, reaction, music, lyrics, on-screen text). Anything that has a time can drive it: the playback position of an `AudioStreamPlayer` or a `VideoStreamPlayer`, an `AnimationPlayer`, a script, or the track's own clock.

The text of a segment has no decoration: a sound is stored as `Applause` and shown as `[Applause]`. This keeps translations clean, and players can turn closed captions (sounds, reactions, music) off while keeping speech.

## Loading a SubRip file

Put an `.srt` file into the project and load it like any resource. It also loads from `user://`, packs and path prefixes. Formatting tags (`<i>`, `<b>`, `<u>`, `<font>`, `{\an8}`) are removed; a text fully in brackets becomes a sound, a text between music notes becomes music, a leading name in capitals (`GUARD: Who is there?`) becomes the speaker, and a text fully in italics is marked as off-screen.

Video editors often start their timeline at `01:00:00`. Set `time_offset` to `-3600` for such files; the Inspector names the value to set.

![Inspector of a SubRip file exported from a video editor: six segments, the hint "The first segment starts after one hour ... Set Time Offset to -01:00:00 to start at zero"](images/Subtitles/insp-srt-offset-hint.png)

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

**Subtitles saved as `.tres` before 0.3.1** still load with every property, but can't be saved as `.tres` again. Move them with **Save As**: `.vtt` keeps speaker, italics and top placement; `.ass` keeps them too; `.ttml` keeps `language` (`xml:lang`) and italics, speakers as `NAME:`. `time_offset` is applied to the times in every format, and `auto_translate` and `translation_context` are not stored in any of them: set them again after loading.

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

## Preview in the Inspector

A `Subtitle` shows its segments as a table under the class header: start time and the text as the player sees it. Hover a row for end time, duration and kind. Rows with problems are highlighted (invalid times, empty text, overlaps, more than 20 characters per second). The summary counts the segments with problems, the same number as the Subtitles Dock. The table is a read-only preview: you add, sort and edit segments in the [Subtitles Dock](Subtitles-Dock), which opens by itself with the subtitle. Save as `.tres` to keep every property (speaker, kind, placement, translation context), or as `.srt` to share the file with video tools. Saving to a subtitle file writes the times with `time_offset` applied (the Inspector notes this), and SubRip leaves out segments without text. The table updates its rows in place: a change of one segment touches only the cells that changed, so the selection and the scroll position stay, also with thousands of segments (see [Measurements](#measurements)). The [Subtitles Dock](Subtitles-Dock) is the editor.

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

- `track_started`: `play()` started a track, before its first segments.
- `segment_started` / `segment_ended`: a segment becomes visible / disappears.
- `text_changed`: the visible text of a track changed (empty when nothing is visible).
- `track_paused` / `track_resumed`: `pause()` / `resume()`.
- `track_seeked`: `seek()`, or the time source jumped backwards.
- `track_finished`: the time passed the end of the subtitle.
- `track_canceled`: `stop()`, `stop_all()`, or the object of the time source was freed.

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

The ready-made `SubtitleLabel` follows the accessibility settings by itself: it hides while subtitles are off and scales its text with the player's subtitle scale. See [Subtitle Display](Subtitle-Display). The code below stays for custom UIs.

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

Subtitles have their own locale channel, `subtitles`, next to `interface` and `audio` ([Locale Channels](Locale-Channels)): players can hear the voices in one language and read the subtitles in another ([`LanguageSettings.subtitles_locale`](Class-LanguageSettings#subtitles_locale), empty = same as the language). `SubtitleServer` translates in that channel, and the POT generator reads subtitle files. Two ways to translate:

- **One file per language**: `intro.en.srt`, `intro.de.srt`, registered as remaps (or in a `ResourceLocalizationCatalog`). Each language can have its own timing. A `Subtitle` key follows the `subtitles` channel.
- **Translation keys**: enable `auto_translate` on the subtitle. Each segment text is then translated in the domain `"subtitles"` with `translation_context` as the context, so one timing serves all languages.

### Voices in English, subtitles in German

Set the channels once, for example from the options menu. `LanguageSettingsServer` saves the choice and applies it at the next start:

**GDScript**
```gdscript
LanguageSettingsServer.set_locale_for(&"audio", "en")
LanguageSettingsServer.set_locale_for(&"subtitles", "de")
```

**C#**
```csharp
LanguageSettingsServer.SetLocaleFor("audio", "en");
LanguageSettingsServer.SetLocaleFor("subtitles", "de");
```

**C++ (GDExtension)**
```cpp
LanguageSettingsServer::get_singleton()->set_locale_for("audio", "en");
LanguageSettingsServer::get_singleton()->set_locale_for("subtitles", "de");
```

The interface stays in the general language. Without settings (for a test, or a cutscene) set the channel directly with `TranslationServer.set_locale_for(&"subtitles", "de")`; `TranslationServer.clear_locale_for(&"subtitles")` makes it follow the general locale again.

### Translation keys in subtitles

One subtitle with one timing for every language: the segment texts are keys (or source texts) and `auto_translate` is on. Put the texts into a `TextLocalizationCatalog` whose `channel` is `&"subtitles"`, so they land in the domain `"subtitles"`:

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.channel = &"subtitles"
catalog.set_text("LINE_1", "en", "Where are we?")
catalog.set_text("LINE_1", "de", "Wo sind wir?")
catalog.set_text("LINE_1", "de", "Wo bin ich?", &"alone")
TextLocalizationServer.add_catalog(catalog)

var subtitle: Subtitle = load("res://dialog/intro.srt")
subtitle.auto_translate = true
TranslationServer.set_locale_for(&"subtitles", "de")
print(SubtitleServer.get_display_text(subtitle, subtitle.get_segment(0)))  # Wo sind wir?
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog { Channel = "subtitles" };
catalog.SetText("LINE_1", "en", "Where are we?");
catalog.SetText("LINE_1", "de", "Wo sind wir?");
catalog.SetText("LINE_1", "de", "Wo bin ich?", "alone");
TextLocalizationServer.Singleton.AddCatalog(catalog);

var subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
subtitle.AutoTranslate = true;
TranslationServer.SetLocaleFor("subtitles", "de");
GD.Print(SubtitleServer.GetDisplayText(subtitle, subtitle.GetSegment(0))); // Wo sind wir?
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> catalog;
catalog.instantiate();
catalog->set_channel("subtitles");
catalog->set_text("LINE_1", "en", "Where are we?");
catalog->set_text("LINE_1", "de", "Wo sind wir?");
TextLocalizationServer::get_singleton()->add_catalog(catalog);

Ref<Subtitle> subtitle = ResourceLoader::get_singleton()->load("res://dialog/intro.srt");
subtitle->set_auto_translate(true);
TranslationServer::get_singleton()->set_locale_for("subtitles", "de");
```

- `SubtitleSegment.translation_context` is the context: the same key can have different texts (`"alone"` above).
- A subtitle loaded from `.srt` (or another file format) starts with `auto_translate = false`, because the file format has no such flag. Set it after loading (the loaded resource is shared, so once is enough).
- Keys of the `subtitles` channel are not in the main domain: `tr("LINE_1")` in the interface returns `LINE_1`.

### One subtitle file per language

Each language has its own file and its own timing: `intro.en.srt`, `intro.de.srt`. Declare them in a `ResourceLocalizationCatalog` (or as remaps in **Project Settings > Localization > Remaps**). A key whose type is `Subtitle` follows the `subtitles` channel, an `AudioStream` key the `audio` channel, so a voice line in English and its German subtitle load together; loaded resources are relocalized when their channel changes. For an explicit locale use `ResourceLocalizationServer.get_localized_path(path, locale)`. See [Localization catalogs](Localization-Catalogs).

### Extracting subtitle texts (POT)

Add subtitle files (`.srt`, `.vtt`, `.ttml`, `.ass`, `.ssa`, `.sbv`) or `Subtitle` resources (`.tres`, `.res`) in **Project Settings > Localization > POT Generation** and generate the POT file. Each segment with text becomes one entry:

| POT field | From |
|---|---|
| `msgid` | `SubtitleSegment.text` |
| `msgctxt` | `SubtitleSegment.translation_context` |
| `#.` (translator comment) | `Speaker: <speaker>` when `SubtitleSegment.speaker` is set |

The editor reads them with `Subtitle.get_translatable_strings()`, which you can also call yourself, for example in an export tool:

**GDScript**
```gdscript
for entry in load("res://dialog/intro.srt").get_translatable_strings():
	print(entry[0], " | ", entry[1], " | ", entry[3])
```

**C#**
```csharp
foreach (string[] entry in GD.Load<Subtitle>("res://dialog/intro.srt").GetTranslatableStrings())
{
    GD.Print($"{entry[0]} | {entry[1]} | {entry[3]}");
}
```

**C++ (GDExtension)**
```cpp
Ref<Subtitle> subtitle = ResourceLoader::get_singleton()->load("res://dialog/intro.srt");
TypedArray<PackedStringArray> entries = subtitle->get_translatable_strings();
```

Extraction does not depend on `auto_translate`: the file is in the POT list because you put it there. Files for "one file per language" need no POT.

### Speaker names

With `auto_translate` on, `SubtitleLabel` and `SubtitleServer.get_display_speaker()` also translate speaker names, in the domain `subtitles` with the translation context `speaker`. `get_translatable_strings()` lists every speaker of the dialog lines once, so the POT generation writes them:

```
msgctxt "speaker"
msgid "Anna"
msgstr ""
```

Translate `Anna` in the `.po` file, put the translation into the `subtitles` domain (for example with a `TextLocalizationCatalog` on the `subtitles` channel), and the label shows the name in the language of the subtitles channel.

**GDScript**
```gdscript
var german := Translation.new()
german.locale = "de"
german.add_message(&"Anna", &"Annchen", &"speaker")
TranslationServer.get_or_add_domain(&"subtitles").add_translation(german)
TranslationServer.set_locale_for(&"subtitles", "de")
print(SubtitleServer.get_display_speaker(subtitle, segment)) # Annchen
```

**C#**
```csharp
var german = new Translation { Locale = "de" };
german.AddMessage("Anna", "Annchen", "speaker");
TranslationServer.GetOrAddDomain("subtitles").AddTranslation(german);
TranslationServer.SetLocaleFor("subtitles", "de");
GD.Print(SubtitleServer.GetDisplaySpeaker(subtitle, segment)); // Annchen
```

**C++ (GDExtension)**
```cpp
Ref<Translation> german;
german.instantiate();
german->set_locale("de");
german->add_message("Anna", "Annchen", "speaker");
TranslationServer::get_singleton()->get_or_add_domain("subtitles")->add_translation(german);
TranslationServer::get_singleton()->set_locale_for("subtitles", "de");
```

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
- For a ready-made control use [`SubtitleLabel`](Subtitle-Display); for a custom UI connect `text_changed` to your own `Label` or `RichTextLabel`.
- No per-language resolution of subtitle files beyond translation remaps and `auto_translate`.
- No styling: colors, fonts, pixel positions, regions and karaoke timing are dropped when a file is read. A game styles its subtitles itself.
- No binary broadcast formats (EBU STL, SCC, MCC) and no formats without end times (LRC lyrics). JSON, TOML, XML, YAML, INI and CSV work through [Text Serialization](Text-Serialization), because `Subtitle` is a plain resource.

**References**

- Play a subtitle in a scene without timing code: [Subtitle Player](Subtitle-Player)
- Show subtitles with one node: [Subtitle Display](Subtitle-Display); edit them in the editor: [Subtitles Dock](Subtitles-Dock)
- Classes: [Subtitle](Class-Subtitle), [SubtitleLabel](Class-SubtitleLabel), [SubtitleSegment](Class-SubtitleSegment), [SubtitleValidation](Class-SubtitleValidation), [SubtitleServer](Class-SubtitleServer)
- Issues: [#445](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/445), [#323](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/323), [#324](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/324), [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227), [#233](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/233) (formats), tracker [#230](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/230)
- Test project: [`subtitles`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/subtitles) (a sample file in every format)

## Measurements

Windows editor build, a subtitle with 2000 segments open in the Inspector, extra time per segment edit in the Inspector table (#445):

| Action | Before | After |
|---|---|---|
| One segment changed | 104 ms | 17 ms (median of 5, incl. 2 frames) |

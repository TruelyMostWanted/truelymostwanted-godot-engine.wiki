# Dialogue speakers

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#483](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/483)

Describe every speaker of a game once: the name in the subtitles language, a portrait, a color and a text-to-speech voice. Dialogue lines, subtitle segments, subtitle files and `SubtitleLabel` name a speaker by its id; the engine finds the rest.

To follow along, open the folder `dialogue-speakers/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/dialogue-speakers): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Describing a speaker](#describing-a-speaker)<br>
3\. [The speakers of the project](#the-speakers-of-the-project)<br>
4\. [Showing a line](#showing-a-line)<br>
5\. [Subtitles and SubtitleLabel](#subtitles-and-subtitlelabel)<br>
6\. [Text-to-speech voices](#text-to-speech-voices)<br>
7\. [Translating names](#translating-names)<br>
8\. [Editor](#editor)<br>
9\. [Platforms](#platforms)<br>
10\. [Further](#further)
<!-- /toc -->

## How it works

| Part | Kind | Role |
|---|---|---|
| [DialogueSpeaker](Class-DialogueSpeaker) | Resource | one speaker: `id`, `display_name`, `portrait_path`, `color`, `tts_persona` |
| [DialogueSpeakers](Class-DialogueSpeakers) | Resource | the speakers of a game, found by id |
| [`SubtitleServer.speakers`](Class-SubtitleServer#speakers) | Server property | the project's speakers, loaded from `audio/subtitles/speakers`; never `null` |
| [`SubtitleServer.speakers_changed`](Class-SubtitleServer#speakers_changedspeakers-dialoguespeakers) | Signal | the list was set or a speaker changed |

One id everywhere: `DialogueLineNode.speaker`, `SubtitleSegment.speaker` (SubRip `ANNA:`, WebVTT `<v Anna>`, ASS `Name`), `SubtitleLabel` and the persona name at `TTSServer`. Ids compare without case, so `ANNA:` in a SubRip file finds the speaker `anna`; the id is kept as written.

## Describing a speaker

**GDScript**
```gdscript
var anna := DialogueSpeaker.new()
anna.id = &"anna"
anna.display_name = "Anna"
anna.color = Color.CORAL
anna.portrait_path = "res://icon.svg"

var voice := TTSPersona.new()
voice.language = "en"
voice.rate = 1.1
anna.tts_persona = voice
```

**C#**
```csharp
var anna = new DialogueSpeaker();
anna.Id = "anna";
anna.DisplayName = "Anna";
anna.Color = Colors.Coral;
anna.PortraitPath = "res://icon.svg";

var voice = new TtsPersona();
voice.Language = "en";
voice.Rate = 1.1f;
anna.TtsPersona = voice;
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeaker> anna;
anna.instantiate();
anna->set_id("anna");
anna->set_display_name("Anna");
anna->set_color(Color(1, 0.5, 0.31));
anna->set_portrait_path("res://icon.svg");

Ref<TTSPersona> voice;
voice.instantiate();
voice->set_language("en");
voice->set_rate(1.1);
anna->set_tts_persona(voice);
```

`portrait_path` is a path, not a texture: a list of 50 speakers keeps no portraits in memory, and portraits can be localized. `load_portrait()` loads it when needed.

![Inspector of ben.tres: DialogueSpeaker with id ben, display name Ben, portrait path, blue color and TTS persona](images/Dialogue-Speakers/speaker-inspector.png)

## The speakers of the project

Create a `DialogueSpeakers` resource in the FileSystem dock (**New Resource > DialogueSpeakers**), add the speakers in the Inspector and set its path in **Project Settings > Audio > Subtitles > Speakers** (`audio/subtitles/speakers`). The engine loads it into `SubtitleServer.speakers` when it starts, again when the setting names another file, and on the next settings change if the file could not be loaded. Edits of the resource in the Inspector reach the server at once. In code:

The file loads once at start, after the scene types are registered, so a `.tres` of speakers loads with no error.

**GDScript**
```gdscript
var ben := DialogueSpeaker.new()
ben.id = &"ben"
var speakers := DialogueSpeakers.new()
speakers.add_speaker(anna)
speakers.add_speaker(ben)
print("Problems: ", speakers.validate())

SubtitleServer.speakers_changed.connect(_on_speakers_changed)
SubtitleServer.speakers = speakers
```

**C#**
```csharp
var ben = new DialogueSpeaker();
ben.Id = "ben";
var speakers = new DialogueSpeakers();
speakers.AddSpeaker(anna);
speakers.AddSpeaker(ben);
GD.Print("Problems: ", string.Join(", ", speakers.Validate()));

SubtitleServer.Singleton.SpeakersChanged += OnSpeakersChanged;
SubtitleServer.Speakers = speakers;
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeaker> ben;
ben.instantiate();
ben->set_id("ben");
Ref<DialogueSpeakers> speakers;
speakers.instantiate();
speakers->add_speaker(anna);
speakers->add_speaker(ben);
UtilityFunctions::print("Problems: ", speakers->validate());

SubtitleServer::get_singleton()->connect("speakers_changed", callable_mp(this, &MyNode::on_speakers_changed));
SubtitleServer::get_singleton()->set_speakers(speakers);
```

`validate()` reports empty slots, empty ids, ids with `,` or `:` and ids used twice (ignoring case). `Subtitle.validate()` reports segments whose speaker is not in the list (`unknown_speaker_segments`), for example after a rename. Setting `null` sets an empty list. The speakers API is for the main thread.

![Inspector of speakers.tres: DialogueSpeakers list at audio/subtitles/speakers with 3 speakers: anna, ben, narrator](images/Dialogue-Speakers/speakers-inspector.png)

## Showing a line

**GDScript**
```gdscript
var speaker: DialogueSpeaker = SubtitleServer.speakers.get_speaker(&"anna")
var name_text: String = speaker.get_translated_name()
var portrait: Texture2D = speaker.load_portrait()
print("Name: ", name_text, " color: ", speaker.color, " portrait: ", portrait)
```

**C#**
```csharp
DialogueSpeaker speaker = SubtitleServer.Speakers.GetSpeaker("anna");
string nameText = speaker.GetTranslatedName();
Texture2D portrait = speaker.LoadPortrait();
GD.Print("Name: ", nameText, " color: ", speaker.Color, " portrait: ", portrait);
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeaker> speaker = SubtitleServer::get_singleton()->get_speakers()->get_speaker("anna");
String name_text = speaker->get_translated_name();
Ref<Texture2D> portrait = speaker->load_portrait();
```

`DialogueLineNode.get_translated_speaker_name()` returns the speaker's translated name, or the id for an unknown speaker.

## Subtitles and SubtitleLabel

`SubtitleServer.get_display_speaker()` returns the speaker's translated name for a segment whose `speaker` is a known id, and the id itself otherwise. `get_display_text()` stays the line text: `SubtitleLabel` and your own UI place the name.

**GDScript**
```gdscript
var segment := SubtitleSegment.new()
segment.text = "Hello!"
segment.speaker = &"anna"
print("Subtitle speaker: ", SubtitleServer.get_display_speaker(null, segment))
```

**C#**
```csharp
var segment = new SubtitleSegment();
segment.Text = "Hello!";
segment.Speaker = "anna";
GD.Print("Subtitle speaker: ", SubtitleServer.GetDisplaySpeaker(null, segment));
```

**C++ (GDExtension)**
```cpp
Ref<SubtitleSegment> segment;
segment.instantiate();
segment->set_text("Hello!");
segment->set_speaker("anna");
UtilityFunctions::print(SubtitleServer::get_singleton()->get_display_speaker(Ref<Subtitle>(), segment));
```

`SubtitleLabel` shows `Anna: Hello!` in the speaker's `color`. A color with alpha `0`, the default, keeps the label's theme color; white is a color like any other. The label has no colors of its own any more (`speaker_colors` was removed): colors live in one place. It rebuilds itself on `speakers_changed`.

## Text-to-speech voices

Every speaker with a `tts_persona` is registered at `TTSServer` under its id (a copy named after the id, so one persona can serve several speakers). Speak a line without a recording with the speaker's voice:

**GDScript**
```gdscript
print("Persona registered: ", TTSServer.has_persona(&"anna"))
if TTSServer.is_available():
	TTSServer.speak_with_persona("Hello!", &"anna")
```

**C#**
```csharp
GD.Print("Persona registered: ", TtsServer.HasPersona("anna"));
if (TtsServer.IsAvailable())
{
    TtsServer.SpeakWithPersona("Hello!", "anna");
}
```

**C++ (GDExtension)**
```cpp
if (TTSServer::get_singleton()->is_available()) {
    TTSServer::get_singleton()->speak_with_persona("Hello!", "anna");
}
```

The player's overrides of `TTSPersonaSettingsServer` work per speaker ("Anna slower"). Editing a persona in the Inspector replaces the server's copy in place, so a default persona of that name stays the default. A persona that the game added under a speaker id wins: it is never overwritten or removed, the speaker's persona is not registered, and a warning is printed once.

![Pick a Speaker dialog listing Anna, Ben and Narrator with their ids, and Pick and Cancel buttons](images/Dialogue-Speakers/pick-a-speaker.png)

## Translating names

`display_name` is a translation key or a plain name. `get_translated_name()` translates it in the `subtitles` channel with the context `speaker`, like the speaker names of subtitle files, so names follow the subtitles language (`LanguageSettings`). Add the `.tres` of the speakers to **Project Settings > Localization > POT Generation**: `get_translatable_strings()` adds one entry per speaker with that context.

## Editor

- The Inspector edits `DialogueSpeakers` as a list of `DialogueSpeaker` resources; `portrait_path` is a file picker, `tts_persona` a `TTSPersona`.
- Read-only previews at the top of the Inspector, without buttons. A `DialogueSpeaker` shows its portrait thumbnail, its translated name with a swatch of its color, the id and the TTS persona, and a warning when the id is empty. A `DialogueSpeakers` shows whether it is the project's list (`audio/subtitles/speakers`), its ids and the problems of `validate()`. Both update while you edit.
- **Pick a speaker:** the speaker field of `SubtitleSegment` and `DialogueLineNode` in the Inspector, and the **Speaker** column of the [Subtitles Dock](Subtitles-Dock), have a search button (tooltip "Pick a speaker"). It opens a quick-find list like **Quick Open**: the project's speakers (`SubtitleServer.speakers`) and every `DialogueSpeaker` and `DialogueSpeakers` resource of the project, each id once. Each row shows the portrait, the name, the id and a color swatch, and hovering a row shows the file it comes from. Type to search by name or id (fuzzy), use the arrow keys, and press Enter or double-click to pick. The field gets the speaker's **id**: the id is the stable key, and the name shown in subtitles follows from it. You can still type any id by hand; `Subtitle.validate()` marks ids that are not in the project's speakers.
- `SubtitleLabel.preview_speaker` suggests the ids of the project's speakers (a text field with a drop-down; other ids can still be typed). The suggestions follow `speakers_changed` while the label stays selected.
- The `SubtitleLabel` preview in the editor uses the speaker's name and color.

## Platforms

| Platform | Speakers | TTS voice |
|---|---|---|
| Windows | ✓ | ✓ (SAPI) |
| Linux | ✓ | ✓ (speech-dispatcher) |
| macOS | ✓ | ✓ (AVSpeech) |
| Android | ✓ | ✓ |
| iOS | ✓ | ✓ (AVSpeech) |
| Web | ✓ | ✓ (`speechSynthesis`, browser-dependent) |

**Limits**

- Without a speech engine (`TTSServer.is_available()` is `false`), lines fall back to text only.
- The speakers file is loaded once at startup (synchronous, small); portraits load only through `load_portrait()`.
- Speaker lookups are a linear search over the list; with the usual few dozen speakers this is not measurable per frame.

## Further

- Class reference: [DialogueSpeaker](Class-DialogueSpeaker), [DialogueSpeakers](Class-DialogueSpeakers), [SubtitleServer](Class-SubtitleServer), [SubtitleLabel](Class-SubtitleLabel), [TTSServer](Class-TTSServer), [TTSPersona](Class-TTSPersona).
- Guides: [Subtitle display](Subtitle-Display), [Subtitles](Subtitles), [Text-to-Speech](Text-to-Speech), [TTS persona settings](TTS-Persona-Settings), [Dialogue graphs](Dialogue-Graphs).

Issue: #483

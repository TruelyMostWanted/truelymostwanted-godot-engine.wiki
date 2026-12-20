# SubtitleServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#227](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/227) [!231](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/231)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Plays [Subtitle](Class-Subtitle)s on tracks and reports which texts are visible.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [captions_enabled_changed(enabled: `bool`)](#captions_enabled_changedenabled-bool)<br>
&emsp;4.2\. [enabled_changed(enabled: `bool`)](#enabled_changedenabled-bool)<br>
&emsp;4.3\. [segment_ended(track_id: `int`, segment: `SubtitleSegment`)](#segment_endedtrack_id-int-segment-subtitlesegment)<br>
&emsp;4.4\. [segment_started(track_id: `int`, segment: `SubtitleSegment`, text: `String`)](#segment_startedtrack_id-int-segment-subtitlesegment-text-string)<br>
&emsp;4.5\. [speakers_changed(speakers: `DialogueSpeakers`)](#speakers_changedspeakers-dialoguespeakers)<br>
&emsp;4.6\. [text_changed(track_id: `int`, text: `String`)](#text_changedtrack_id-int-text-string)<br>
&emsp;4.7\. [track_canceled(track_id: `int`)](#track_canceledtrack_id-int)<br>
&emsp;4.8\. [track_finished(track_id: `int`)](#track_finishedtrack_id-int)<br>
&emsp;4.9\. [track_paused(track_id: `int`)](#track_pausedtrack_id-int)<br>
&emsp;4.10\. [track_resumed(track_id: `int`)](#track_resumedtrack_id-int)<br>
&emsp;4.11\. [track_seeked(track_id: `int`, time: `float`)](#track_seekedtrack_id-int-time-float)<br>
&emsp;4.12\. [track_started(track_id: `int`, subtitle: `Subtitle`)](#track_startedtrack_id-int-subtitle-subtitle)<br>
5\. [Constants](#constants)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [captions_enabled](#captions_enabled)<br>
&emsp;6.2\. [enabled](#enabled)<br>
&emsp;6.3\. [speakers](#speakers)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_active_segments](#get_active_segments)<br>
&emsp;7.2\. [get_display_speaker](#get_display_speaker)<br>
&emsp;7.3\. [get_display_text](#get_display_text)<br>
&emsp;7.4\. [get_track_ids](#get_track_ids)<br>
&emsp;7.5\. [get_track_subtitle](#get_track_subtitle)<br>
&emsp;7.6\. [get_track_text](#get_track_text)<br>
&emsp;7.7\. [get_track_time](#get_track_time)<br>
&emsp;7.8\. [is_paused](#is_paused)<br>
&emsp;7.9\. [is_playing](#is_playing)<br>
&emsp;7.10\. [load_project_speakers](#load_project_speakers)<br>
&emsp;7.11\. [pause](#pause)<br>
&emsp;7.12\. [play](#play)<br>
&emsp;7.13\. [resume](#resume)<br>
&emsp;7.14\. [seek](#seek)<br>
&emsp;7.15\. [stop](#stop)<br>
&emsp;7.16\. [stop_all](#stop_all)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description


`play()` starts a track for a [Subtitle](Class-Subtitle) and returns its ID. Each frame, the server reads the time of every track and reports which [SubtitleSegment](Class-SubtitleSegment)s start and end. The time comes from a time source, a [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) that returns seconds (for example `AudioStreamPlayer.get_playback_position()` or `VideoStreamPlayer.stream_position`), or from the track's own clock, which runs in real time and can be paused and moved.

Signals are emitted on the main thread, from `play()`, `seek()`, `stop()` and once per frame, in this order: `segment_ended`, `segment_started`, `text_changed`, then `track_finished`. To show subtitles, connect `text_changed` to a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) or [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html): it carries the text of all visible segments of a track.



**Note:** A track with a time source follows it: `seek()` is not allowed, and the track finishes when the time passes [`Subtitle.get_end_time()`](Class-Subtitle#get_end_time). If the source stops early (a player that is stopped returns `0.0`), call `stop()`. If the object of the time source is freed, the track is canceled.

**Note:** Segments shorter than one frame can be missed.

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [captions_enabled](#captions_enabled) |  |
| 0.1.0 | `bool` | [enabled](#enabled) |  |
| 0.1.0 | [DialogueSpeakers](Class-DialogueSpeakers) | [speakers](#speakers) |  |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `SubtitleSegment[]` | [get_active_segments](#get_active_segments)(track_id: `int`) const |
| 0.1.0 | `String` | [get_display_speaker](#get_display_speaker)(subtitle: `Subtitle`, segment: `SubtitleSegment`) const |
| 0.1.0 | `String` | [get_display_text](#get_display_text)(subtitle: `Subtitle`, segment: `SubtitleSegment`, bbcode: `bool` = `false`) const |
| 0.1.0 | `PackedInt32Array` | [get_track_ids](#get_track_ids)() const |
| 0.1.0 | `Subtitle` | [get_track_subtitle](#get_track_subtitle)(track_id: `int`) const |
| 0.1.0 | `String` | [get_track_text](#get_track_text)(track_id: `int`) const |
| 0.1.0 | `float` | [get_track_time](#get_track_time)(track_id: `int`) const |
| 0.1.0 | `bool` | [is_paused](#is_paused)(track_id: `int`) const |
| 0.1.0 | `bool` | [is_playing](#is_playing)(track_id: `int`) const |
| 0.1.0 | `void` | [load_project_speakers](#load_project_speakers)() |
| 0.1.0 | `void` | [pause](#pause)(track_id: `int`) |
| 0.1.0 | `int` | [play](#play)(subtitle: `Subtitle`, time_source: `Callable` = `Callable()`, from_time: `float` = `0.0`) |
| 0.1.0 | `void` | [resume](#resume)(track_id: `int`) |
| 0.1.0 | `void` | [seek](#seek)(track_id: `int`, time: `float`) |
| 0.1.0 | `void` | [stop](#stop)(track_id: `int`) |
| 0.1.0 | `void` | [stop_all](#stop_all)() |

## Signals


### captions_enabled_changed(enabled: `bool`)

Emitted when `captions_enabled` changed, after the tracks were updated. `enabled` is the new value.

### enabled_changed(enabled: `bool`)

Emitted when `enabled` changed, after the tracks were updated. `enabled` is the new value.

### segment_ended(track_id: `int`, segment: `SubtitleSegment`)

Emitted when `segment` is no longer visible on track `track_id`: its time is over, the track was moved or stopped, or it is hidden by `enabled` or `captions_enabled`.

### segment_started(track_id: `int`, segment: `SubtitleSegment`, text: `String`)

Emitted when `segment` becomes visible on track `track_id`. `text` is its display text (see `get_display_text()`).

### speakers_changed(speakers: `DialogueSpeakers`)

Emitted when `speakers` was set or one of its speakers changed, after the TTS personas were registered again. `speakers` is the current list.

### text_changed(track_id: `int`, text: `String`)

Emitted when the visible text of track `track_id` changed. `text` holds the display texts of all visible segments, one per line, and is empty when nothing is visible. The easiest way to show subtitles.

### track_canceled(track_id: `int`)

Emitted when track `track_id` ended before its end: `stop()`, `stop_all()`, or the object of its time source was freed.

### track_finished(track_id: `int`)

Emitted when the time of track `track_id` passed the end of its subtitle and the track was removed.

### track_paused(track_id: `int`)

Emitted when track `track_id` was paused with `pause()`.

### track_resumed(track_id: `int`)

Emitted when track `track_id` continues after `resume()`.

### track_seeked(track_id: `int`, time: `float`)

Emitted when the time of track `track_id` jumped to `time`: `seek()` was called, or its time source went backwards.

### track_started(track_id: `int`, subtitle: `Subtitle`)

Emitted by `play()` for the new track `track_id`, before its first segments.

## Constants


| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `INVALID_TRACK` | 0 | Returned by `play()` when no track could be started. Track IDs start at `1`. |

## Property Descriptions


### captions_enabled
`bool` **captions_enabled**
- `void set_captions_enabled(value: bool)`
- `bool is_captions_enabled()`

If `false`, closed captions ([`SubtitleSegment.is_caption()`](Class-SubtitleSegment#is_caption): sounds, reactions, music, lyrics) are skipped; speech is still shown. Changing it updates all tracks at once and emits `captions_enabled_changed`.

### enabled
`bool` **enabled**
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `false`, no segment is shown: tracks keep running and finish, but emit no `segment_started`. Changing it updates all tracks at once and emits `enabled_changed`. Connect it to [`AccessibilitySettings.subtitles_enabled`](Class-AccessibilitySettings#subtitles_enabled) to follow the player's setting.

### speakers
[DialogueSpeakers](Class-DialogueSpeakers) **speakers**
- `void set_speakers(value: DialogueSpeakers)`
- `DialogueSpeakers get_speakers()`

The speakers of the game, loaded from the project setting `audio/subtitles/speakers` at startup. Never `null`: setting `null` sets an empty list. `get_display_speaker()`, [SubtitleLabel](Class-SubtitleLabel) and `DialogueLineNode.get_translated_speaker_name()` take the names and colors from here, and the Inspector suggests these ids for `SubtitleSegment.speaker` and `DialogueLineNode.speaker`.

The `DialogueSpeaker.tts_persona` of every speaker is registered at [TTSServer](Class-TTSServer) under the speaker id as written (a copy named after the id), so `TTSServer.speak_with_persona(text, speaker.id)` speaks with the speaker's voice and the player's overrides of `TTSPersonaSettingsServer` work per speaker. Changes update only the server's own copies: a changed persona replaces its copy in place (a default persona of that name stays the default), a removed speaker removes its copy. A persona that the game added under the same name is never overwritten or removed; the speaker's persona is then not registered and a warning is printed once.

Changing the list or one of its speakers emits `speakers_changed`. The speakers API is for the main thread: setting `speakers` or calling `load_project_speakers()` elsewhere fails, and a speaker changed on another thread is handled on the main thread (deferred). Guide: [Dialogue speakers](Dialogue-Speakers).

## Method Descriptions


### get_active_segments
`SubtitleSegment[]` **get_active_segments**(track_id: `int`) const

Returns the segments of track `track_id` that are visible now, in the order of the subtitle.

### get_display_speaker
`String` **get_display_speaker**(subtitle: `Subtitle`, segment: `SubtitleSegment`) const

Returns the speaker name of `segment` to show. If `speakers` has a [DialogueSpeaker](Class-DialogueSpeaker) with the id `SubtitleSegment.speaker` (ignoring case), this is its `get_translated_name()`. Otherwise it is the id itself: translated in the translation domain `"subtitles"` with the context `"speaker"` if `Subtitle.auto_translate` of `subtitle` is enabled, else unchanged. `subtitle` may be `null`.

### get_display_text
`String` **get_display_text**(subtitle: `Subtitle`, segment: `SubtitleSegment`, bbcode: `bool` = `false`) const

Returns the text to show for `segment`: translated in the translation domain `"subtitles"` (the locale of the subtitles channel, see `TranslationServer.set_locale_for()`) if [`Subtitle.auto_translate`](Class-Subtitle#auto_translate) of `subtitle` is enabled, then decorated by [`SubtitleSegment.kind`](Class-SubtitleSegment#kind) (`[Applause]` for sounds and reactions, `♪ … ♪` for music and lyrics, line by line). With `bbcode`, brackets in the text are escaped for [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html), and off-screen and narration segments are put in `[i]`. `subtitle` may be `null`.

### get_track_ids
`PackedInt32Array` **get_track_ids**() const

Returns the IDs of all tracks, in ascending order.

### get_track_subtitle
`Subtitle` **get_track_subtitle**(track_id: `int`) const

Returns the subtitle of track `track_id`.

### get_track_text
`String` **get_track_text**(track_id: `int`) const

Returns the display text of all visible segments of track `track_id`, one per line: the text of the last `text_changed`.

### get_track_time
`float` **get_track_time**(track_id: `int`) const

Returns the time of track `track_id` at the last update, in seconds.

### is_paused
`bool` **is_paused**(track_id: `int`) const

Returns `true` if track `track_id` exists and is paused.

### is_playing
`bool` **is_playing**(track_id: `int`) const

Returns `true` if track `track_id` exists (also when it is paused).

### load_project_speakers
`void` **load_project_speakers**()

Loads the [DialogueSpeakers](Class-DialogueSpeakers) of the project setting `audio/subtitles/speakers` into `speakers` (an empty list if the setting is empty or the file is not a `DialogueSpeakers`). Called when the server starts. Afterwards the server loads the speakers again by itself when the setting names another file, or on the next change of the project settings if the last load failed.

### pause
`void` **pause**(track_id: `int`)

Stops updating track `track_id`: its own clock stands still, a time source is not read, the visible segments stay. Emits `track_paused`.

### play
`int` **play**(subtitle: `Subtitle`, time_source: `Callable` = `Callable()`, from_time: `float` = `0.0`)

Starts a track for `subtitle` and returns its ID, or `INVALID_TRACK` if `subtitle` is `null` or `time_source` does not return a number. Emits `track_started`, then the segments visible at the start.

`time_source` is called once per frame without arguments and must return the time in seconds. Without it, the track has its own clock, which starts at `from_time`.

### resume
`void` **resume**(track_id: `int`)

Continues a paused track. Emits `track_resumed`.

### seek
`void` **seek**(track_id: `int`, time: `float`)

Moves the own clock of track `track_id` to `time` and updates the visible segments at once. Emits `track_seeked`. Not allowed for a track with a time source: seek the source instead.

### stop
`void` **stop**(track_id: `int`)

Ends track `track_id`: `segment_ended` for its visible segments, `text_changed` with an empty text if text was visible, then `track_canceled`.

### stop_all
`void` **stop_all**()

Stops every track, like `stop()`.

## Example

**GDScript**

```gdscript
func _ready():
    SubtitleServer.text_changed.connect(_on_text_changed)
    SubtitleServer.track_finished.connect(_on_track_finished)
    var track_id = SubtitleServer.play(load("res://intro.srt"), $Voice.get_playback_position)
    $Voice.play()

func _on_text_changed(_track_id, text):
    $SubtitleLabel.text = text

func _on_track_finished(_track_id):
    $SubtitleLabel.text = ""
```

**C#**

```csharp
public override void _Ready()
{
    SubtitleServer.Singleton.TextChanged += (trackId, text) => GetNode<Label>("SubtitleLabel").Text = text;
    SubtitleServer.Singleton.TrackFinished += trackId => GetNode<Label>("SubtitleLabel").Text = "";
    var voice = GetNode<AudioStreamPlayer>("Voice");
    SubtitleServer.Play(GD.Load<Subtitle>("res://intro.srt"), new Callable(voice, AudioStreamPlayer.MethodName.GetPlaybackPosition));
    voice.Play();
}
```

## Guides


- [Guide: Subtitles](Subtitles)
- [Dialogue speakers](Dialogue-Speakers)
- [Subtitle display](Subtitle-Display)
- [Subtitle Player](Subtitle-Player)

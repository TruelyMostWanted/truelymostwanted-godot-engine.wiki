# Subtitle Player

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260) [!301](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/301) [!327](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/327)

Show the subtitle of a voice line, a video or an animation without code for the timing. Give a stream or a player a subtitle file, click **Add SubtitlePlayer** on the player, and a `SubtitlePlayer` node follows it: it emits a signal when the text changes, and you connect that to a label. Playing, pausing and stopping are followed automatically.

To follow along, open the folder `subtitle-player/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/subtitle-player): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`line_a.srt`, `line_a.tres`, `line_b.srt`, `line_b.tres`, `night_drive.srt`, `night_drive_alt.srt`, `test/`, `voice.tres`).

<!-- toc -->
**Contents**

1\. [Give a stream a subtitle file](#give-a-stream-a-subtitle-file)<br>
2\. [Add a SubtitlePlayer](#add-a-subtitleplayer)<br>
3\. [Show the text and play](#show-the-text-and-play)<br>
4\. [Play, pause, stop](#play-pause-stop)<br>
5\. [A playlist with a subtitle per track](#a-playlist-with-a-subtitle-per-track)<br>
6\. [Explicit subtitle wins](#explicit-subtitle-wins)<br>
7\. [How the node works](#how-the-node-works)<br>
8\. [Setting up by hand](#setting-up-by-hand)<br>
9\. [Sync sources](#sync-sources)<br>
10\. [Subtitles from animation audio keys](#subtitles-from-animation-audio-keys)<br>
11\. [Fixing a delay with time_offset](#fixing-a-delay-with-time_offset)<br>
12\. [Pause and process mode](#pause-and-process-mode)<br>
13\. [Signals and their order](#signals-and-their-order)<br>
14\. [Using SubtitlePlayback without a node](#using-subtitleplayback-without-a-node)<br>
15\. [Overlapping segments](#overlapping-segments)<br>
16\. [Formatting the text](#formatting-the-text)<br>
17\. [Performance and platforms](#performance-and-platforms)<br>
18\. [Further](#further)<br>
19\. [Measurements](#measurements)
<!-- /toc -->

## Give a stream a subtitle file

The `SubtitlePlayer` takes the first source that exists:

1. `subtitle_path` of the player (`AudioStreamPlayer`, `AudioStreamPlayer2D`, `AudioStreamPlayer3D`, `VideoStreamPlayer`),
2. `subtitle_path` of the current stream (`AudioStream`, `VideoStream`),
3. a sidecar file with the same base name next to the stream file: `voice.wav` finds `voice.srt` or `voice.vtt`.

A `subtitle_path` changed while the player plays takes effect at the next `play()` or stream change.

Pick whichever fits. The subtitle file is a normal text file (`.srt .vtt .ttml .dfxp .ass .ssa .sbv`, or a saved `Subtitle` resource), here `night_drive.srt` next to `night_drive.wav`:

```text
1
00:00:00,200 --> 00:00:01,000
The road is empty tonight.

2
00:00:01,200 --> 00:00:01,900
Only the radio keeps me company.
```

**On the audio file (import option).** Select `night_drive.wav` in the FileSystem dock, open the **Import** dock, scroll to the end and click the folder button of **Subtitle Path**. WAV, MP3, Ogg Vorbis and Opus files have this option. Press **Reimport**.

![Import dock of night_drive.wav, scrolled to the end: the Info group and, below it, Subtitle Path](images/Subtitle-Player/import-dock-subtitle-path.png)

**On a stream resource.** A resource such as an `AudioStreamPlaylist` shows **Subtitle Path** in the **AudioStream** category of the Inspector, with a file picker. It stores a `uid://` path when the file has a UID, so moving the file does not break it.

![Inspector of dialog.tres, an AudioStreamPlaylist: the AudioStream category with the groups Track, Release, Artwork, Notes and Subtitle Path res://editor_shots/audio2/night_drive.srt](images/Subtitle-Player/insp-stream-subtitle-path.png)

**On the player.** The player's own **Subtitle Path** (next to **Stream**) wins over the stream's. Use it for one-off lines with a shared stream.

![Inspector of the AudioStreamPlayer Voice after Add SubtitlePlayer: the Select SubtitlePlayer button, Stream night_drive.wav and Subtitle Path res://subtitle-player/resources/night_drive.srt](images/Subtitle-Player/insp-audio-player-subtitle.png)

**Sidecar.** No setup: put `voice.srt` next to `voice.wav`. With the export mode "Export selected resources", add `*.srt, *.vtt` (and the other subtitle extensions you use) to the filter for non-resource files, otherwise the files are missing in the PCK; sidecar files need this too.

The same in code:

**GDScript**
```gdscript
$Voice.stream.subtitle_path = "res://dialog/night_drive.srt"  # on the stream
$Voice.subtitle_path = "res://dialog/night_drive_alt.srt"     # override on the player
$Voice.play()
```

**C#**
```csharp
var voice = GetNode<AudioStreamPlayer>("Voice");
voice.Stream.SubtitlePath = "res://dialog/night_drive.srt";
voice.SubtitlePath = "res://dialog/night_drive_alt.srt";
voice.Play();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream.hpp>
#include <godot_cpp/classes/audio_stream_player.hpp>

using namespace godot;

AudioStreamPlayer *voice = get_node<AudioStreamPlayer>("Voice");
voice->get_stream()->set_subtitle_path("res://dialog/night_drive.srt");
voice->set_subtitle_path("res://dialog/night_drive_alt.srt");
voice->play();
```

## Add a SubtitlePlayer

1. Select the `AudioStreamPlayer` (or `AudioStreamPlayer2D`, `AudioStreamPlayer3D`, `VideoStreamPlayer`) in the Scene dock.
2. Click **Add SubtitlePlayer** at the top of its Inspector (in the screenshot above it already reads **Select SubtitlePlayer**). It adds a child `SubtitlePlayer` with `sync_node` set to `..`; undo and redo work. Once the player has one, the button reads **Select SubtitlePlayer** and selects it instead of adding a second one.

   ![Scene dock: Cutscene with the child Voice, its child SubtitlePlayer, and a SubtitleLabel](images/Subtitle-Player/scene-tree-subtitle-player.png)

3. Select the new node. **Sync Node** points to the player; leave **Subtitle** empty, so it uses the path of the stream or the player.

   ![Inspector of the SubtitlePlayer: Subtitle empty, Sync Node Voice, Time Offset 0 s, Autoplay off](images/Subtitle-Player/insp-subtitle-player-synced.png)

In code, the same setup:

**GDScript**
```gdscript
var player := SubtitlePlayer.new()
$Voice.add_child(player)
player.sync_node = ".."
player.segment_changed.connect(func(segment): $SubtitleLabel.text = segment.text if segment else "")
```

**C#**
```csharp
var player = new SubtitlePlayer();
GetNode("Voice").AddChild(player);
player.SyncNode = "..";
player.SegmentChanged += segment => GetNode<Label>("SubtitleLabel").Text = segment?.Text ?? "";
```

**C++ (GDExtension)**
```cpp
SubtitlePlayer *player = memnew(SubtitlePlayer);
get_node<AudioStreamPlayer>("Voice")->add_child(player);
player->set_sync_node(NodePath(".."));
player->connect("segment_changed", callable_mp(this, &MyScene::_on_segment_changed));
```

## Show the text and play

Add a `Label` named `SubtitleLabel` and connect `segment_changed` to a script that sets its text. The path `Voice/SubtitlePlayer` below exists when the node was added with the **Add SubtitlePlayer** button; a player created in code has no such name, so keep the reference or set its `name`. Then play, pause and stop the voice as usual; the subtitle player follows.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	$Voice/SubtitlePlayer.segment_changed.connect(func(segment): $SubtitleLabel.text = segment.text if segment else "")
	$Voice.playing_changed.connect(func(playing: bool): print("playing_changed ", playing))
	$Voice.play()
```

**C#**
```csharp
using Godot;

public partial class Cutscene : Node
{
    public override void _Ready()
    {
        var label = GetNode<Label>("SubtitleLabel");
        GetNode<SubtitlePlayer>("Voice/SubtitlePlayer").SegmentChanged += segment => label.Text = segment?.Text ?? "";
        var voice = GetNode<AudioStreamPlayer>("Voice");
        voice.PlayingChanged += playing => GD.Print("playing_changed ", playing);
        voice.Play();
    }
}
```

**C++ (GDExtension)**
```cpp
void Cutscene::_ready() {
	get_node<SubtitlePlayer>("Voice/SubtitlePlayer")->connect("segment_changed", callable_mp(this, &Cutscene::_on_segment_changed));
	AudioStreamPlayer *voice = get_node<AudioStreamPlayer>("Voice");
	voice->connect("playing_changed", callable_mp(this, &Cutscene::_on_playing_changed));
	voice->play();
}

void Cutscene::_on_segment_changed(const Ref<SubtitleSegment> &p_segment) {
	get_node<Label>("SubtitleLabel")->set_text(p_segment.is_valid() ? p_segment->get_text() : String());
}
```

While the voice plays, the label shows the two lines of `night_drive.srt` one after the other and is empty in between. With a print of the segment text (or `(none)`) in the handler, the output is:

```text
playing_changed true
The road is empty tonight.
(none)
Only the radio keeps me company.
(none)
playing_changed false
```

## Play, pause, stop

The subtitle player reads the position only while the sync node plays. On `stop()` or when the stream finishes, it hides the text. On pause (`stream_paused`, `VideoStreamPlayer.paused`, a paused tree) the text stays visible and stops advancing until play resumes. The players tell you through the signal `playing_changed(playing: bool)`, which you can use for your own UI too; a `seek()` does not emit it. `VideoStreamPlayer` also has the signal `stream_changed(stream)`.

**GDScript**
```gdscript
$Voice.playing_changed.connect(func(playing: bool): $SubtitleLabel.visible = playing)
```

**C#**
```csharp
GetNode<AudioStreamPlayer>("Voice").PlayingChanged += playing => GetNode<Label>("SubtitleLabel").Visible = playing;
```

**C++ (GDExtension)**
```cpp
get_node<AudioStreamPlayer>("Voice")->connect("playing_changed", callable_mp(this, &MyScene::_on_playing_changed));
```

## A playlist with a subtitle per track

Give each track stream its own `subtitle_path`. When the playlist moves on (`track_changed`), the `SubtitlePlayer` loads the subtitle of the new track. Nothing to connect. For imported files, set the import option as above; build the playlist in the Inspector as in [Audio Player and Playlist](Audio-Player-Fades-And-Playlists).

**GDScript**
```gdscript
var a := load("res://music/line_a.wav")
a.subtitle_path = "res://dialog/line_a.srt"
var b := load("res://music/line_b.wav")
b.subtitle_path = "res://dialog/line_b.srt"
# Add a and b to the player's playlist as usual; each track shows its own subtitle.
```

**C#**
```csharp
var a = GD.Load<AudioStream>("res://music/line_a.wav");
a.SubtitlePath = "res://dialog/line_a.srt";
var b = GD.Load<AudioStream>("res://music/line_b.wav");
b.SubtitlePath = "res://dialog/line_b.srt";
```

**C++ (GDExtension)**
```cpp
Ref<AudioStream> a = ResourceLoader::get_singleton()->load("res://music/line_a.wav");
a->set_subtitle_path("res://dialog/line_a.srt");
```

`crossfade_to(stream, duration)` changes the stream, so the player emits `stream_changed` and the `SubtitlePlayer` switches to the `subtitle_path` of the new stream. Setting `stream` directly works the same.

**GDScript**
```gdscript
$Voice.crossfade_to(next_stream, 1.0)  # next_stream.subtitle_path is shown afterwards
```

**C#**
```csharp
GetNode<AudioStreamPlayer>("Voice").CrossfadeTo(nextStream, 1.0f);
```

**C++ (GDExtension)**
```cpp
get_node<AudioStreamPlayer>("Voice")->crossfade_to(next_stream, 1.0f);
```

## Explicit subtitle wins

If you set `subtitle` on the `SubtitlePlayer`, paths and sidecar files are ignored. `SubtitlePlayer.subtitle` returns only the explicit one. The subtitle that is actually in use is always `get_playback().get_subtitle()`.

**GDScript**
```gdscript
print($SubtitlePlayer.subtitle)                           # null unless set explicitly
print($SubtitlePlayer.get_playback().get_subtitle())      # the subtitle in use
```

**C#**
```csharp
var player = GetNode<SubtitlePlayer>("SubtitlePlayer");
GD.Print(player.Subtitle);
GD.Print(player.GetPlayback().GetSubtitle());
```

**C++ (GDExtension)**
```cpp
SubtitlePlayer *player = get_node<SubtitlePlayer>("SubtitlePlayer");
Ref<Subtitle> in_use = player->get_playback()->get_subtitle();
```

**Localization.** The path is loaded with `ResourceLoader`, so resource remaps apply: remap `res://dialog/night_drive.srt` to `res://dialog/night_drive_de.srt` for German in the project settings (Localization > Remaps), and the same stream shows the right language. The subtitle is loaded again only when the resolved path changes.

## How the node works

`SubtitlePlayer` is a node, and `SubtitlePlayback` is the `RefCounted` class that does the work. A playback takes a time, finds the active `SubtitleSegment`s of a `Subtitle` and emits signals when they start and end. The node adds what a scene needs: it reads the time of a sync node every frame and can be set up in the Inspector. Nodes are an exception here (the engine's other subtitle classes are servers and resources), because a node can be configured in the editor, follows `process_mode` and tree pause, and is freed with its scene.

## Setting up by hand

1. Add a `SubtitlePlayer` node to the scene.
2. Set `subtitle` to a `Subtitle` resource (for example an `.srt` file), or leave it empty to use the subtitle paths above.
3. Set `sync_node` to the player that plays the voice line. The Inspector offers only the supported types.
4. Connect `segment_changed` to a script that sets the text of a `Label`.

The Inspector of the node after steps 2 and 3, here with a `time_offset` of 0.2 seconds:

![Inspector of a SubtitlePlayer: Subtitle village_story.srt, Sync Node Voice, Time Offset 0.2 s, Autoplay off](images/Subtitle-Player/insp-subtitle-player.png)

**GDScript**
```gdscript
func _ready() -> void:
	$SubtitlePlayer.segment_changed.connect(_on_segment_changed)
	$Voice.play()

func _on_segment_changed(segment: SubtitleSegment) -> void:
	$SubtitleLabel.text = SubtitleServer.get_display_text($SubtitlePlayer.subtitle, segment) if segment else ""
```

**C#**
```csharp
public override void _Ready()
{
    var player = GetNode<SubtitlePlayer>("SubtitlePlayer");
    var label = GetNode<Label>("SubtitleLabel");
    player.SegmentChanged += segment => label.Text = segment != null ? SubtitleServer.GetDisplayText(player.Subtitle, segment) : "";
    GetNode<AudioStreamPlayer>("Voice").Play();
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/audio_stream_player.hpp>
#include <godot_cpp/classes/label.hpp>
#include <godot_cpp/classes/subtitle_player.hpp>
#include <godot_cpp/classes/subtitle_segment.hpp>
#include <godot_cpp/classes/subtitle_server.hpp>

using namespace godot;

void MyScene::_ready() {
    SubtitlePlayer *player = get_node<SubtitlePlayer>("SubtitlePlayer");
    player->connect("segment_changed", callable_mp(this, &MyScene::_on_segment_changed));
    get_node<AudioStreamPlayer>("Voice")->play();
}

void MyScene::_on_segment_changed(const Ref<SubtitleSegment> &p_segment) {
    SubtitlePlayer *player = get_node<SubtitlePlayer>("SubtitlePlayer");
    String text = p_segment.is_valid() ? SubtitleServer::get_singleton()->get_display_text(player->get_subtitle(), p_segment) : String();
    get_node<Label>("SubtitleLabel")->set_text(text);
}
```

Playing, pausing, seeking and stopping the sync node is all the control you need: the player follows it.

## Sync sources

- `AudioStreamPlayer`, `AudioStreamPlayer2D`, `AudioStreamPlayer3D`: `get_playback_position()`.
- `VideoStreamPlayer`: `stream_position`.
- `AnimationPlayer`: `current_animation_position`; without `subtitle`, the subtitles of its audio keys (see [Subtitles from animation audio keys](#subtitles-from-animation-audio-keys)).
- empty: the player's own clock: `play()`, `seek()`, `stop()`, `autoplay`.

The player follows a sync node only while it is playing. Any other node type is an error. With a sync node, `play()`, `seek()` and `stop()` of the subtitle player are not allowed (an error says so): control the sync node instead.

Without a sync node, the own clock runs in the process step:

**GDScript**
```gdscript
$SubtitlePlayer.play(5.0)  # Start at 5 seconds; the segments active then are emitted.
$SubtitlePlayer.seek(12.0)
print($SubtitlePlayer.get_playback_position(), " ", $SubtitlePlayer.is_playing())
$SubtitlePlayer.stop()     # Position 0.0, all active segments end.
```

**C#**
```csharp
var player = GetNode<SubtitlePlayer>("SubtitlePlayer");
player.Play(5.0);
player.Seek(12.0);
GD.Print(player.GetPlaybackPosition(), " ", player.IsPlaying());
player.Stop();
```

**C++ (GDExtension)**
```cpp
SubtitlePlayer *player = get_node<SubtitlePlayer>("SubtitlePlayer");
player->play(5.0);
player->seek(12.0);
UtilityFunctions::print(player->get_playback_position(), " ", player->is_playing());
player->stop();
```

Set `autoplay` to start the own clock when the node is ready. It has no effect with a sync node.

## Subtitles from animation audio keys

A cutscene is usually an `Animation` with audio keys for the voices and other tracks for the actions. Give each voice stream its subtitle (`subtitle_path` or a sidecar `.srt`), set the `AnimationPlayer` as `sync_node` and leave `subtitle` empty: the subtitle player shows the subtitles of all audio keys of the current animation at their key times.

```text
Cutscene "door" (Animation, 12 s)
  Audio track  VoiceAnna   [anna_door.ogg ......]           <- subtitle_path anna_door.srt
  Audio track  VoiceBen            [ben_door.ogg ....]      <- subtitle_path ben_door.srt
  Method track Door                    open() @ 5.43
SubtitlePlayer.sync_node = AnimationPlayer, subtitle empty -> both subtitles at their key times
```

In the editor nothing more is needed. In code:

**GDScript**
```gdscript
var cutscene := Animation.new()
cutscene.length = 4.0
var track: int = cutscene.add_track(Animation.TYPE_AUDIO)
cutscene.track_set_path(track, "Voice")
cutscene.audio_track_insert_key(track, 0.5, a)  # a.subtitle_path = line_a.srt: shows from 0.5 s
cutscene.audio_track_insert_key(track, 2.0, b)  # line_b.srt from 2.0 s
var library := AnimationLibrary.new()
library.add_animation(&"cutscene", cutscene)
var animation_player := AnimationPlayer.new()
animation_player.add_animation_library(&"", library)
add_child(animation_player)
var cutscene_subtitles := SubtitlePlayer.new()
add_child(cutscene_subtitles)
cutscene_subtitles.sync_node = cutscene_subtitles.get_path_to(animation_player)
cutscene_subtitles.segment_changed.connect(_on_voice_segment_changed)
animation_player.play(&"cutscene")
animation_player.seek(2.5, true)  # seeking and speed_scale just work
```

**C#**
```csharp
var cutscene = new Animation { Length = 4.0f };
int track = cutscene.AddTrack(Animation.TrackType.Audio);
cutscene.TrackSetPath(track, "Voice");
cutscene.AudioTrackInsertKey(track, 0.5, a); // line_a.srt shows from 0.5 s
cutscene.AudioTrackInsertKey(track, 2.0, b); // line_b.srt from 2.0 s
var library = new AnimationLibrary();
library.AddAnimation("cutscene", cutscene);
var animationPlayer = new AnimationPlayer();
animationPlayer.AddAnimationLibrary("", library);
AddChild(animationPlayer);
var cutsceneSubtitles = new SubtitlePlayer();
AddChild(cutsceneSubtitles);
cutsceneSubtitles.SyncNode = cutsceneSubtitles.GetPathTo(animationPlayer);
cutsceneSubtitles.SegmentChanged += segment => label.Text = segment?.Text ?? "";
animationPlayer.Play("cutscene");
animationPlayer.Seek(2.5, true); // seeking and SpeedScale just work
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/animation.hpp>
#include <godot_cpp/classes/animation_library.hpp>
#include <godot_cpp/classes/animation_player.hpp>
#include <godot_cpp/classes/subtitle_player.hpp>

Ref<Animation> cutscene;
cutscene.instantiate();
cutscene->set_length(4.0);
int track = cutscene->add_track(Animation::TYPE_AUDIO);
cutscene->track_set_path(track, NodePath("Voice"));
cutscene->audio_track_insert_key(track, 0.5, a);
cutscene->audio_track_insert_key(track, 2.0, b);
Ref<AnimationLibrary> library;
library.instantiate();
library->add_animation("cutscene", cutscene);
AnimationPlayer *animation_player = memnew(AnimationPlayer);
animation_player->add_animation_library("", library);
add_child(animation_player);
SubtitlePlayer *cutscene_subtitles = memnew(SubtitlePlayer);
add_child(cutscene_subtitles);
cutscene_subtitles->set_sync_node(cutscene_subtitles->get_path_to(animation_player));
cutscene_subtitles->connect("segment_changed", callable_mp(this, &MyNode::on_voice_segment_changed));
animation_player->play("cutscene");
```

How the keys become one subtitle:

- **Time:** a segment at stream time `t` shows at `key_time + t - start_offset`. The `time_offset` of the stream's subtitle is added first, the `time_offset` of the subtitle player last.
- **Cut:** only the part of the stream that plays shows: from `start_offset` to the stream length minus `end_offset` (the handles of the key in the Animation dock). A segment outside it is left out.
- **Overlaps** are kept: two speakers on two tracks, or a voice and a caption for a sound effect. `segment_changed` reports the one that started last, `get_active_segments()` all of them (see [Overlapping segments](#overlapping-segments)).
- **Which keys:** all keys of enabled audio tracks of `assigned_animation`. Disabled tracks and keys without a stream or subtitle are skipped. An animation without subtitled keys has no subtitle (`get_playback().get_subtitle()` is `null`).
- **When:** the subtitle is built once when another animation starts (`current_animation_changed`), and again in the next frame after the animation, a key stream or a subtitle emits `changed`: a key moved in the Animation dock, a segment edited in the Subtitles dock, a locale switch. A stop builds nothing. A rebuild changes the subtitle in place and keeps every segment that did not change, so an edit during playback does not make the shown text flicker. Per frame only the position is read, as before.
- **Translation:** the built subtitle translates its texts in the `subtitles` channel if any of its subtitles has `auto_translate` on.
- **Explicit subtitle wins:** with `subtitle` set, the player plays that one at the animation position and reads no keys.
- `get_playback().get_subtitle()` returns the built subtitle; the subtitle player builds it as soon as it has found its sync node (the first frame after `sync_node` is set).
- An `AnimationTree` is not a sync source: its blended animations have no single time.

In the Animation dock, every audio key whose stream has a subtitle shows its segments as boxes behind the waveform, with the text and a bar in the speaker's color (from the project's [speakers](Dialogue-Speakers), else the accent color). The boxes follow the start and end handles of the key. They are read-only: edit the segments in the [Subtitles dock](Subtitles-Dock). Each track caches the subtitle and the shaped texts of its key streams and drops them when the animation, a stream, a subtitle or the project files change, so scrolling and zooming do not load anything; an edit in the Subtitles dock shows at once.

## Fixing a delay with time_offset

`time_offset` is added to the position before the segments are looked up. A positive value shows segments earlier, a negative value later. It is separate from `Subtitle.time_offset`: use it per player, for example to fix a delay between the audio and the subtitle without editing the resource. `get_playback_position()` returns the position without it.

## Pause and process mode

The player updates in the process step, so it follows `process_mode` and stops while the tree is paused. It does not run in the editor.

- When the sync node stops or finishes, the active segments end (`segment_ended`, then `segment_changed` with `null`).
- A paused sync node (`stream_paused`, `VideoStreamPlayer.paused`, a paused tree) keeps its segments: the text stays and the player stops advancing until it resumes. A stop while paused ends the segments in the next frame.
- Audio and video players are followed by their signals and read only while they play; an `AnimationPlayer` is still polled every frame.

## Signals and their order

`segment_started`, `segment_ended` and `segment_changed` are the same on the node and on its playback. Within one update the order is always `segment_ended`, `segment_started`, then `segment_changed`.

- `segment_ended`: a segment stops being active: its end passed, the time jumped away, or the playback was reset.
- `segment_started`: a segment becomes active.
- `segment_changed`: the current segment changed: the active segment that started last, or `null` when none is active.

The playback moves in two ways:

- **`update(time)`** steps forward every frame. Segments that started and ended between two updates (a long frame, or a hidden browser tab) still emit `segment_started` and `segment_ended`, but no `segment_changed`. An earlier time works like `seek()`.
- **`seek(time)`** jumps. Only the segments active before and after the jump are reported; segments in between are skipped silently.

While nothing changes, nothing is emitted. Changing `subtitle`, or `sync_node`, ends the active segments of the old one.

## Using SubtitlePlayback without a node

A `SubtitlePlayback` needs no scene and no threads. Use it in tools, in tests, or with a clock of your own: call `update(time)` each frame or `seek(time)` for a jump. A node's playback is returned by `SubtitlePlayer.get_playback()`.

**GDScript**
```gdscript
var playback := SubtitlePlayback.new()
var time := 0.0

func _ready() -> void:
	playback.subtitle = load("res://dialog/intro.srt")
	playback.segment_changed.connect(func(segment): $SubtitleLabel.text = segment.text if segment else "")

func _process(delta: float) -> void:
	time += delta
	playback.update(time)
```

**C#**
```csharp
private readonly SubtitlePlayback _playback = new SubtitlePlayback();
private double _time;

public override void _Ready()
{
    _playback.Subtitle = GD.Load<Subtitle>("res://dialog/intro.srt");
    _playback.SegmentChanged += segment => GetNode<Label>("SubtitleLabel").Text = segment?.Text ?? "";
}

public override void _Process(double delta)
{
    _time += delta;
    _playback.Update(_time);
}
```

**C++ (GDExtension)**
```cpp
void MyScene::_ready() {
    playback.instantiate();
    playback->set_subtitle(ResourceLoader::get_singleton()->load("res://dialog/intro.srt"));
    playback->connect("segment_changed", callable_mp(this, &MyScene::_on_segment_changed));
}

void MyScene::_process(double p_delta) {
    time += p_delta;
    playback->update(time);
}
```

`reset()` ends all active segments and forgets the time. `get_active_segments()` and `get_current_segment()` answer queries at the last time.

## Overlapping segments

`segment_changed` carries one segment, the one that started last. To show every active segment, for example a line of dialog and a sound at the same time, use `segment_started` and `segment_ended`, or ask the playback:

**GDScript**
```gdscript
func _ready() -> void:
	var playback: SubtitlePlayback = $SubtitlePlayer.get_playback()
	playback.segment_started.connect(func(_s): _show(playback))
	playback.segment_ended.connect(func(_s): _show(playback))

func _show(playback: SubtitlePlayback) -> void:
	var lines := PackedStringArray()
	for segment in playback.get_active_segments():
		lines.append(SubtitleServer.get_display_text($SubtitlePlayer.subtitle, segment))
	$SubtitleLabel.text = "\n".join(lines)
```

**C#**
```csharp
public override void _Ready()
{
    var player = GetNode<SubtitlePlayer>("SubtitlePlayer");
    var playback = player.GetPlayback();
    playback.SegmentStarted += _ => Show(player);
    playback.SegmentEnded += _ => Show(player);
}

private void Show(SubtitlePlayer player)
{
    var lines = new List<string>();
    foreach (SubtitleSegment segment in player.GetPlayback().GetActiveSegments())
    {
        lines.Add(SubtitleServer.GetDisplayText(player.Subtitle, segment));
    }
    GetNode<Label>("SubtitleLabel").Text = string.Join("\n", lines);
}
```

**C++ (GDExtension)**
```cpp
void MyScene::_ready() {
    Ref<SubtitlePlayback> playback = get_node<SubtitlePlayer>("SubtitlePlayer")->get_playback();
    playback->connect("segment_started", callable_mp(this, &MyScene::_on_segments_changed));
    playback->connect("segment_ended", callable_mp(this, &MyScene::_on_segments_changed));
}

void MyScene::_on_segments_changed(const Ref<SubtitleSegment> &p_segment) {
    SubtitlePlayer *player = get_node<SubtitlePlayer>("SubtitlePlayer");
    String text;
    TypedArray<SubtitleSegment> active = player->get_playback()->get_active_segments();
    for (int i = 0; i < active.size(); i++) {
        text += (i > 0 ? "\n" : "") + SubtitleServer::get_singleton()->get_display_text(player->get_subtitle(), active[i]);
    }
    get_node<Label>("SubtitleLabel")->set_text(text);
}
```

## Formatting the text

The playback reports every segment. It does not check `SubtitleServer.enabled` or `captions_enabled`, because the game decides what to show: test them in your handler if you want the player's accessibility settings to apply. `SubtitleServer.get_display_text(subtitle, segment, bbcode)` returns the text of a segment: translated if `auto_translate` is on, and decorated by kind (`[Applause]`, music notes). With `bbcode` set to `true` the text suits a `RichTextLabel`.

## Performance and platforms

- Finding the active segments is a binary search over the start times plus a short scan over overlapping segments. The segments need not be sorted in the `Subtitle`.
- While nothing changes, a frame emits nothing and allocates no memory; a stopped sync node costs nothing.
- With an `AnimationPlayer`, the subtitle of the audio keys is built once per animation (and after a `changed`), not per frame; the subtitles are loaded through the `ResourceLoader` cache.
- Platforms: all, including the Web. Everything runs on the main thread, without threads or files. Audio sync works with the Web sample playback too.

## Further

**Limits**

- The playback reads the segment times again when the `Subtitle` emits `changed`. Changing the times of a single `SubtitleSegment` does not emit it on the `Subtitle`: call `Subtitle.sort_segments()` or assign `subtitle` again afterward.
- There is no display control yet: connect the signals to your own `Label` or `RichTextLabel` (see the tracker).
- Nothing follows a stream without a `SubtitlePlayer` that has a `sync_node`: use **Add SubtitlePlayer**.

**References**

- Classes: [SubtitlePlayer](Class-SubtitlePlayer), [SubtitlePlayback](Class-SubtitlePlayback), [Subtitle](Class-Subtitle), [SubtitleSegment](Class-SubtitleSegment), [SubtitleServer](Class-SubtitleServer), [AudioStream](Class-AudioStream), [AudioStreamPlayer](Class-AudioStreamPlayer), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D), [AudioStreamPlayer3D](Class-AudioStreamPlayer3D), [VideoStream](Class-VideoStream), [VideoStreamPlayer](Class-VideoStreamPlayer)
- Guide: [Subtitles](Subtitles), [Subtitles Dock](Subtitles-Dock), [Dialogue Speakers](Dialogue-Speakers), [Audio Player and Playlist](Audio-Player-Fades-And-Playlists)
- Issues: [#485](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/485) (animation audio keys), [#322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/322), [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260), tracker [#230](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/230)
- Test project: [`subtitle-player`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/subtitle-player)

## Measurements

Windows 11, editor build, 2026-11-27, headless, 2 runs. 100 `AudioStreamPlayer`s, each with a synced `SubtitlePlayer`. Script: `truelymostwanted-godot-engine-testing/unit-test-projects/subtitle-player/scripts/gd/measure_subtitle_paths.gd`.

| Case | Run 1 | Run 2 |
|---|---|---|
| Average frame time, all stopped | 7.80 ms | 7.87 ms |
| Average frame time, all playing | 7.87 ms | 7.80 ms |
| Stream switch to another `subtitle_path`, until the subtitle is reloaded (per player) | 25 µs | 151 µs |

- **Following the player costs nothing measurable:** stopped and playing are within the noise. Most of the frame time is the 100 audio players themselves.
- **A stopped player costs nothing:** the SubtitlePlayer only processes while its player plays or is paused, and reacts to the player's signals otherwise.
- **Switching subtitles** (new stream, playlist track or crossfade) loads the new file in 25–150 µs, depending on the file cache.

**Subtitles from animation audio keys (#485).** Script: `subtitle-player/scripts/gd/Test.gd` (`_test_audio_keys`), one animation with 50 audio keys on one track, each with a one-segment subtitle.

| Case | Result |
|---|---|
| `AnimationPlayer.play()` of the animation, including building its subtitle (GDScript test, first run) | 1077 µs |
| The same in the C# test (second run, files cached) | 474 µs |

Windows 11, editor build (mono), 2026-11-29, headless. Building is a one-time cost when the animation starts or changes; playing and seeking cost nothing extra.

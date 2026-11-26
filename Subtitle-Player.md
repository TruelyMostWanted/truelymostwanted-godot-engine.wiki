# Subtitle Player

Show the subtitle of a voice line, video or animation without code for the timing. `SubtitlePlayer` follows an audio, video or animation player and emits a signal when the text changes; you connect it to a label.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Setting up in the Inspector](#setting-up-in-the-inspector)<br>
3\. [Sync sources](#sync-sources)<br>
4\. [Fixing a delay with time_offset](#fixing-a-delay-with-time_offset)<br>
5\. [Pause and process mode](#pause-and-process-mode)<br>
6\. [Signals and their order](#signals-and-their-order)<br>
7\. [Using SubtitlePlayback without a node](#using-subtitleplayback-without-a-node)<br>
8\. [Overlapping segments](#overlapping-segments)<br>
9\. [Formatting the text](#formatting-the-text)<br>
10\. [Performance and platforms](#performance-and-platforms)<br>
11\. [Further](#further)
<!-- /toc -->

## How it works

`SubtitlePlayer` is a node, and `SubtitlePlayback` is the `RefCounted` class that does the work. A playback takes a time, finds the active `SubtitleSegment`s of a `Subtitle` and emits signals when they start and end. The node adds what a scene needs: it reads the time of a sync node every frame and can be set up in the Inspector. Nodes are an exception here (the engine's other subtitle classes are servers and resources), because a node can be configured in the editor, follows `process_mode` and tree pause, and is freed with its scene.

## Setting up in the Inspector

1. Add a `SubtitlePlayer` node to the scene.
2. Set `subtitle` to a `Subtitle` resource (for example an `.srt` file).
3. Set `sync_node` to the player that plays the voice line. The Inspector offers only the supported types.
4. Connect `segment_changed` to a script that sets the text of a `Label`.

The Inspector of the node after steps 2 and 3, here with a `time_offset` of 0.2 seconds:

![Inspector of a SubtitlePlayer: Subtitle village_story.tres, Sync Node Voice, Time Offset 0.2 s, Autoplay off](images/Subtitle-Player/insp-subtitle-player.png)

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

| `sync_node` | Time read from |
|---|---|
| `AudioStreamPlayer`, `AudioStreamPlayer2D`, `AudioStreamPlayer3D` | `get_playback_position()` |
| `VideoStreamPlayer` | `stream_position` |
| `AnimationPlayer` | `current_animation_position` |
| empty | the player's own clock: `play()`, `seek()`, `stop()`, `autoplay` |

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

## Fixing a delay with time_offset

`time_offset` is added to the position before the segments are looked up. A positive value shows segments earlier, a negative value later. It is separate from `Subtitle.time_offset`: use it per player, for example to fix a delay between the audio and the subtitle without editing the resource. `get_playback_position()` returns the position without it.

## Pause and process mode

The player updates in the process step, so it follows `process_mode` and stops while the tree is paused. It does not run in the editor.

- When the sync node stops playing, the active segments end (`segment_ended`, then `segment_changed` with `null`).
- An `AudioStreamPlayer` with `stream_paused` counts as stopped: its segments end, and they start again when the audio resumes.
- A paused `VideoStreamPlayer` keeps its segments.

## Signals and their order

`segment_started`, `segment_ended` and `segment_changed` are the same on the node and on its playback. Within one update the order is always `segment_ended`, `segment_started`, then `segment_changed`.

| Signal | When |
|---|---|
| `segment_ended` | a segment stops being active: its end passed, the time jumped away, or the playback was reset |
| `segment_started` | a segment becomes active |
| `segment_changed` | the current segment changed: the active segment that started last, or `null` when none is active |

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
- While nothing changes, a frame emits nothing and allocates no memory.
- Platforms: all, including the Web. Everything runs on the main thread, without threads or files. Audio sync works with the Web sample playback too.

## Further

**Limits**

- The playback reads the segment times again when the `Subtitle` emits `changed`. Changing the times of a single `SubtitleSegment` does not emit it on the `Subtitle`: call `Subtitle.sort_segments()` or assign `subtitle` again afterward.
- There is no display control yet: connect the signals to your own `Label` or `RichTextLabel` (see the tracker).
- A subtitle player does not start subtitles on streams by itself: set the `sync_node`.

**References**

- Classes: [SubtitlePlayer](Class-SubtitlePlayer), [SubtitlePlayback](Class-SubtitlePlayback), [Subtitle](Class-Subtitle), [SubtitleSegment](Class-SubtitleSegment), [SubtitleServer](Class-SubtitleServer)
- Guide: [Subtitles](Subtitles)
- Issue: [#260](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/260), tracker [#230](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/230)
- Test project: [`260-feature-subtitle-player`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/260-feature-subtitle-player)


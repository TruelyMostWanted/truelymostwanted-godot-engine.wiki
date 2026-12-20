# Dialogue and cutscenes

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#486](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/486) [#483](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/483)

Voiced dialogue and cutscenes in one flow graph: a line with a recorded voice, a line spoken by text to speech, a scene cutscene, a choice and a video cutscene. [Cutscene](Class-Cutscene) describes what to play, [CutscenePlayer](Class-CutscenePlayer) plays and skips it, [FlowCutsceneNode](Class-FlowCutsceneNode) and [FlowAnimationNode](Class-FlowAnimationNode) put it into the graph. The timeline stays in an [AnimationPlayer](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html) or a [VideoStream](Class-VideoStream); subtitles come from [SubtitlePlayer](Class-SubtitlePlayer).

*Flow graph series:* [Dialogue Graphs](Dialogue-Graphs) > **Dialogue and Cutscenes**. Related: [Dialogue Speakers](Dialogue-Speakers), [Subtitle Player](Subtitle-Player), [LoadRequest](Class-LoadRequest).

To follow along, open the folder `dialogue-and-cutscenes/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing): `scenes/example_gd.tscn` (or `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [Overview](#overview)<br>
2\. [A voiced scene in 6 steps](#a-voiced-scene-in-6-steps)<br>
3\. [Lines: recorded voice and text to speech](#lines-recorded-voice-and-text-to-speech)<br>
4\. [Scene cutscenes](#scene-cutscenes)<br>
5\. [Video cutscenes](#video-cutscenes)<br>
6\. [Skipping](#skipping)<br>
7\. [Animations without a cutscene](#animations-without-a-cutscene)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Platforms](#platforms)<br>
&emsp;8.2\. [Not included](#not-included)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Overview

| Class | Kind | Purpose |
|---|---|---|
| [Cutscene](Class-Cutscene) | Resource | what to play: an animation of the current scene, a scene with an animation, or a video; skip rules |
| [CutscenePlayer](Class-CutscenePlayer) | Node | `prepare()`, `play()`, `skip()`, `stop()`; signals `started`, `skip_progress`, `skipped`, `finished` |
| [FlowCutsceneNode](Class-FlowCutsceneNode) | FlowNode | plays a `Cutscene` and waits until it ends |
| [FlowAnimationNode](Class-FlowAnimationNode) | FlowNode | plays an animation of the current scene; not skippable, no screen takeover |
| [`FlowGraphPlayer.cutscene_player`](https://docs.godotengine.org/en/latest/classes/class_flowgraphplayer.html#class-flowgraphplayer-property-cutscene-player) | NodePath | the `CutscenePlayer` that plays `FlowCutsceneNode`s |
| [`FlowGraphPlayer.animation_player`](https://docs.godotengine.org/en/latest/classes/class_flowgraphplayer.html#class-flowgraphplayer-property-animation-player) | NodePath | the `AnimationPlayer` that plays `FlowAnimationNode`s |

"Time-locked things are animation, who speaks next is the graph." A cutscene has no timeline of its own. Voices of a scene animation are audio keys (their subtitles come from the stream's `subtitle_path`), actions are method and value tracks. Branching around cutscenes happens in the graph: line, cutscene, choice, cutscene.

## A voiced scene in 6 steps

Goal: Anna says a line with a recorded voice, Ben speaks without a recording (text to speech), a scene cutscene opens a door, the player chooses, and a video ends the story.

1. **Create the speakers** (see [Dialogue Speakers](Dialogue-Speakers)): Anna and Ben, with a `tts_persona` for Ben.
2. **Build the graph** with two `DialogueLineNode`s, a `FlowCutsceneNode` (scene), a `DialogueChoiceNode` and a `FlowCutsceneNode` (video).
3. **Add the nodes to the game scene:** a `FlowGraphPlayer`, an `AudioStreamPlayer` for voices, a `CutscenePlayer`, a full-screen `VideoStreamPlayer`, a `SubtitlePlayer` and a `SubtitleLabel`.
4. **Wire them** with the NodePaths: `FlowGraphPlayer.voice_player`, `FlowGraphPlayer.cutscene_player`, `CutscenePlayer.video_player`, `CutscenePlayer.subtitle_player`, `SubtitleLabel.player`.
5. **Play the graph.** Lines are voiced by the player; the cutscenes take over the screen and the graph goes on when they end or are skipped.
6. **Show the choice** from `node_waiting` (a dialogue box, see [Dialogue Graphs](Dialogue-Graphs)).

![Flow graph: Start, two Dialogue Line nodes (anna: Ready?, ben: Let's go.), a Cutscene node, a Dialogue Choice with Follow to a Cutscene and Stay to End](images/Dialogue-And-Cutscenes/story-graph.png)

**GDScript**
```gdscript
# Speakers: Ben has no recordings, so his lines are spoken by text to speech.
var anna := DialogueSpeaker.new()
anna.id = &"anna"
anna.display_name = "Anna"
var ben := DialogueSpeaker.new()
ben.id = &"ben"
ben.display_name = "Ben"
ben.tts_persona = TTSPersona.new()
var speakers := DialogueSpeakers.new()
speakers.add_speaker(anna)
speakers.add_speaker(ben)
SubtitleServer.speakers = speakers

# Line with a recorded voice
var ready_line := DialogueLineNode.new()
ready_line.speaker = &"anna"
ready_line.text = "Ready?"
ready_line.voice_path = "res://voice/anna_ready.ogg"

# Line without a recording: the speaker's persona speaks it
var go_line := DialogueLineNode.new()
go_line.speaker = &"ben"
go_line.text = "Let's go."

# Scene cutscene
var door := Cutscene.new()
door.scene_path = "res://cutscenes/door.tscn"
door.animation = &"open"
var door_node := FlowCutsceneNode.new()
door_node.cutscene = door

# Choice
var follow := DialogueOption.new()
follow.text = "Follow"
var stay := DialogueOption.new()
stay.text = "Stay"
var choice := DialogueChoiceNode.new()
choice.options = [follow, stay]

# Video cutscene
var ending := Cutscene.new()
ending.video_path = "res://cutscenes/ending.ogv"
ending.video_audio_locales = PackedStringArray(["en", "de", "fr"])
var ending_node := FlowCutsceneNode.new()
ending_node.cutscene = ending

# Graph: ready -> go -> door -> choice [Follow -> ending, Stay -> end]
var graph := FlowGraph.new()
var start_id := graph.add_node(FlowStartNode.new())
var ready_id := graph.add_node(ready_line)
var go_id := graph.add_node(go_line)
var door_id := graph.add_node(door_node)
var choice_id := graph.add_node(choice)
var ending_id := graph.add_node(ending_node)
var end_id := graph.add_node(FlowEndNode.new())
graph.connect_nodes(start_id, &"out", ready_id, &"in")
graph.connect_nodes(ready_id, &"out", go_id, &"in")
graph.connect_nodes(go_id, &"out", door_id, &"in")
graph.connect_nodes(door_id, &"out", choice_id, &"in")
graph.connect_nodes(choice_id, choice.get_option_port(0), ending_id, &"in")
graph.connect_nodes(choice_id, choice.get_option_port(1), end_id, &"in")

# The player wires everything once
$FlowGraphPlayer.graph = graph
$FlowGraphPlayer.voice_player = ^"../VoicePlayer"
$FlowGraphPlayer.cutscene_player = ^"../CutscenePlayer"
$CutscenePlayer.video_player = ^"../Video"
$CutscenePlayer.subtitle_player = ^"../SubtitlePlayer"
$SubtitleLabel.player = ^"../SubtitlePlayer"
$FlowGraphPlayer.play()
```

**C#**
```csharp
// Speakers: Ben has no recordings, so his lines are spoken by text to speech.
var anna = new DialogueSpeaker { Id = "anna", DisplayName = "Anna" };
var ben = new DialogueSpeaker { Id = "ben", DisplayName = "Ben", TtsPersona = new TtsPersona() };
var speakers = new DialogueSpeakers();
speakers.AddSpeaker(anna);
speakers.AddSpeaker(ben);
SubtitleServer.Speakers = speakers;

// Line with a recorded voice
var readyLine = new DialogueLineNode { Speaker = "anna", Text = "Ready?", VoicePath = "res://voice/anna_ready.ogg" };

// Line without a recording: the speaker's persona speaks it
var goLine = new DialogueLineNode { Speaker = "ben", Text = "Let's go." };

// Scene cutscene
var door = new Cutscene { ScenePath = "res://cutscenes/door.tscn", Animation = "open" };
var doorNode = new FlowCutsceneNode { Cutscene = door };

// Choice
var choice = new DialogueChoiceNode
{
    Options = [new DialogueOption { Text = "Follow" }, new DialogueOption { Text = "Stay" }],
};

// Video cutscene
var ending = new Cutscene { VideoPath = "res://cutscenes/ending.ogv", VideoAudioLocales = ["en", "de", "fr"] };
var endingNode = new FlowCutsceneNode { Cutscene = ending };

// Graph: ready -> go -> door -> choice [Follow -> ending, Stay -> end]
var graph = new FlowGraph();
int startId = graph.AddNode(new FlowStartNode());
int readyId = graph.AddNode(readyLine);
int goId = graph.AddNode(goLine);
int doorId = graph.AddNode(doorNode);
int choiceId = graph.AddNode(choice);
int endingId = graph.AddNode(endingNode);
int endId = graph.AddNode(new FlowEndNode());
graph.ConnectNodes(startId, "out", readyId, "in");
graph.ConnectNodes(readyId, "out", goId, "in");
graph.ConnectNodes(goId, "out", doorId, "in");
graph.ConnectNodes(doorId, "out", choiceId, "in");
graph.ConnectNodes(choiceId, choice.GetOptionPort(0), endingId, "in");
graph.ConnectNodes(choiceId, choice.GetOptionPort(1), endId, "in");

// The player wires everything once
var player = GetNode<FlowGraphPlayer>("FlowGraphPlayer");
player.Graph = graph;
player.VoicePlayer = "../VoicePlayer";
player.CutscenePlayer = "../CutscenePlayer";
GetNode<CutscenePlayer>("CutscenePlayer").VideoPlayer = "../Video";
GetNode<CutscenePlayer>("CutscenePlayer").SubtitlePlayer = "../SubtitlePlayer";
GetNode<SubtitleLabel>("SubtitleLabel").Player = "../SubtitlePlayer";
player.Play();
```

**C++ (GDExtension)**
```cpp
// Speakers: Ben has no recordings, so his lines are spoken by text to speech.
Ref<DialogueSpeaker> anna;
anna.instantiate();
anna->set_id("anna");
anna->set_display_name("Anna");
Ref<DialogueSpeaker> ben;
ben.instantiate();
ben->set_id("ben");
ben->set_display_name("Ben");
Ref<TTSPersona> persona;
persona.instantiate();
ben->set_tts_persona(persona);
Ref<DialogueSpeakers> speakers;
speakers.instantiate();
speakers->add_speaker(anna);
speakers->add_speaker(ben);
SubtitleServer::get_singleton()->set_speakers(speakers);

// Lines
Ref<DialogueLineNode> ready_line;
ready_line.instantiate();
ready_line->set_speaker("anna");
ready_line->set_text("Ready?");
ready_line->set_voice_path("res://voice/anna_ready.ogg");
Ref<DialogueLineNode> go_line;
go_line.instantiate();
go_line->set_speaker("ben");
go_line->set_text("Let's go.");

// Cutscenes
Ref<Cutscene> door;
door.instantiate();
door->set_scene_path("res://cutscenes/door.tscn");
door->set_animation("open");
Ref<FlowCutsceneNode> door_node;
door_node.instantiate();
door_node->set_cutscene(door);

// The player wires everything once
FlowGraphPlayer *player = get_node<FlowGraphPlayer>("FlowGraphPlayer");
player->set_graph(graph); // built like in "Dialogue Graphs"
player->set_voice_player(NodePath("../VoicePlayer"));
player->set_cutscene_player(NodePath("../CutscenePlayer"));
get_node<CutscenePlayer>("CutscenePlayer")->set_video_player(NodePath("../Video"));
get_node<CutscenePlayer>("CutscenePlayer")->set_subtitle_player(NodePath("../SubtitlePlayer"));
get_node<SubtitleLabel>("SubtitleLabel")->set_player(NodePath("../SubtitlePlayer"));
player->play();
```

## Lines: recorded voice and text to speech

A line is voiced in a fixed order (`DialogueLineNode.get_voice_source()`): the recorded `voice_path`, else the speaker's `tts_persona`, else text only. Recorded audio always wins. With `FlowGraphPlayer.voice_player` set, the player voices every waiting line by itself and stops the voice when the line is left; Ben's line above needs no recording. Details: [Dialogue Graphs](Dialogue-Graphs#voice).

The subtitle of a line is edited in the [Subtitles Dock](Subtitles-Dock#dialogue-lines-and-video-cutscenes), which opens when the line is selected in the FlowGraph dock.

**GDScript**
```gdscript
print(ready_line.get_voice_source() == DialogueLineNode.VOICE_SOURCE_STREAM) # true
print(go_line.get_voice_source() == DialogueLineNode.VOICE_SOURCE_TTS)       # true
```

**C#**
```csharp
GD.Print(readyLine.GetVoiceSource() == DialogueLineNode.VoiceSource.Stream); // true
GD.Print(goLine.GetVoiceSource() == DialogueLineNode.VoiceSource.Tts);       // true
```

**C++ (GDExtension)**
```cpp
bool stream = ready_line->get_voice_source() == DialogueLineNode::VOICE_SOURCE_STREAM; // true
bool tts = go_line->get_voice_source() == DialogueLineNode::VOICE_SOURCE_TTS;          // true
```

## Scene cutscenes

A scene cutscene (`Cutscene.SOURCE_SCENE`) is a scene with an `AnimationPlayer`, for example the camera, the actors and the door. The `CutscenePlayer` instances it under `scene_parent` (default: itself), plays `animation` on its first `AnimationPlayer` (an empty `animation` plays its `autoplay` animation) and frees the scene afterwards.

- **Voices** are audio keys of the animation. The `SubtitlePlayer` follows the animation and shows the subtitle of each key (`subtitle_path` of its stream), so there is nothing to wire per cutscene.
- **Actions** are method and value tracks: the door opens at 5.43 s with a method key.
- **Loading.** `prepare()` builds the scene in slices (`LoadRequest.add_scene()`) and keeps it outside the tree until `play()`. Call it during a fade so the cutscene starts without a hitch. `play()` without `prepare()` prepares first and starts when the scene is loaded; `started` is emitted at that moment.
- **Current scene.** A cutscene with only an `animation` (`Cutscene.SOURCE_ANIMATION`) plays on `CutscenePlayer.animation_player` in the current scene.

**GDScript**
```gdscript
$CutscenePlayer.cutscene = door
$CutscenePlayer.prepare() # during the fade
$CutscenePlayer.started.connect(func(): print("Door cutscene started"))
$CutscenePlayer.finished.connect(func(): print("Door cutscene finished"))
$CutscenePlayer.play()
print(door.get_source() == Cutscene.SOURCE_SCENE) # true
print(door.get_length())                          # length of "open", read without instancing the scene
```

**C#**
```csharp
var cutscenes = GetNode<CutscenePlayer>("CutscenePlayer");
cutscenes.Cutscene = door;
cutscenes.Prepare(); // during the fade
cutscenes.Started += () => GD.Print("Door cutscene started");
cutscenes.Finished += () => GD.Print("Door cutscene finished");
cutscenes.Play();
GD.Print(door.GetSource() == Cutscene.Source.Scene); // true
GD.Print(door.GetLength());                          // length of "open", read without instancing the scene
```

**C++ (GDExtension)**
```cpp
CutscenePlayer *cutscenes = get_node<CutscenePlayer>("CutscenePlayer");
cutscenes->set_cutscene(door);
cutscenes->prepare(); // during the fade
cutscenes->connect("finished", callable_mp(this, &Game::_on_door_finished));
cutscenes->play();
bool is_scene = door->get_source() == Cutscene::SOURCE_SCENE; // true
double length = door->get_length();                           // length of "open", read without instancing the scene
```

## Video cutscenes

A video cutscene (`Cutscene.SOURCE_VIDEO`) plays a `VideoStream` on `CutscenePlayer.video_player`, a `VideoStreamPlayer` the game places and styles (usually full-screen). The stream is set for the cutscene and cleared afterwards, which releases the decoder and the file. The subtitles of the video come from its `subtitle_path` or a sidecar file. The sidecar is edited in the [Subtitles Dock](Subtitles-Dock#dialogue-lines-and-video-cutscenes), which shows the video's picture at the playhead.

**Voice languages.** Either one file per language (the video path follows the `audio` channel of [ResourceLocalizationServer](Class-ResourceLocalizationServer), see [Localization Catalogs](Localization-Catalogs)), or one video with one audio track per language: list the locales by track index in `video_audio_locales`. `get_video_audio_track()` picks the track for the current `audio` locale (`TranslationServer.set_locale_for("audio", ...)`): the first locale of its locale chain that is listed, else track `0`. Without `video_audio_locales` the player's `audio_track` stays as it is.

**GDScript**
```gdscript
TranslationServer.set_locale_for("audio", "de")
print(ending.get_video_audio_track()) # 1: the German track
TranslationServer.set_locale_for("audio", "de_AT")
print(ending.get_video_audio_track()) # 1: the parent locale "de"
print(ending.validate())              # []: nothing to report
```

**C#**
```csharp
TranslationServer.SetLocaleFor("audio", "de");
GD.Print(ending.GetVideoAudioTrack()); // 1: the German track
TranslationServer.SetLocaleFor("audio", "de_AT");
GD.Print(ending.GetVideoAudioTrack()); // 1: the parent locale "de"
GD.Print(ending.Validate().Length);    // 0: nothing to report
```

**C++ (GDExtension)**
```cpp
TranslationServer::get_singleton()->set_locale_for("audio", "de");
int track = ending->get_video_audio_track(); // 1: the German track
PackedStringArray problems = ending->validate(); // empty
```

`validate()` reports a cutscene with nothing to play, a `scene_path` and a `video_path` at once (the video wins), `video_audio_locales` without a video, and empty or duplicate locales. The Inspector shows the same problems under the read-only preview of the source, length, subtitles, audio tracks and skip rule.

## Skipping

A cutscene is `skippable` by default. Pressing `skip_action` (default `ui_cancel`) skips it; with `Cutscene.skip_hold_time` above `0` the action must be held that long, and `skip_progress(ratio)` drives a "hold to skip" ring (`0.0` again on release). `skip()` does the same from code. `skippable = false` blocks both.

The Inspector preview of a cutscene names the action: `Skipping: press CutscenePlayer.skip_action (default: ui_cancel)`, or `hold ... for 1.50 s`. `CutscenePlayer` shows a configuration warning when `skip_action` is empty or not in the Input Map: then only `skip()` skips the cutscene.

What a skip does:

| Source | On skip |
|---|---|
| Scene or current-scene animation | seeks to the end with update: value and Bezier tracks get their **end values**; each method track calls its **last key at or before the end once**. Keys in between are **not** called. Audio keys stop. |
| Video | stops at once: picture, audio and subtitles |

- **Actions that must always happen** go on the last key of their track, or into the graph after the cutscene. Do not rely on a middle key.
- After a skip the signals are `skipped`, then `finished`; an instanced scene is freed and the `SubtitlePlayer` gets its previous `sync_node` back. A cutscene that plays to its end only emits `finished`.
- `skip()` while the cutscene still loads cancels the load and emits both signals.
- `stop()` ends a cutscene without its end state and without signals, like `AnimationPlayer.stop()`.
- In a flow graph a `FlowCutsceneNode` continues on `finished`, so played and skipped cutscenes behave the same. A cutscene that cannot play (no player, a missing animation, a file that does not load) prints an error and `finished` is emitted, so the graph never gets stuck.

**GDScript**
```gdscript
door.skippable = true
door.skip_hold_time = 1.0 # hold ui_cancel for one second
$CutscenePlayer.skip_action = &"ui_cancel"
$CutscenePlayer.skip_progress.connect(func(ratio: float): $SkipRing.value = ratio)
$CutscenePlayer.skipped.connect(func(): print("Skipped"))
$CutscenePlayer.skip() # from code
```

**C#**
```csharp
door.Skippable = true;
door.SkipHoldTime = 1.0; // hold ui_cancel for one second
var cutscenes = GetNode<CutscenePlayer>("CutscenePlayer");
cutscenes.SkipAction = "ui_cancel";
cutscenes.SkipProgress += ratio => GetNode<TextureProgressBar>("SkipRing").Value = ratio;
cutscenes.Skipped += () => GD.Print("Skipped");
cutscenes.Skip(); // from code
```

**C++ (GDExtension)**
```cpp
door->set_skippable(true);
door->set_skip_hold_time(1.0); // hold ui_cancel for one second
cutscenes->set_skip_action("ui_cancel");
cutscenes->connect("skip_progress", callable_mp(this, &Game::_on_skip_progress));
cutscenes->connect("skipped", callable_mp(this, &Game::_on_skipped));
cutscenes->skip(); // from code
```

## Animations without a cutscene

A `FlowAnimationNode` plays an animation of `FlowGraphPlayer.animation_player` for gameplay: a door, a puzzle, a state machine of your own. It has no skipping, no subtitles and no screen takeover. With `wait_until_finished = true` (the default) the graph continues when the animation ends; with `false` the animation starts and the graph goes on at once. Leaving the node early lets the animation run on; a `FlowCutsceneNode` left early stops its cutscene.

**GDScript**
```gdscript
var open := FlowAnimationNode.new()
open.animation = &"door/open"
open.wait_until_finished = false
$FlowGraphPlayer.animation_player = ^"../DoorAnimations"
```

**C#**
```csharp
var open = new FlowAnimationNode { Animation = "door/open", WaitUntilFinished = false };
GetNode<FlowGraphPlayer>("FlowGraphPlayer").AnimationPlayer = "../DoorAnimations";
```

**C++ (GDExtension)**
```cpp
Ref<FlowAnimationNode> open;
open.instantiate();
open->set_animation("door/open");
open->set_wait_until_finished(false);
get_node<FlowGraphPlayer>("FlowGraphPlayer")->set_animation_player(NodePath("../DoorAnimations"));
```

Without `animation_player` or `cutscene_player` the node waits and the game handles `node_waiting`, like a dialogue line. Restoring a [FlowGraphState](Class-FlowGraphState) emits `node_waiting` again, so the animation or cutscene restarts from its beginning: the position is not saved.

## Further

### Platforms

Cutscenes run on Windows, Linux, macOS, Android, iOS and Web.

- **Web:** single-threaded, so `prepare()` loads during the following frames; call it during a fade. Video decoding is software-only and runs on the main thread: use 720p. Files come from the PCK or `user://`. Audio starts only after the first user input, so a voice may be silent until then. A `CutscenePlayer` processes only while the skip action is held.
- **Mobile and Web memory:** the instanced scene and the video stream are released when the cutscene ends.
- **Text to speech** needs a speech engine of the platform; without one a line stays text only.

### Not included

- No timed text to speech inside a cutscene: its length is unknown before it is spoken. Put a `DialogueLineNode` with `ADVANCE_MODE_AFTER_VOICE` between two cutscenes.
- No branching inside a cutscene: use graph, cutscene, choice, cutscene.
- No `AnimationTree` as a clock.
- No saved position: a restored cutscene restarts.

## Measurements

None measured yet. Planned: `prepare()` time of a scene cutscene and of a video cutscene on desktop and on the Web export.

- Previous: [Dialogue Graphs](Dialogue-Graphs)

Issue: #486

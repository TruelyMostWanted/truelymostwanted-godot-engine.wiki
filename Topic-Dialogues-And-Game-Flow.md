# Dialogues and Game Flow

![Dialogues and Game Flow: Tell stories, change scenes and count what happens](images/Home/header-dialogues-and-game-flow.webp)

Tell stories, change scenes and count what happens. Choose a guide below.

<!-- toc -->
**Contents**

1\. [Flow graphs and dialogues](#flow-graphs-and-dialogues)<br>
2\. [Game flow](#game-flow)<br>
3\. [Coming in 0.4.0](#coming-in-040)
<!-- /toc -->

## Flow graphs and dialogues

<table>
<tr>
<td width="38%"><a href="Flow-Graphs"><img src="images/Home/guides/Flow-Graphs.webp" alt="Flow graphs" width="100%"></a></td>
<td><b><a href="Flow-Graphs">Flow graphs</a></b><br>Describe dialogues, quests, tutorials and scripted sequences as data. A <code>FlowGraph</code> is a resource that holds nodes with typed ports and the connections between them.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Flow-Graph-Playback">Flow graph playback</a></b><br>Run a FlowGraph: FlowGraphPlayback walks the graph node by node, FlowGraphPlayer plays it in the scene tree.</td>
</tr>
<tr>
<td width="38%"><a href="Flow-Graph-Editor"><img src="images/Home/guides/Flow-Graph-Editor.webp" alt="Flow graph editor" width="100%"></a></td>
<td><b><a href="Flow-Graph-Editor">Flow graph editor</a></b><br>Edit a FlowGraph visually in the FlowGraph dock at the bottom of the editor, the way you edit a VisualShader or an AnimationTree: add nodes, drag connections between typed ports, group nodes in frames and type node properties right in the graph.</td>
</tr>
<tr>
<td width="38%"><a href="Flow-Graph-Debugger"><img src="images/Home/guides/Flow-Graph-Debugger.webp" alt="Flow graph debugger" width="100%"></a></td>
<td><b><a href="Flow-Graph-Debugger">Flow graph debugger</a></b><br>While the game runs from the editor, the FlowGraph dock highlights the node each FlowGraphPlayback is on.</td>
</tr>
<tr>
<td width="38%"><a href="Flow-Graph-Formats"><img src="images/Home/guides/Flow-Graph-Formats.webp" alt="Flow graph formats" width="100%"></a></td>
<td><b><a href="Flow-Graph-Formats">Flow graph formats</a></b><br>Save and load a FlowGraph as readable text: as a Mermaid flowchart (<code>.mmd</code>), which renders on GitHub and in many tools, or with the text formats of <code>ResourceTextSerializer</code> (JSON, YAML, TOML) for full data.</td>
</tr>
<tr>
<td width="38%"><a href="Dialogue-Graphs"><img src="images/Home/guides/Dialogue-Graphs.webp" alt="Dialogue graphs" width="100%"></a></td>
<td><b><a href="Dialogue-Graphs">Dialogue graphs</a></b><br>Write dialogue as a FlowGraph: DialogueLineNode says a line, DialogueChoiceNode offers DialogueOptions.</td>
</tr>
<tr>
<td width="38%"><a href="Dialogue-Speakers"><img src="images/Home/guides/Dialogue-Speakers.webp" alt="Dialogue speakers" width="100%"></a></td>
<td><b><a href="Dialogue-Speakers">Dialogue speakers</a></b><br>Describe every speaker of a game once: the name in the subtitles language, a portrait, a color and a text-to-speech voice.</td>
</tr>
<tr>
<td width="38%"><a href="Dialogue-And-Cutscenes"><img src="images/Home/guides/Dialogue-And-Cutscenes.webp" alt="Dialogue and cutscenes" width="100%"></a></td>
<td><b><a href="Dialogue-And-Cutscenes">Dialogue and cutscenes</a></b><br>Voiced dialogue and cutscenes in one flow graph: a line with a recorded voice, a line spoken by text to speech, a scene cutscene, a choice and a video cutscene.</td>
</tr>
</table>

## Game flow

<table>
<tr>
<td width="38%"><a href="Time"><img src="images/Home/guides/Time.webp" alt="Time" width="100%"></a></td>
<td><b><a href="Time">Time</a></b><br>Time in your game: real time, session time, play time and an in-game clock, all on one server (<code>TimeServer</code>).</td>
</tr>
<tr>
<td width="38%"><a href="Scene-Transitions"><img src="images/Home/guides/Scene-Transitions.webp" alt="Scene Transitions" width="100%"></a></td>
<td><b><a href="Scene-Transitions">Scene Transitions</a></b><br>Change scenes behind a screen that fades in, loads the next scene in the background, shows progress and tips, and fades out over the new scene.</td>
</tr>
<tr>
<td width="38%"><a href="Commands"><img src="images/Home/guides/Commands.webp" alt="Commands" width="100%"></a></td>
<td><b><a href="Commands">Commands</a></b><br>Commands: console commands, a chat line, a console and cheat codes.</td>
</tr>
<tr>
<td width="38%"><a href="Statistics"><img src="images/Home/guides/Statistics.webp" alt="Statistics" width="100%"></a></td>
<td><b><a href="Statistics">Statistics</a></b><br>Statistics: counters with limits and packs, change signals, controls and store sync.</td>
</tr>
<tr>
<td width="38%"><a href="Achievements"><img src="images/Home/guides/Achievements.webp" alt="Achievements" width="100%"></a></td>
<td><b><a href="Achievements">Achievements</a></b><br>Games reward goals: the first kill, 100 kills, a level without dying. An achievement unlocks when statistics reach a value, or when the game says so.</td>
</tr>
<tr>
<td colspan="2"><b><a href="Seeds">Seeds</a></b><br>Seeds and named random streams.</td>
</tr>
</table>

## Coming in 0.4.0

- [Add an event bus for broadcast events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/921)
- [Support transition screens from tweens](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/963)
- [Add a CallablePad that calls functions](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955)
- [Add an EventPad that sends events](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239) · Guide: [Event boards](Event-Boards)
- [Add EnvironmentTransition and the areas that change the environment](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) · Guide: [Environment transition areas](Environment-Transition-Areas)

[Home](Home) · Previous topic: [User Interface](Topic-User-Interface) · Next topic: [Performance and Editor](Topic-Performance-And-Editor)

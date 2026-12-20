# Flow graph debugger

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#276](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/276) [!316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/316)

While the game runs from the editor, the **FlowGraph** dock highlights the node each [FlowGraphPlayback](Class-FlowGraphPlayback) is on. Follow a dialogue or quest live, see where it waits, and find out why it took the wrong branch.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > **Flow Graph Debugger**

To follow along, open the folder `flow-graph-debugger/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing). Its graph `resources/debug_dialogue.tres` waits 1.5 seconds ("greet"), enters a subgraph that waits another 1.5 seconds, waits once more ("bye") and ends. The scene `scenes/example_gd.tscn` plays this graph with two `FlowGraphPlayer` nodes, the second one 0.7 seconds after the first.

<!-- toc -->
**Contents**

1\. [Watch a running graph](#watch-a-running-graph)<br>
2\. [Several playbacks](#several-playbacks)<br>
3\. [Follow into subgraphs](#follow-into-subgraphs)<br>
4\. [Which graphs can be shown](#which-graphs-can-be-shown)<br>
5\. [Cost and release exports](#cost-and-release-exports)<br>
6\. [The message, for your own debugger tools](#the-message-for-your-own-debugger-tools)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Platforms](#platforms)<br>
&emsp;7.2\. [Limitations](#limitations)<br>
&emsp;7.3\. [Related](#related)
<!-- /toc -->

## Watch a running graph

Double-click `debug_dialogue.tres` to open it in the FlowGraph dock (see [Flow Graph Editor](Flow-Graph-Editor)), then open `scenes/example_gd.tscn` and run it with **Run Current Scene** (<kbd>F6</kbd>). As soon as a playback runs this graph, the title bar of its current node takes the editor's accent color. A waiting node stays highlighted until the game calls `advance()` or `choose()`, or the wait ends.

Nothing needs to be added to the game: every [FlowGraphPlayback](Class-FlowGraphPlayback), also the one inside a `FlowGraphPlayer`, reports itself while the game runs from the editor.

A second after the start, both players wait in the first Wait node. The toolbar shows the playback selector and the **Follow** button:

![FlowGraph dock while example_gd.tscn runs: the first Wait node is highlighted, the toolbar shows "Playback 1: debug_dialogue.tres (waiting)" and Follow](images/Flow-Graph-Debugger/running.png)

## Several playbacks

When playbacks run in the open graph, the selector lists them in the order they started: **Playback 1: debug_dialogue.tres**, **Playback 2: debug_dialogue.tres**, with **(waiting)** while a playback waits. Hover an entry to see the instance id of the playback, the same number the remote inspector shows. The first one is picked for you; pick another to watch it. The selector and **Follow** disappear when no playback runs in the graph any more.

## Follow into subgraphs

While the selected playback is inside a [FlowSubgraphNode](Class-FlowSubgraphNode), the outer graph highlights that Subgraph node, so you still see where it is:

![The outer graph while the first playback is inside the subgraph: the Subgraph node is highlighted](images/Flow-Graph-Debugger/subgraph.png)

Press **Follow** to go along. The dock then opens the graph the selected playback is in: the subgraph's graph when the playback enters it, and the outer graph again when it returns. At every step the view moves to the active node. Here the dock shows the subgraph with its own Start, Wait and End nodes:

![The dock following the playback into the subgraph: Start, the highlighted Wait node and End of the inner graph](images/Flow-Graph-Debugger/follow.png)

Release **Follow** to look around or edit while the game keeps running; the highlight stays. When the game stops, **Follow** is released by itself, so the next run starts without it.

## Which graphs can be shown

The game and the editor match graphs by their resource path:

- A graph saved as its own file, like `res://flow-graph-debugger/resources/debug_dialogue.tres`, is always shown.
- A graph built into a file, like the subgraph inside `debug_dialogue.tres` or the `graph` of a `FlowGraphPlayer` in a scene (`res://level.tscn::FlowGraph_k2x8p`), is shown while that file is open in the editor.
- A graph created in code, made with `duplicate()` or marked *Local to Scene* has no path: its playback is listed, but there is nothing to highlight.

## Cost and release exports

- **Release exports:** the reporting code is not compiled in (`DEBUG_ENABLED` only). No messages, no cost.
- **Debug builds without a debugger** (an exported debug build started on its own, unit tests): the hook is not installed; one pointer compare per entered node.
- **With the debugger attached:** each playback sends at most one small message per frame, with its latest state. A playback that walks through hundreds of nodes in one frame sends one message, so the debugger queue can't overflow.

## The message, for your own debugger tools

The game sends `flow_graph:playback` through `EngineDebugger`. Any `EditorDebuggerPlugin` that captures `flow_graph` receives it, next to the built-in dock. The data array holds, in this order: the instance id of the playback (`int`), the path of the graph that was started, the path of the graph the current node is in (it differs inside subgraphs), the current node id (`-1` when none), whether it is playing (`false` once it finished, stopped or was freed; the last message for this id) and whether it is waiting.

Example: an editor plugin that prints every step.

**GDScript**
```gdscript
@tool
extends EditorPlugin

class FlowLog extends EditorDebuggerPlugin:
	func _has_capture(capture: String) -> bool:
		return capture == "flow_graph"

	func _capture(message: String, data: Array, session_id: int) -> bool:
		if message != "flow_graph:playback":
			return false
		print("Playback %d: node %d in %s, playing %s" % [data[0], data[3], data[2], data[4]])
		return false # Let the FlowGraph dock see it too.

var log := FlowLog.new()

func _enter_tree() -> void:
	add_debugger_plugin(log)

func _exit_tree() -> void:
	remove_debugger_plugin(log)
```

**C#**
```csharp
using Godot;

[Tool]
public partial class FlowLogPlugin : EditorPlugin
{
    private partial class FlowLog : EditorDebuggerPlugin
    {
        public override bool _HasCapture(string capture) => capture == "flow_graph";

        public override bool _Capture(string message, Godot.Collections.Array data, int sessionId)
        {
            if (message != "flow_graph:playback")
                return false;
            GD.Print($"Playback {(long)data[0]}: node {(int)data[3]} in {(string)data[2]}, playing {(bool)data[4]}");
            return false; // Let the FlowGraph dock see it too.
        }
    }

    private readonly FlowLog _log = new();

    public override void _EnterTree() => AddDebuggerPlugin(_log);
    public override void _ExitTree() => RemoveDebuggerPlugin(_log);
}
```

**C++ (GDExtension)**
```cpp
class FlowLog : public EditorDebuggerPlugin {
	GDCLASS(FlowLog, EditorDebuggerPlugin);

protected:
	static void _bind_methods() {}

public:
	bool _has_capture(const String &p_capture) const override { return p_capture == "flow_graph"; }

	bool _capture(const String &p_message, const Array &p_data, int32_t p_session_id) override {
		if (p_message != "flow_graph:playback") {
			return false;
		}
		UtilityFunctions::print("Playback ", p_data[0], ": node ", p_data[3], " in ", p_data[2], ", playing ", p_data[4]);
		return false; // Let the FlowGraph dock see it too.
	}
};
// In your EditorPlugin: add_debugger_plugin(memnew(FlowLog)) in _enter_tree(), remove_debugger_plugin() in _exit_tree().
```

Return `false` from `_capture()` so the FlowGraph dock keeps working; Godot hands the message to every plugin that captures `flow_graph`.

## Further

### Platforms

The debugger works wherever the game runs with the editor's debugger attached: Windows, Linux, macOS, Android and iOS (one-click deploy / remote debug) and Web (run in browser). Single-threaded Web builds are fine: messages are collected and sent once per frame from the main loop. Release exports on all platforms contain none of it.

### Limitations

- Breakpoints, stepping and editing variables of the running game are not part of this feature.
- A built-in graph is matched only while its scene is open in the editor.
- The selector lists playbacks of the edited graph; to watch a playback of another graph, open that graph.

### Related

- Test project: `flow-graph-debugger/` (graph, Example and Test scenes in GDScript and C#).
- Issue: #276

- Previous: [Flow Graph Formats](Flow-Graph-Formats)

# Flow graph debugger

While the game runs from the editor, the **FlowGraph** dock highlights the node each [FlowGraphPlayback](Class-FlowGraphPlayback) is on. Follow a dialogue or quest live, see where it waits, and find out why it took the wrong branch.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > **Flow Graph Debugger**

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
&emsp;7.2\. [Limitations](#limitations)
<!-- /toc -->

## Watch a running graph

1. Open the graph in the FlowGraph dock (see [Flow graph editor](Flow-Graph-Editor)).
2. Run the project or the scene from the editor (<kbd>F5</kbd> / <kbd>F6</kbd>).
3. As soon as a playback runs this graph, the title bar of its current node takes the editor's accent color. A waiting node stays highlighted until the game calls `advance()`, `choose()` or the wait ends.

Nothing needs to be added to the game: every `FlowGraphPlayback`, also the one inside a `FlowGraphPlayer`, reports itself.

## Several playbacks

When playbacks run in the edited graph, the graph toolbar shows a selector: **Playback &lt;id&gt;**, with **(waiting)** while the playback waits. The id is the instance id of the playback, the same number the remote inspector shows. The first one is picked automatically; pick another to watch it. The selector disappears when no playback runs in the graph.

## Follow into subgraphs

Press **Follow** in the graph toolbar. The dock then:

- opens the graph the selected playback is in: a [FlowSubgraphNode](Class-FlowSubgraphNode)'s graph when the playback enters it, and the outer graph again when it returns;
- centers the view on the active node at every step.

Release **Follow** to look around or edit while the game keeps running; the highlight stays.

## Which graphs can be shown

The game and the editor match graphs by **resource path**:

| Graph | Path | Shown |
|---|---|---|
| Saved as its own file | `res://dialogue/intro.tres` | yes |
| Built into a scene (e.g. the `graph` of a `FlowGraphPlayer`) | `res://level.tscn::FlowGraph_k2x8p` | yes, while that scene is open in the editor |
| Created in code, `duplicate()`d, or *Local to Scene* | empty | no (listed, but nothing to highlight) |

## Cost and release exports

- **Release exports:** the reporting code is not compiled in (`DEBUG_ENABLED` only). No messages, no cost.
- **Debug builds without a debugger** (exported debug build started on its own, unit tests): the hook is not installed; one pointer compare per entered node.
- **With the debugger attached:** each playback sends at most one small message per frame, with its latest state. A playback that walks through hundreds of nodes in one frame sends one message, so the debugger queue can't overflow.

## The message, for your own debugger tools

The game sends `flow_graph:playback` through `EngineDebugger`. Any `EditorDebuggerPlugin` that captures `flow_graph` receives it, next to the built-in dock. Data:

| Index | Type | Meaning |
|---|---|---|
| 0 | `int` | instance id of the playback |
| 1 | `String` | path of the graph that was started |
| 2 | `String` | path of the graph the current node is in (differs inside subgraphs) |
| 3 | `int` | current node id, `-1` when none |
| 4 | `bool` | playing; `false` once the playback finished, stopped or was freed (last message for this id) |
| 5 | `bool` | waiting |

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

Works wherever the game runs with the editor's debugger attached: Windows, Linux, macOS, Android and iOS (one-click deploy / remote debug) and Web (run in browser). Single-threaded Web builds are fine: messages are collected and sent once per frame from the main loop. Release exports on all platforms contain none of it.

### Limitations

- Breakpoints, stepping and editing variables of the running game are not part of this feature.
- A built-in graph is matched only while its scene is open in the editor.
- The selector lists playbacks of the edited graph; to watch a playback of another graph, open that graph.

- Previous: [Flow Graph Formats](Flow-Graph-Formats)

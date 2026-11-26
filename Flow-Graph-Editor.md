# Flow graph editor

Edit a [FlowGraph](Class-FlowGraph) visually in a bottom dock, the way you edit a VisualShader or an AnimationTree: add nodes, drag connections between typed ports, group nodes in frames and type node properties directly in the graph. Every change can be undone.

*Flow graph series:* [Flow Graphs](Flow-Graphs) > **Flow Graph Editor** > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

<!-- toc -->
**Contents**

1\. [Open the editor](#open-the-editor)<br>
2\. [Add nodes](#add-nodes)<br>
3\. [Connect ports](#connect-ports)<br>
4\. [Edit node properties](#edit-node-properties)<br>
5\. [Frames](#frames)<br>
6\. [Copy, paste, duplicate, delete](#copy-paste-duplicate-delete)<br>
7\. [Validation](#validation)<br>
8\. [Your own node types in the editor](#your-own-node-types-in-the-editor)<br>
9\. [Undo and redo](#undo-and-redo)<br>
10\. [Further](#further)<br>
&emsp;10.1\. [Platforms](#platforms)<br>
&emsp;10.2\. [Limitations](#limitations)
<!-- /toc -->

## Open the editor

- Select a `FlowGraph` resource: double-click a `.tres` in the FileSystem dock, or click a graph property in the inspector (for example `graph` of a `FlowGraphPlayer`). The **FlowGraph** dock opens at the bottom.
- The inspector of a `FlowGraph` has an **Open Graph Editor** button, in case the dock was closed.
- The dock can float in its own window (dock menu → **Make Floating**), useful for big graphs on a second screen.


![FlowGraph dock with a graph open](images/Flow-Graph-Editor/flow-graph-dock.png)

## Add nodes

- Right-click the graph → **Add Node...**, or press **Add Node...** in the graph toolbar.
- The dialog lists all node types by category: the built-in nodes and every script class that extends `FlowNode` (GDScript `class_name`, C# `[GlobalClass]`), also when the script extends another node type. Type to filter, press Enter or double-click to add.
- The first **Start** node added becomes the start of the graph.

## Connect ports

- Drag from an output (right side) to an input (left side). White ports are **flow**, colored ports are **data**; each data type has its own color, grey means "Any".
- The editor only accepts connections that the graph accepts: flow to flow, data to data of a fitting type (`int` fits `float`, "Any" fits everything).
- A flow output leads to one place and a data input reads one value: a new connection to such a port replaces the old one.
- Drag a connection into empty space: the add-node dialog opens with only the node types that have a fitting port. The new node is placed there and connected.
- Drag a connection end away from an input to remove the connection.

## Edit node properties

- Click a node: its properties show in the inspector.
- Node types can show properties directly in the graph node (`FlowNode._get_inline_properties()`), for example the variable name of a variable node. Writers can type text right in the graph.

## Frames

- Select nodes, right-click → **Add Frame Around Selection**. The frame grows with its nodes; drag nodes onto a frame to add them.
- Moving a frame moves its nodes. Click a frame to edit its title and color in the inspector.

## Copy, paste, duplicate, delete

Standard shortcuts in the graph: <kbd>Ctrl+C</kbd>, <kbd>Ctrl+X</kbd>, <kbd>Ctrl+V</kbd>, <kbd>Ctrl+D</kbd> (duplicate), <kbd>Delete</kbd>. Pasted nodes are deep copies; connections between the copied nodes are kept.

## Validation

After each change the editor runs `FlowGraph.validate()`. Nodes with issues show a warning icon in the title bar (hover it for the messages). Issues of the whole graph, such as a missing start node, show below the graph.

## Your own node types in the editor

The editor calls your node's virtuals (`_get_input_ports()`, `_get_title()`, ...) only if the script runs in the editor: mark it `@tool` (GDScript) or `[Tool]` (C#). Without it the node shows without ports and with a warning; its saved connections stay untouched. C#: build the project, then reopen the graph.

**GDScript**
```gdscript
@tool
class_name SayNode
extends FlowNode

@export var text := ""

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("in")]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("out")]

func _get_category() -> String:
	return "Dialogue"

func _get_inline_properties() -> PackedStringArray:
	return ["text"]
```

**C#**
```csharp
using Godot;
using Godot.Collections;

[Tool, GlobalClass]
public partial class SayNode : FlowNode
{
    [Export] public string Text { get; set; } = "";

    public override Array<FlowPort> _GetInputPorts() => new() { FlowPort.CreateFlow("in") };
    public override Array<FlowPort> _GetOutputPorts() => new() { FlowPort.CreateFlow("out") };
    public override string _GetCategory() => "Dialogue";
    public override string[] _GetInlineProperties() => new[] { "text" };
}
```

**C++ (GDExtension)**
```cpp
class SayNode : public FlowNode {
	GDCLASS(SayNode, FlowNode);

	String text;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_text", "text"), &SayNode::set_text);
		ClassDB::bind_method(D_METHOD("get_text"), &SayNode::get_text);
		ADD_PROPERTY(PropertyInfo(Variant::STRING, "text"), "set_text", "get_text");
	}

public:
	void set_text(const String &p_text) { text = p_text; }
	String get_text() const { return text; }

	TypedArray<FlowPort> _get_input_ports() const override { return Array::make(FlowPort::create_flow("in")); }
	TypedArray<FlowPort> _get_output_ports() const override { return Array::make(FlowPort::create_flow("out")); }
	String _get_category() const override { return "Dialogue"; }
	PackedStringArray _get_inline_properties() const override { return PackedStringArray({ "text" }); }
};
// GDREGISTER_CLASS(SayNode); GDExtension classes always run in the editor.
```

## Undo and redo

Adding, removing, moving, connecting, disconnecting, pasting, frames and inline property edits are undo steps (<kbd>Ctrl+Z</kbd> / <kbd>Ctrl+Shift+Z</kbd>). Where they land follows Godot's rule for resources:

- A graph **built into a scene** (for example the `graph` of a `FlowGraphPlayer` that is not saved as a file) uses the history of that scene.
- A graph saved as its **own `.tres`** uses the global history.

Node ids stay the same across undo and redo, so ids you stored elsewhere stay valid.

## Further

### Platforms

The editor is part of the editor build only (`modules/flow_graph/editor/`, `TOOLS_ENABLED`); export templates for Windows, Linux, macOS, Android, iOS and Web don't contain it. It runs wherever the Godot editor runs, including the Android editor and the Web editor.

### Limitations

- A node can't be dragged out of a frame; delete the frame and add it again around the nodes you want.
- The highlight of the active node while a game runs is part of the [Flow Graph Debugger](Flow-Graph-Debugger).

- Previous: [Flow Graphs](Flow-Graphs) · Next: [Flow Graph Playback](Flow-Graph-Playback)

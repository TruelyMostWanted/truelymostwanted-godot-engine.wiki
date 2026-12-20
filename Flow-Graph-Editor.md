# Flow graph editor

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#257](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/257) [!315](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/315) [!328](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/328)

Edit a [FlowGraph](Class-FlowGraph) visually in the **FlowGraph** dock at the bottom of the editor, the way you edit a VisualShader or an AnimationTree: add nodes, drag connections between typed ports, group nodes in frames and type node properties right in the graph. Every change can be undone. What a graph is and how it runs is in [Flow Graphs](Flow-Graphs) and [Flow Graph Playback](Flow-Graph-Playback).

*Flow graph series:* [Flow Graphs](Flow-Graphs) > **Flow Graph Editor** > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

To follow along, open the folder `flow-graphs/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing): its graph `resources/flow_graph.tres` is the one on this page. It has a Start node, two **Has Item** nodes (the first the GDScript, the second the C# version of the custom node type from [Flow Graphs](Flow-Graphs#write-your-own-node-type); both look the same in the graph) in a frame called *Custom node types*, and an End node named `done`.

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
10\. [Further](#further)
<!-- /toc -->

## Open the editor

Double-click `flow_graph.tres` in the FileSystem dock. The inspector shows the graph, and the FlowGraph dock opens at the bottom with the view moved to the top left of the graph. The dock stays open while you select other objects, like the other docks; if you closed it, select the graph again. A graph inside another resource or a scene, such as the `graph` of a `FlowGraphPlayer`, opens the same way when you click it in the inspector.

The dock shows the four nodes from left to right. The white line from Start leads into the first Has Item node, and the **Item** fields are inline properties you can type into.

![FlowGraph dock with flow_graph.tres: Start, the frame "Custom node types" with two Has Item nodes (item key and item lamp), and End with the end name done](images/Flow-Graph-Editor/flow-graph-dock.png)

The dock can float in its own window (dock menu, **Make Floating**), which helps with big graphs on a second screen.

## Add nodes

Right-click an empty spot of the graph and pick **Add Node...**: the new node lands where you clicked. The **Add Node...** button in the graph toolbar puts it at a free spot below the existing nodes instead.

The **Add FlowNode** dialog lists all node types by category: the built-in nodes and every script class that extends `FlowNode` (a GDScript `class_name` or a C# `[GlobalClass]`). The Has Item nodes are under **Inventory**, the category their scripts return. Type to filter, then press **Create**, <kbd>Enter</kbd> or double-click.

A graph needs exactly one Start node, and its start node must be that Start node. If you delete it while another Start node is left, that one becomes the start.

## Connect ports

Drag from an output (right side) to an input (left side). White ports are **flow** ports, colored ports are **data** ports; each data type has its own color, grey means "Any". The editor only accepts what the graph accepts: flow to flow, and data to data of a fitting type (`int` fits `float`, "Any" fits everything). A flow output leads to one place and a data input reads one value, so a new connection to such a port replaces the old one.

Drop a connection on empty space and the add-node dialog opens with only the node types that have a fitting port; the new node is placed there and connected. To remove a connection, grab it at its input end and drag it away.

Try it in `flow_graph.tres` with the `no` output of the first Has Item node: drag it into empty space and pick **End**, and that path ends there.

## Edit node properties

Click a node to edit all its properties in the inspector. Properties a node type lists in `_get_inline_properties()` also show in the graph node itself: the **Item** of the Has Item nodes, the **End Name** of an End node, or the text of a dialogue line, so writers can type right in the graph. A [DialogueChoiceNode](Class-DialogueChoiceNode) has an **Add Option** button that adds an option with its own output port (see [Dialogue Graphs](Dialogue-Graphs)).

Each inline edit is an undo step of its own node: typing into two nodes one after the other gives two steps.

## Frames

A frame groups nodes under a title, like *Custom node types* in the example. Select some nodes, right-click and pick **Add Frame Around Selection**: the frame is fitted around the selection, with room for its title. Without a selection, you get an empty frame at the click.

- Drop a node onto a frame to add it. The frame grows with its nodes, and moving the frame moves them along.
- Click a frame to edit its **Title** and **Color** in the inspector; the graph shows the change at once.
- To take a node out, select it, right-click and pick **Detach from Frame**. The entry is enabled only when a selected node is in a frame.

Here the first Has Item node is selected and the context menu is open on it, with **Detach from Frame** enabled:

![Context menu over the selected Has Item node in the frame: Add Node..., Add Frame Around Selection, Detach from Frame](images/Flow-Graph-Editor/context-menu.png)

Frames are saved with the graph as [FlowFrame](Class-FlowFrame) entries (title, color, rectangle and node ids), so your own code and the Mermaid export see the same rectangle as the editor.

## Copy, paste, duplicate, delete

The usual shortcuts work in the graph: <kbd>Ctrl+C</kbd>, <kbd>Ctrl+X</kbd>, <kbd>Ctrl+V</kbd>, <kbd>Ctrl+D</kbd> (duplicate) and <kbd>Delete</kbd>. Pasted nodes are deep copies that keep their layout and the connections between them. They land at the mouse when it is over the graph, otherwise next to the originals; pasting again at the same place shifts each copy a bit, so copies don't hide each other.

## Validation

After each change the editor runs `FlowGraph.validate()`. A node with issues shows a warning icon in its title bar; hover it for the messages. Clear the **Item** of a Has Item node and the warning *No item is set.* appears; it comes from the node's `_get_configuration_warnings()`. Issues of the whole graph, such as a missing or a second Start node, show below the graph.

## Your own node types in the editor

The editor asks your node type for its ports, title and inline properties by calling its virtual methods, so the script has to run in the editor: mark it `@tool` (GDScript) or `[Tool]` (C#). Without that, the node shows without ports and with a warning, and its saved connections stay untouched. In C#, build the project, then open the graph again.

These are the lines that make the Has Item node from [Flow Graphs](Flow-Graphs#write-your-own-node-type) editor-ready, with **Item** typed in the graph:

**GDScript**
```gdscript
@tool
class_name HasItemNode
extends FlowNode

# ... item, ports and category as in Flow Graphs ...

func _get_inline_properties() -> PackedStringArray:
	return PackedStringArray(["item"])
```

**C#**
```csharp
[Tool]
[GlobalClass]
public partial class HasItemNodeCs : FlowNode
{
    // ... Item, ports and category as in Flow Graphs ...

    public override string[] _GetInlineProperties() => ["Item"];
}
```

**C++ (GDExtension)**
```cpp
// In the HasItemNode class from Flow Graphs. GDExtension classes always run in the editor.
PackedStringArray _get_inline_properties() const override {
	PackedStringArray properties;
	properties.push_back("item");
	return properties;
}
```

Inline properties are named as the inspector names them: `item` in GDScript and C++, `Item` for the C# property.

## Undo and redo

Adding, removing, moving, connecting, disconnecting, pasting, frame changes and inline edits are undo steps (<kbd>Ctrl+Z</kbd>, <kbd>Ctrl+Shift+Z</kbd>). Where they land follows Godot's rule for resources: a graph saved as its own file, like `flow_graph.tres`, uses the global history; a graph built into a scene uses the history of that scene.

Node ids stay the same across undo and redo, so ids you stored elsewhere stay valid.

## Further

- **Platforms:** the editor is part of the editor build only; export templates for Windows, Linux, macOS, Android, iOS and Web don't contain it. It runs wherever the Godot editor runs, including the Android editor and the Web editor.
- **Limitations:** dragging a node out of its frame makes the frame grow; use **Detach from Frame** to take it out. The highlight of the active node while the game runs is part of the [Flow Graph Debugger](Flow-Graph-Debugger).
- **Classes:** [FlowGraph](Class-FlowGraph), [FlowNode](Class-FlowNode), [FlowFrame](Class-FlowFrame), [FlowGraphValidation](Class-FlowGraphValidation).
- **Test project:** `flow-graphs/` (the graph, Example and Test scenes in GDScript and C#).
- Issues: #257, #401

- Previous: [Flow Graphs](Flow-Graphs) · Next: [Flow Graph Playback](Flow-Graph-Playback)

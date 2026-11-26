# FlowNode

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of all node types of a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [editor_comment](#editor_comment)<br>
&emsp;5.2\. [editor_position](#editor_position)<br>
&emsp;5.3\. [editor_size](#editor_size)<br>
&emsp;5.4\. [title_override](#title_override)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [_choose_exit](#_choose_exit)<br>
&emsp;6.2\. [_enter](#_enter)<br>
&emsp;6.3\. [_evaluate_output](#_evaluate_output)<br>
&emsp;6.4\. [_exit](#_exit)<br>
&emsp;6.5\. [_get_available_exits](#_get_available_exits)<br>
&emsp;6.6\. [_get_category](#_get_category)<br>
&emsp;6.7\. [_get_configuration_warnings](#_get_configuration_warnings)<br>
&emsp;6.8\. [_get_inline_properties](#_get_inline_properties)<br>
&emsp;6.9\. [_get_input_ports](#_get_input_ports)<br>
&emsp;6.10\. [_get_output_ports](#_get_output_ports)<br>
&emsp;6.11\. [_get_title](#_get_title)<br>
&emsp;6.12\. [_get_translatable_strings](#_get_translatable_strings)<br>
&emsp;6.13\. [_process_waiting](#_process_waiting)<br>
&emsp;6.14\. [find_input_port](#find_input_port)<br>
&emsp;6.15\. [find_output_port](#find_output_port)<br>
&emsp;6.16\. [get_category](#get_category)<br>
&emsp;6.17\. [get_configuration_warnings](#get_configuration_warnings)<br>
&emsp;6.18\. [get_inline_properties](#get_inline_properties)<br>
&emsp;6.19\. [get_input_ports](#get_input_ports)<br>
&emsp;6.20\. [get_output_ports](#get_output_ports)<br>
&emsp;6.21\. [get_title](#get_title)<br>
&emsp;6.22\. [get_translatable_strings](#get_translatable_strings)<br>
&emsp;6.23\. [notify_ports_changed](#notify_ports_changed)
<!-- /toc -->

## Description

A [FlowNode](Class-FlowNode) is one step of a [FlowGraph](Class-FlowGraph). It defines its ports ([FlowPort](Class-FlowPort)), its title and category, and warnings about its configuration. The graph owns the node ids; a node itself does not know its id. Use [`FlowGraph.find_node_id()`](Class-FlowGraph#find_node_id) to get it.

**Node types.** The built-in node types ([FlowStartNode](Class-FlowStartNode), [FlowEndNode](Class-FlowEndNode), [FlowBranchNode](Class-FlowBranchNode), [FlowExpressionNode](Class-FlowExpressionNode), [FlowGetVariableNode](Class-FlowGetVariableNode), [FlowSetVariableNode](Class-FlowSetVariableNode), [FlowEmitEventNode](Class-FlowEmitEventNode), [FlowSubgraphNode](Class-FlowSubgraphNode), [FlowWaitNode](Class-FlowWaitNode)) are subclasses. You add your own node types by extending [FlowNode](Class-FlowNode) in GDScript, in C# (with `[GlobalClass]`) or in C++ (GDExtension), and overriding the virtual methods below. Use properties for the settings of the node; they are saved with the graph like those of any resource. If your node needs different ports after a property changed, call `notify_ports_changed()`.

**Ports.** The ports are asked for once and cached. Call `notify_ports_changed()` when the result of `_get_input_ports()` or `_get_output_ports()` changes. A script override takes precedence over the ports of a built-in node type.

**Ownership.** A node belongs to at most one graph. [`FlowGraph.add_node()`](Class-FlowGraph#add_node) refuses a node that is still in another graph (or already in the same one); remove it with [`FlowGraph.remove_node()`](Class-FlowGraph#remove_node) first, or add a `duplicate()` of it.

**Runtime.** A [FlowGraphPlayback](Class-FlowGraphPlayback) plays the graph by calling the runtime virtual methods of the nodes: `_enter()`, `_choose_exit()`, `_exit()`, `_get_available_exits()`, `_evaluate_output()` and `_process_waiting()`. They are all `const` and take the playback. A node resource is shared data, so keep per-run values in the playback ([`FlowGraphPlayback.set_node_memory()`](Class-FlowGraphPlayback#set_node_memory)), not in properties. A script override takes precedence over the behavior of a built-in node type. See [Guide: Flow Graph Playback](Flow-Graph-Playback).

**GDScript**
```gdscript
class_name HasItemNode
extends FlowNode

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("in"), FlowPort.create_data("item", TYPE_STRING)]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("yes"), FlowPort.create_flow("no")]

func _get_category() -> String:
	return "Inventory"

func _get_inline_properties() -> PackedStringArray:
	return PackedStringArray(["title_override"])
```

**C#**
```csharp
[GlobalClass]
public partial class HasItemNode : FlowNode
{
    public override Godot.Collections.Array<FlowPort> _GetInputPorts()
    {
        return new Godot.Collections.Array<FlowPort>
        {
            FlowPort.CreateFlow("in"),
            FlowPort.CreateData("item", Variant.Type.String),
        };
    }

    public override Godot.Collections.Array<FlowPort> _GetOutputPorts()
    {
        return new Godot.Collections.Array<FlowPort>
        {
            FlowPort.CreateFlow("yes"),
            FlowPort.CreateFlow("no"),
        };
    }

    public override string _GetCategory() => "Inventory";
}
```

**C++ (GDExtension)**
```cpp
class HasItemNode : public FlowNode {
	GDCLASS(HasItemNode, FlowNode);

protected:
	static void _bind_methods() {}

public:
	TypedArray<FlowPort> _get_input_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_flow("in"));
		ports.push_back(FlowPort::create_data("item", Variant::STRING));
		return ports;
	}

	TypedArray<FlowPort> _get_output_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_flow("yes"));
		ports.push_back(FlowPort::create_flow("no"));
		return ports;
	}

	String _get_category() const override { return "Inventory"; }
};
// Register it with GDREGISTER_CLASS(HasItemNode) in the initialization function of the extension.
```

## Tutorials

- [Guide: Flow Graphs](Flow-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [editor_comment](#editor_comment) | `""` |
| `Vector2` | [editor_position](#editor_position) | `Vector2(0, 0)` |
| `Vector2` | [editor_size](#editor_size) | `Vector2(0, 0)` |
| `String` | [title_override](#title_override) | `""` |

## Methods

| Return | Signature |
|---|---|
| `StringName` | [_choose_exit](#_choose_exit)(playback: `FlowGraphPlayback`) virtual const |
| `FlowGraphPlayback.EnterResult` | [_enter](#_enter)(playback: `FlowGraphPlayback`) virtual const |
| `Variant` | [_evaluate_output](#_evaluate_output)(playback: `FlowGraphPlayback`, port: `StringName`) virtual const |
| `void` | [_exit](#_exit)(playback: `FlowGraphPlayback`) virtual const |
| `FlowExit[]` | [_get_available_exits](#_get_available_exits)(playback: `FlowGraphPlayback`) virtual const |
| `String` | [_get_category](#_get_category)() virtual const |
| `PackedStringArray` | [_get_configuration_warnings](#_get_configuration_warnings)() virtual const |
| `PackedStringArray` | [_get_inline_properties](#_get_inline_properties)() virtual const |
| `FlowPort[]` | [_get_input_ports](#_get_input_ports)() virtual const |
| `FlowPort[]` | [_get_output_ports](#_get_output_ports)() virtual const |
| `String` | [_get_title](#_get_title)() virtual const |
| `PackedStringArray[]` | [_get_translatable_strings](#_get_translatable_strings)() virtual const |
| `bool` | [_process_waiting](#_process_waiting)(playback: `FlowGraphPlayback`, delta: `float`) virtual const |
| `FlowPort` | [find_input_port](#find_input_port)(name: `StringName`) const |
| `FlowPort` | [find_output_port](#find_output_port)(name: `StringName`) const |
| `String` | [get_category](#get_category)() const |
| `PackedStringArray` | [get_configuration_warnings](#get_configuration_warnings)() const |
| `PackedStringArray` | [get_inline_properties](#get_inline_properties)() const |
| `FlowPort[]` | [get_input_ports](#get_input_ports)() const |
| `FlowPort[]` | [get_output_ports](#get_output_ports)() const |
| `String` | [get_title](#get_title)() const |
| `PackedStringArray[]` | [get_translatable_strings](#get_translatable_strings)() const |
| `void` | [notify_ports_changed](#notify_ports_changed)() |

## Property Descriptions

### editor_comment

`String` **editor_comment** = `""`
- `void set_editor_comment(value: String)`
- `String get_editor_comment()`

A free comment of the author that the graph editor shows with the node. It has no effect on the graph.

### editor_position

`Vector2` **editor_position** = `Vector2(0, 0)`
- `void set_editor_position(value: Vector2)`
- `Vector2 get_editor_position()`

The position of the node in the graph editor, in pixels. [`FlowGraph.add_node()`](Class-FlowGraph#add_node) sets it from its `position` argument.

### editor_size

`Vector2` **editor_size** = `Vector2(0, 0)`
- `void set_editor_size(value: Vector2)`
- `Vector2 get_editor_size()`

The size of the node in the graph editor, in pixels. `Vector2(0, 0)` means the editor picks the size.

### title_override

`String` **title_override** = `""`
- `void set_title_override(value: String)`
- `String get_title_override()`

If not empty, this text is the title of the node instead of the one from `_get_title()`.

## Method Descriptions

### _choose_exit

`StringName` **_choose_exit**(playback: `FlowGraphPlayback`) virtual const

Override to return the name of the flow output to leave through. The playback calls it after `_enter()` returned `ENTER_RESULT_CONTINUE`, and on [`FlowGraphPlayback.advance()`](Class-FlowGraphPlayback#advance) for a waiting node. Read data inputs with [`FlowGraphPlayback.get_input_value()`](Class-FlowGraphPlayback#get_input_value). If not overridden, the built-in behavior is used: [FlowBranchNode](Class-FlowBranchNode) returns `true` or `false` from `condition`; every other node returns its first flow output. An empty name, an unknown output or an output without a connection ends the graph.

### _enter

`FlowGraphPlayback.EnterResult` **_enter**(playback: `FlowGraphPlayback`) virtual const

Override to do the work of the node when the playback enters it. Return `ENTER_RESULT_CONTINUE` to go on through `_choose_exit()`, `ENTER_RESULT_WAIT` to hold the playback at this node (see [`FlowGraphPlayback.is_waiting()`](Class-FlowGraphPlayback#is_waiting)), or `ENTER_RESULT_END` to end the graph (or return from a subgraph). To wait for a signal, connect it to [`FlowGraphPlayback.advance`](Class-FlowGraphPlayback#advance) with `CONNECT_ONE_SHOT` here and return `ENTER_RESULT_WAIT`. If not overridden, the built-in behavior is used: [FlowSetVariableNode](Class-FlowSetVariableNode) writes its variable, [FlowEmitEventNode](Class-FlowEmitEventNode) emits its event, [FlowWaitNode](Class-FlowWaitNode) waits, [FlowEndNode](Class-FlowEndNode) ends; any other node continues.

### _evaluate_output

`Variant` **_evaluate_output**(playback: `FlowGraphPlayback`, port: `StringName`) virtual const

Override to return the value of the data output `port`. It is called each time another node reads the output, so the value is computed on demand and not cached. Read the inputs of this node with [`FlowGraphPlayback.get_input_value()`](Class-FlowGraphPlayback#get_input_value). If not overridden, the built-in behavior is used ([FlowExpressionNode](Class-FlowExpressionNode) evaluates its expression, [FlowGetVariableNode](Class-FlowGetVariableNode) returns its variable), otherwise the default value of the port.

### _exit

`void` **_exit**(playback: `FlowGraphPlayback`) virtual const

Override to clean up when the playback leaves the node: after `_choose_exit()`, `advance()`, `choose()` or `travel()`, and before [`node_exited`](Class-FlowGraphPlayback#node_exited) is emitted. For example, disconnect a signal that `_enter()` connected.

### _get_available_exits

`FlowExit[]` **_get_available_exits**(playback: `FlowGraphPlayback`) virtual const

Override to return the exits of the node as [FlowExit](Class-FlowExit)s, with labels and enabled flags, for a choice menu ([`FlowGraphPlayback.get_available_exits()`](Class-FlowGraphPlayback#get_available_exits)). The `port` of each exit must be a flow output of the node. If not overridden, there is one enabled exit per flow output, labelled with the port label or name.

### _get_category

`String` **_get_category**() virtual const

Override to return the category of the node, used to group node types in the node menu of the graph editor, for example `Flow` or `Inventory`. The built-in node types use `Flow`, `Data`, `Variables` and `Events`. If not overridden, the category of a built-in node type is used, and an empty string for a script node type.

### _get_configuration_warnings

`PackedStringArray` **_get_configuration_warnings**() virtual const

Override to return warnings about the configuration of the node, for example a missing property. Each string is one warning. The warnings are added to those of a built-in node type, and [`FlowGraph.validate()`](Class-FlowGraph#validate) reports every warning as `FlowGraphValidation.ISSUE_KIND_NODE_WARNING`. Return an empty array if the node is fine.

### _get_inline_properties

`PackedStringArray` **_get_inline_properties**() virtual const

Override to return the names of the properties that the graph editor shows inside the node, so the user does not need to select it. If overridden, the result replaces the inline properties of a built-in node type.

### _get_input_ports

`FlowPort[]` **_get_input_ports**() virtual const

Override to return the input ports of the node. The result is cached until `notify_ports_changed()` is called. Entries that are `null` are ignored, and port names must be unique.

If not overridden, the input ports of a built-in node type are used, and a script node type has none.

### _get_output_ports

`FlowPort[]` **_get_output_ports**() virtual const

Override to return the output ports of the node. The result is cached until `notify_ports_changed()` is called. Entries that are `null` are ignored, and port names must be unique.

If not overridden, the output ports of a built-in node type are used, and a script node type has none.

### _get_title

`String` **_get_title**() virtual const

Override to return the title of the node. `title_override` takes precedence. If the result is empty or the method is not overridden, the title is the name of the script class (`class_name`) or of the native class, without the `Flow` prefix and the `Node` suffix, in words (for example `GetVariableNode` becomes `Get Variable`).

### _get_translatable_strings

`PackedStringArray[]` **_get_translatable_strings**() virtual const

Override to return the texts of the node that should be translated, for example a dialogue line. Each entry is one string, described as a `PackedStringArray` in the order of the translation extractor: message id, context, plural id, comment (trailing items may be left out). [`FlowGraph.get_translatable_strings()`](Class-FlowGraph#get_translatable_strings) collects the entries of all nodes of a graph. Return an empty array if the node has no texts.

### _process_waiting

`bool` **_process_waiting**(playback: `FlowGraphPlayback`, delta: `float`) virtual const

Override to wait for time or a condition. While the node waits, [`FlowGraphPlayback.process()`](Class-FlowGraphPlayback#process) calls this with the frame time; return `true` when the wait is over, and the playback continues through `_choose_exit()`. Keep the progress in [`FlowGraphPlayback.set_node_memory()`](Class-FlowGraphPlayback#set_node_memory) so it is saved with the state. Overriding this makes a [FlowGraphPlayer](Class-FlowGraphPlayer) process while the node waits; a node that waits for a signal does not override it and costs no processing. [FlowWaitNode](Class-FlowWaitNode) works this way.

### find_input_port

`FlowPort` **find_input_port**(name: `StringName`) const

Returns the input port named `name`, or `null` if there is none.

### find_output_port

`FlowPort` **find_output_port**(name: `StringName`) const

Returns the output port named `name`, or `null` if there is none.

### get_category

`String` **get_category**() const

Returns the category of the node, see `_get_category()`.

### get_configuration_warnings

`PackedStringArray` **get_configuration_warnings**() const

Returns the warnings of the node: those of the built-in node type, followed by those of `_get_configuration_warnings()`. An empty array means the node is fine.

### get_inline_properties

`PackedStringArray` **get_inline_properties**() const

Returns the names of the properties shown inside the node, see `_get_inline_properties()`.

### get_input_ports

`FlowPort[]` **get_input_ports**() const

Returns the input ports of the node, see `_get_input_ports()`. The array is a copy; the [FlowPort](Class-FlowPort) objects are shared with the node, so do not change them.

### get_output_ports

`FlowPort[]` **get_output_ports**() const

Returns the output ports of the node, see `_get_output_ports()`. The array is a copy; the [FlowPort](Class-FlowPort) objects are shared with the node, so do not change them.

### get_title

`String` **get_title**() const

Returns the title of the node: `title_override` if it is set, otherwise the result of `_get_title()`, otherwise the name of the class (see `_get_title()`).

### get_translatable_strings

`PackedStringArray[]` **get_translatable_strings**() const

Returns the translatable strings of the node, see `_get_translatable_strings()`.

### notify_ports_changed

`void` **notify_ports_changed**()

Tells the node that its ports changed, so the next call of `get_input_ports()`, `get_output_ports()`, `find_input_port()` or `find_output_port()` asks for them again. Also emits `Resource.changed`. Built-in node types call it when a property that changes their ports is set. Call it from your own setters when the ports depend on a property. Connections that use a port that no longer exists are not removed; [`FlowGraph.validate()`](Class-FlowGraph#validate) reports them.

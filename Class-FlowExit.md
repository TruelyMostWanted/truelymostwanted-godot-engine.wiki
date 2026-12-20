# FlowExit

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#256](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/256)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One way to leave the current node of a [FlowGraphPlayback](Class-FlowGraphPlayback).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [enabled](#enabled)<br>
&emsp;3.2\. [label](#label)<br>
&emsp;3.3\. [node_id](#node_id)<br>
&emsp;3.4\. [port](#port)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


[`FlowGraphPlayback.get_available_exits()`](Class-FlowGraphPlayback#get_available_exits) returns one `FlowExit` per way out of the current node, for example to build a choice menu; [`FlowGraphPlayback.choose()`](Class-FlowGraphPlayback#choose) takes its index. Node types create their own exits in [`FlowNode._get_available_exits()`](Class-FlowNode#_get_available_exits), for example with a label per option or with options disabled by a condition.

**C++ (GDExtension)**
```cpp
TypedArray<FlowExit> exits = playback->get_available_exits();
for (int i = 0; i < exits.size(); i++) {
	Ref<FlowExit> flow_exit = exits[i];
	Button *button = memnew(Button);
	button->set_text(flow_exit->get_label());
	button->set_disabled(!flow_exit->is_enabled());
	button->connect("pressed", Callable(playback.ptr(), "choose").bind(i));
	menu->add_child(button);
}
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [enabled](#enabled) | `true` |
| 0.1.0 | `String` | [label](#label) | `""` |
| 0.1.0 | `int` | [node_id](#node_id) | `-1` |
| 0.1.0 | `StringName` | [port](#port) | `&""` |

## Property Descriptions


### enabled
`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `false`, [`FlowGraphPlayback.choose()`](Class-FlowGraphPlayback#choose) refuses this exit. Show it grayed out, or hide it.

### label
`String` **label** = `""`
- `void set_label(value: String)`
- `String get_label()`

The text to show. The default exits use the label of the [FlowPort](Class-FlowPort), else its name.

### node_id
`int` **node_id** = `-1`
- `void set_node_id(value: int)`
- `int get_node_id()`

The node this exit leads to, or `-1` if the output has no connection. Filled by [`FlowGraphPlayback.get_available_exits()`](Class-FlowGraphPlayback#get_available_exits).

### port
`StringName` **port** = `&""`
- `void set_port(value: StringName)`
- `StringName get_port()`

The flow output of the node that this exit leaves through.

## Example

**GDScript**
```gdscript
var exits := playback.get_available_exits()
var index := 0
for exit: FlowExit in exits:
    var button := Button.new()
    button.text = exit.label
    button.disabled = not exit.enabled
    button.pressed.connect(playback.choose.bind(index))
    menu.add_child(button)
    index += 1
```

**C#**
```csharp
var exits = playback.GetAvailableExits();
int index = 0;
foreach (FlowExit exit in exits)
{
    int choice = index++;
    var button = new Button { Text = exit.Label, Disabled = !exit.Enabled };
    button.Pressed += () => playback.Choose(choice);
    menu.AddChild(button);
}
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Guide: Flow Graph Playback](Flow-Graph-Playback)

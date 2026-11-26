# FlowExit

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One way to leave the current node of a [FlowGraphPlayback](Class-FlowGraphPlayback), for choice menus.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [enabled](#enabled)<br>
&emsp;4.2\. [label](#label)<br>
&emsp;4.3\. [node_id](#node_id)<br>
&emsp;4.4\. [port](#port)
<!-- /toc -->

## Description

[`FlowGraphPlayback.get_available_exits()`](Class-FlowGraphPlayback#get_available_exits) returns one [FlowExit](Class-FlowExit) per way to leave the waiting node. Show the `label` of each entry in a menu, grey out the ones that are not `enabled`, and pass the index of the picked one to [`FlowGraphPlayback.choose()`](Class-FlowGraphPlayback#choose). By default there is one exit per flow output of the node; a node type overrides [`FlowNode._get_available_exits()`](Class-FlowNode#_get_available_exits) to set its own labels and to disable entries (for example a choice that needs an item).

**GDScript**
```gdscript
var exits := playback.get_available_exits()
for i in exits.size():
	var button := Button.new()
	button.text = exits[i].label
	button.disabled = not exits[i].enabled
	button.pressed.connect(playback.choose.bind(i))
	menu.add_child(button)
```

**C#**
```csharp
var exits = playback.GetAvailableExits();
for (int i = 0; i < exits.Count; i++)
{
    int index = i;
    var button = new Button { Text = exits[i].Label, Disabled = !exits[i].Enabled };
    button.Pressed += () => playback.Choose(index);
    menu.AddChild(button);
}
```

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

## Tutorials

- [Guide: Flow Graph Playback](Flow-Graph-Playback)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [enabled](#enabled) | `true` |
| `String` | [label](#label) | `""` |
| `int` | [node_id](#node_id) | `-1` |
| `StringName` | [port](#port) | `&""` |

## Property Descriptions

### enabled

`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

If `false`, the exit is shown but can't be taken: [`FlowGraphPlayback.choose()`](Class-FlowGraphPlayback#choose) returns `ERR_UNAVAILABLE`.

### label

`String` **label** = `""`
- `void set_label(value: String)`
- `String get_label()`

The text for the menu. The default exits use the label of the output port, or its name if the port has no label.

### node_id

`int` **node_id** = `-1`
- `void set_node_id(value: int)`
- `int get_node_id()`

The id of the node behind this exit. [`get_available_exits()`](Class-FlowGraphPlayback#get_available_exits) fills it in if the node left it at `-1`; it stays `-1` if the output has no connection.

### port

`StringName` **port** = `&""`
- `void set_port(value: StringName)`
- `StringName get_port()`

The name of the flow output of the node that this exit leaves through.

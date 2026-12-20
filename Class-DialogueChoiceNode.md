# DialogueChoiceNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#259](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/259)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A choice between dialogue options in a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [options](#options)<br>
&emsp;4.2\. [translation_context](#translation_context)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_option_port](#get_option_port)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A dialogue choice node offers the player a list of `options`. It has the flow input `in` and one flow output per option, named by `get_option_port()`.

At runtime the node waits (`FlowGraphPlayback.ENTER_RESULT_WAIT`). The dialogue UI reads the options with [`FlowGraphPlayback.get_available_exits()`](Class-FlowGraphPlayback#get_available_exits): one [FlowExit](Class-FlowExit) per option, in the order of `options`, with the translated option text as label. An option is disabled ([`FlowExit.enabled`](Class-FlowExit#enabled) is `false`) when its [`DialogueOption.condition`](Class-DialogueOption#condition) is false or when it is a [`DialogueOption.once`](Class-DialogueOption#once) option that was already taken in this run. The UI hides or grays out disabled options and calls [`FlowGraphPlayback.choose()`](Class-FlowGraphPlayback#choose) with the index of the chosen one. [`FlowGraphPlayback.advance()`](Class-FlowGraphPlayback#advance) takes the first enabled option.

Taken [`DialogueOption.once`](Class-DialogueOption#once) options are stored in the node memory of the playback, so they are part of [FlowGraphState](Class-FlowGraphState) and are forgotten when the graph is started again. To hide an option for the whole savegame, set a variable when it is taken and test it in the condition.

If every option has a condition or is shown once, the node shows a configuration warning: when none is available, the dialogue can't continue. Add an option without a condition as a fallback.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `DialogueOption[]` | [options](#options) | `[]` |
| 0.1.0 | `StringName` | [translation_context](#translation_context) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `StringName` | [get_option_port](#get_option_port)(index: `int`) const |

## Property Descriptions

### options
`DialogueOption[]` **options** = `[]`
- `void set_options(value: DialogueOption[])`
- `DialogueOption[] get_options()`

The options of the choice. Each option is one flow output. Changing an option updates the outputs.

### translation_context
`StringName` **translation_context** = `&""`
- `void set_translation_context(value: StringName)`
- `StringName get_translation_context()`

The translation context of the option texts.

## Method Descriptions

### get_option_port
`StringName` **get_option_port**(index: `int`) const

Returns the name of the flow output of the option at `index`: its [`DialogueOption.port`](Class-DialogueOption#port), or `option_<index>` if that is empty. Use it to connect the option with [`FlowGraph.connect_nodes()`](Class-FlowGraph#connect_nodes).

## Example

**GDScript**
```gdscript
func show_choices() -> void:
	var exits := playback.get_available_exits()
	var index := 0
	for exit: FlowExit in exits:
		var button := Button.new()
		button.text = exit.label
		button.disabled = not exit.enabled
		button.pressed.connect(playback.choose.bind(index))
		choice_box.add_child(button)
		index += 1
```

**C#**
```csharp
private void ShowChoices()
{
	var exits = _playback.GetAvailableExits();
	int index = 0;
	foreach (FlowExit exit in exits)
	{
		int choice = index++;
		var button = new Button { Text = exit.Label, Disabled = !exit.Enabled };
		button.Pressed += () => _playback.Choose(choice);
		_choiceBox.AddChild(button);
	}
}
```

**C++ (GDExtension)**
```cpp
void Dialogue::show_choices() {
	TypedArray<FlowExit> exits = playback->get_available_exits();
	for (int i = 0; i < exits.size(); i++) {
		Ref<FlowExit> flow_exit = exits[i];
		Button *button = memnew(Button);
		button->set_text(flow_exit->get_label());
		button->set_disabled(!flow_exit->is_enabled());
		button->connect("pressed", Callable(playback.ptr(), "choose").bind(i));
		choice_box->add_child(button);
	}
}
```

## Guides

- [Guide: Dialogue Graphs](Dialogue-Graphs)
- [Flow graph editor](Flow-Graph-Editor)

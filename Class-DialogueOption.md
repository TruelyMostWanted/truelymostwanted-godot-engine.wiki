# DialogueOption

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#259](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/259)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One option of a [DialogueChoiceNode](Class-DialogueChoiceNode).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [condition](#condition)<br>
&emsp;3.2\. [once](#once)<br>
&emsp;3.3\. [port](#port)<br>
&emsp;3.4\. [text](#text)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A dialogue option is one answer the player can choose in a [DialogueChoiceNode](Class-DialogueChoiceNode): its `text`, the flow output it continues through (`port`), an optional `condition` and whether it can be taken only `once`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `String` | [condition](#condition) | `""` |
| 0.1.0 | `bool` | [once](#once) | `false` |
| 0.1.0 | `StringName` | [port](#port) | `&""` |
| 0.1.0 | `String` | [text](#text) | `""` |

## Property Descriptions

### condition
`String` **condition** = `""`
- `void set_condition(value: String)`
- `String get_condition()`

An [Expression](https://docs.godotengine.org/en/stable/classes/class_expression.html) that decides whether the option is available. Every variable of the playback's [FlowBlackboard](Class-FlowBlackboard) can be used by its name, for example `gold >= 10 and not met_king`. An empty condition is always true; a condition that can't be parsed or fails is false and prints an error. The expression is parsed once and parsed again only when the condition or the set of variable names changes. It has no base instance; global functions can still be called, so treat dialogue files from untrusted sources (mods in `user://`) like scripts.

### once
`bool` **once** = `false`
- `void set_once(value: bool)`
- `bool is_once()`

If `true`, the option is disabled after it was taken once in the current run of the graph (see [DialogueChoiceNode](Class-DialogueChoiceNode)).

### port
`StringName` **port** = `&""`
- `void set_port(value: StringName)`
- `StringName get_port()`

The name of the flow output of the option. If empty, the output is named `option_<index>`; set a name to keep connections when options are reordered. Two options with the same port are a configuration warning.

### text
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The text of the option, or a translation key. It is translated with the [`DialogueChoiceNode.translation_context`](Class-DialogueChoiceNode#translation_context) and becomes the label of the [FlowExit](Class-FlowExit).

## Example

**GDScript**
```gdscript
var buy := DialogueOption.new()
buy.port = &"buy"
buy.text = "Buy a sword (10 gold)"
buy.condition = "gold >= 10"
choice.options = [buy]
```

**C#**
```csharp
var buy = new DialogueOption { Port = "buy", Text = "Buy a sword (10 gold)", Condition = "gold >= 10" };
choice.Options = [buy];
```

**C++ (GDExtension)**
```cpp
Ref<DialogueOption> buy;
buy.instantiate();
buy->set_port("buy");
buy->set_text("Buy a sword (10 gold)");
buy->set_condition("gold >= 10");
TypedArray<DialogueOption> options;
options.push_back(buy);
choice->set_options(options);
```

## Guides

- [Guide: Dialogue Graphs](Dialogue-Graphs)

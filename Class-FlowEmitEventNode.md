# FlowEmitEventNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Emits a named event with arguments to the game.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [arguments](#arguments)<br>
&emsp;3.2\. [event_name](#event_name)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


The emit event node tells the game that something happened, for example `give_item` with the arguments `sword` and `1`. It has the flow input `in` and the flow output `out`. The event is delivered through the playback (its `event_emitted` signal); the graph itself has no knowledge of the game. An empty `event_name` is a configuration warning.

At runtime the node emits [`FlowGraphPlayback.event_emitted`](Class-FlowGraphPlayback#event_emittedname-stringname-arguments-array) with `event_name` and `arguments` when it is entered, then continues at `out` without waiting. [FlowGraphPlayer](Class-FlowGraphPlayer) forwards the signal.

**C++ (GDExtension)**
```cpp
Ref<FlowEmitEventNode> event_node;
event_node.instantiate();
event_node->set_event_name("give_item");
Array arguments;
arguments.push_back("sword");
arguments.push_back(1);
event_node->set_arguments(arguments);
graph->add_node(event_node);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Array` | [arguments](#arguments) | `[]` |
| 0.1.0 | `StringName` | [event_name](#event_name) | `&""` |

## Property Descriptions


### arguments
`Array` **arguments** = `[]`
- `void set_arguments(value: Array)`
- `Array get_arguments()`

The arguments that are delivered together with the event. They are stored as written; there is no per-argument port.

### event_name
`StringName` **event_name** = `&""`
- `void set_event_name(value: StringName)`
- `StringName get_event_name()`

The name of the event.

## Example

**GDScript**
```gdscript
var event := FlowEmitEventNode.new()
event.event_name = &"give_item"
event.arguments = ["sword", 1]
graph.add_node(event)
```

**C#**
```csharp
var eventNode = new FlowEmitEventNode { EventName = "give_item", Arguments = ["sword", 1] };
graph.AddNode(eventNode);
```

## Guides

- [Dialogue graphs](Dialogue-Graphs)
- [Flow graph formats](Flow-Graph-Formats)
- [Flow graph playback](Flow-Graph-Playback)
- [Guide: Flow Graphs](Flow-Graphs)

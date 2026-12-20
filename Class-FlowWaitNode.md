# FlowWaitNode

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [FlowNode](Class-FlowNode) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Waits a number of seconds before the execution continues.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [seconds](#seconds)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

The wait node has the flow input `in` and the flow output `out`. When the execution reaches it, the playback pauses the graph for `seconds` and then continues at `out`.

At runtime the node holds the [FlowGraphPlayback](Class-FlowGraphPlayback) ([`FlowGraphPlayback.is_waiting()`](Class-FlowGraphPlayback#is_waiting)) and counts the time in [`FlowNode._process_waiting()`](Class-FlowNode#_process_waiting), which [`FlowGraphPlayback.process()`](Class-FlowGraphPlayback#process) drives (a [FlowGraphPlayer](Class-FlowGraphPlayer) does this by itself). The elapsed time is kept in the node memory of the playback, so it is saved in [FlowGraphState](Class-FlowGraphState) and a restored wait continues where it stopped. When `seconds` have passed the playback continues at `out`. [`FlowGraphPlayback.advance()`](Class-FlowGraphPlayback#advance) ends the wait early.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [seconds](#seconds) | `1.0` |

## Property Descriptions

### seconds
`float` **seconds** = `1.0`
- `void set_seconds(value: float)`
- `float get_seconds()`

The time to wait, in seconds. Negative values are set to `0.0`.

## Example

**GDScript**
```gdscript
var wait := FlowWaitNode.new()
wait.seconds = 2.5
graph.add_node(wait)
```

**C#**
```csharp
var wait = new FlowWaitNode { Seconds = 2.5 };
graph.AddNode(wait);
```

**C++ (GDExtension)**
```cpp
Ref<FlowWaitNode> wait;
wait.instantiate();
wait->set_seconds(2.5);
graph->add_node(wait);
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)
- [Flow graph playback](Flow-Graph-Playback)

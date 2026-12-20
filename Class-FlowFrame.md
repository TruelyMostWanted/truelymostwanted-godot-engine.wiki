# FlowFrame

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A titled, colored rectangle that groups nodes in the graph editor.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [color](#color)<br>
&emsp;3.2\. [node_ids](#node_ids)<br>
&emsp;3.3\. [rect](#rect)<br>
&emsp;3.4\. [title](#title)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowFrame` is a purely visual helper of the graph editor: a rectangle with a title and a color behind a group of nodes. Frames are stored in [`FlowGraph.frames`](Class-FlowGraph#frames) and are ignored at runtime. The frame lists the ids of the nodes it groups in `node_ids`; when a node is removed with [`FlowGraph.remove_node()`](Class-FlowGraph#remove_node), its id is removed from every frame.

**C++ (GDExtension)**
```cpp
Ref<FlowFrame> frame;
frame.instantiate();
frame->set_title("Intro");
frame->set_rect(Rect2(-20, -40, 460, 140));
frame->set_node_ids(PackedInt32Array({ start_id, wait_id }));
TypedArray<FlowFrame> frames;
frames.push_back(frame);
graph->set_frames(frames);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Color` | [color](#color) | `Color(0.3, 0.3, 0.3, 0.75)` |
| 0.1.0 | `PackedInt32Array` | [node_ids](#node_ids) | `PackedInt32Array()` |
| 0.1.0 | `Rect2` | [rect](#rect) | `Rect2(0, 0, 0, 0)` |
| 0.1.0 | `String` | [title](#title) | `""` |

## Property Descriptions


### color
`Color` **color** = `Color(0.3, 0.3, 0.3, 0.75)`
- `void set_color(value: Color)`
- `Color get_color()`

The color of the rectangle.

### node_ids
`PackedInt32Array` **node_ids** = `PackedInt32Array()`
- `void set_node_ids(value: PackedInt32Array)`
- `PackedInt32Array get_node_ids()`

The ids of the nodes of the graph that belong to the frame.

### rect
`Rect2` **rect** = `Rect2(0, 0, 0, 0)`
- `void set_rect(value: Rect2)`
- `Rect2 get_rect()`

Position and size of the frame in graph editor coordinates (pixels), the same space as [`FlowNode.editor_position`](Class-FlowNode#editor_position).

### title
`String` **title** = `""`
- `void set_title(value: String)`
- `String get_title()`

The title shown at the top of the frame.

## Example

**GDScript**
```gdscript
var frame := FlowFrame.new()
frame.title = "Intro"
frame.rect = Rect2(-20, -40, 460, 140)
frame.node_ids = PackedInt32Array([start_id, wait_id])
graph.frames = [frame]
```

**C#**
```csharp
var frame = new FlowFrame { Title = "Intro", Rect = new Rect2(-20, -40, 460, 140), NodeIds = [startId, waitId] };
graph.Frames = [frame];
```

## Guides

- [Flow graph editor](Flow-Graph-Editor)
- [Guide: Flow Graphs](Flow-Graphs)

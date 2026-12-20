# FlowGraphMermaidOptions

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#258](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/258)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Options of [`FlowGraphMermaid.serialize()`](Class-FlowGraphMermaid#serialize).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Direction](#enum-direction)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [direction](#direction)<br>
&emsp;4.2\. [draw_data_connections](#draw_data_connections)<br>
&emsp;4.3\. [include_data_comments](#include_data_comments)<br>
&emsp;4.4\. [include_editor_data](#include_editor_data)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


Controls how [`FlowGraphMermaid.serialize()`](Class-FlowGraphMermaid#serialize) writes a [FlowGraph](Class-FlowGraph). The defaults write a lossless file. Turn off `include_data_comments` for a plain diagram in documentation, which loads back only with generic nodes.

**C++ (GDExtension)**
```cpp
Ref<FlowGraphMermaidOptions> options;
options.instantiate();
options->set_direction(FlowGraphMermaidOptions::DIRECTION_LEFT_RIGHT);
options->set_include_editor_data(false);
String text = FlowGraphMermaid::serialize(graph, options);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Direction` | [direction](#direction) | `0` |
| 0.1.0 | `bool` | [draw_data_connections](#draw_data_connections) | `true` |
| 0.1.0 | `bool` | [include_data_comments](#include_data_comments) | `true` |
| 0.1.0 | `bool` | [include_editor_data](#include_editor_data) | `true` |

## Enumerations


### enum Direction

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `DIRECTION_TOP_DOWN` | 0 | Top to bottom (`TD`). |
| 0.1.0 | `DIRECTION_LEFT_RIGHT` | 1 | Left to right (`LR`). |
| 0.1.0 | `DIRECTION_BOTTOM_UP` | 2 | Bottom to top (`BT`). |
| 0.1.0 | `DIRECTION_RIGHT_LEFT` | 3 | Right to left (`RL`). |
| 0.1.0 | `DIRECTION_MAX` | 4 | The number of directions. |

## Property Descriptions


### direction
`Direction` **direction** = `0`
- `void set_direction(value: Direction)`
- `Direction get_direction()`

The direction of the flowchart in the header line (`flowchart TD`, `LR`, `BT` or `RL`). Only the rendering depends on it; it is not read back.

### draw_data_connections
`bool` **draw_data_connections** = `true`
- `void set_draw_data_connections(value: bool)`
- `bool is_drawing_data_connections()`

If `true`, data connections are drawn as dotted edges `-.->|output:input|`. If `false`, the diagram shows only the control flow and data connections are kept in `%% flow:edge` comment lines (only with `include_data_comments`).

### include_data_comments
`bool` **include_data_comments** = `true`
- `void set_include_data_comments(value: bool)`
- `bool is_including_data_comments()`

If `true`, node types, properties, frames and graph properties are written in `%% flow:` comment lines, so the file loads back unchanged. If `false`, the file is a plain Mermaid diagram; loading it creates generic nodes as for a hand-written flowchart.

### include_editor_data
`bool` **include_editor_data** = `true`
- `void set_include_editor_data(value: bool)`
- `bool is_including_editor_data()`

If `true`, [`FlowNode.editor_position`](Class-FlowNode#editor_position), [`FlowNode.editor_size`](Class-FlowNode#editor_size), [`FlowNode.editor_comment`](Class-FlowNode#editor_comment), [`FlowFrame.rect`](Class-FlowFrame#rect) and [`FlowFrame.color`](Class-FlowFrame#color) are written. If `false`, they are left out and reset on load.

## Example

**GDScript**
```gdscript
var options := FlowGraphMermaidOptions.new()
options.direction = FlowGraphMermaidOptions.DIRECTION_LEFT_RIGHT
options.include_editor_data = false
var text := FlowGraphMermaid.serialize(graph, options)
```

**C#**
```csharp
var options = new FlowGraphMermaidOptions();
options.Direction = FlowGraphMermaidOptions.DirectionEnum.LeftRight;
options.IncludeEditorData = false;
string text = FlowGraphMermaid.Serialize(graph, options);
```

## Guides

- [Guide: Flow Graph Formats](Flow-Graph-Formats)

# Flex container

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#473](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/473)

Lay out buttons, cards or panels in a row or column that wraps, distributes its spacing, and grows and shrinks its children, like a CSS flexbox. `FlexContainer` puts the parts that Godot spreads over `HBoxContainer`, `HFlowContainer` and size flags into one container.

```
wide:    [A]      [B]      [C]      [D]
narrow:  [A]           [B]
         [C]           [D]
```

See the [FlexContainer](Class-FlexContainer) class reference for every member.

![Wrap into two lines (left), a row that shrank inside a fixed-width VBoxContainer (right) and a row that grew by stretch ratio (below)](images/Flex-Container/viewport-wrap-shrink.png)

<!-- toc -->
**Contents**

1\. [Create a flex container](#create-a-flex-container)<br>
2\. [Direction and wrap](#direction-and-wrap)<br>
3\. [Justify the free space](#justify-the-free-space)<br>
4\. [Grow](#grow)<br>
5\. [Shrink and basis](#shrink-and-basis)<br>
6\. [Align on the cross axis](#align-on-the-cross-axis)<br>
7\. [Gap](#gap)<br>
8\. [Platforms](#platforms)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Create a flex container

**GDScript**
```gdscript
var row := FlexContainer.new()
row.wrap = FlexContainer.WRAP_WRAP
row.justify = FlexContainer.JUSTIFY_SPACE_BETWEEN
row.gap = 8
add_child(row)
```

**C#**
```csharp
var row = new FlexContainer();
row.Wrap = FlexContainer.WrapMode.Wrap;
row.Justify = FlexContainer.JustifyMode.SpaceBetween;
row.Gap = 8;
AddChild(row);
```

**C++ (GDExtension)**
```cpp
FlexContainer *row = memnew(FlexContainer);
row->set_wrap(FlexContainer::WRAP_WRAP);
row->set_justify(FlexContainer::JUSTIFY_SPACE_BETWEEN);
row->set_gap(8);
add_child(row);
```

In C# inside a namespace named like the class, write `Godot.FlexContainer`.

## Direction and wrap

- `direction`: `DIRECTION_ROW`, `DIRECTION_ROW_REVERSE`, `DIRECTION_COLUMN`, `DIRECTION_COLUMN_REVERSE`. A reversed direction starts at the other end. Rows follow the layout direction (RTL).
- `wrap`: `WRAP_NONE` keeps one line, `WRAP_WRAP` moves children that do not fit to a new line, `WRAP_REVERSE` adds the new lines before the previous one.
- `get_line_count()` returns the lines of the last layout.

## Justify the free space

`justify` distributes the space that is left on each line after grow and shrink: `JUSTIFY_START`, `JUSTIFY_CENTER`, `JUSTIFY_END`, `JUSTIFY_SPACE_BETWEEN`, `JUSTIFY_SPACE_AROUND`, `JUSTIFY_SPACE_EVENLY`. When a child grows, there is no free space and justify has no effect.

## Grow

Grow is the Godot way: set Expand on the main axis (`size_flags_horizontal` in a row, `size_flags_vertical` in a column). Free space is shared by `size_flags_stretch_ratio`; a child never grows past its maximum size.

## Shrink and basis

Below a `FlexContainer`, the Inspector shows a "Flex Sizing" group in every child:

| Property | Default | Meaning |
|---|---|---|
| `flex_basis` | `-1` | Size on the main axis the child starts from, in pixels. `-1` uses its desired size. |
| `flex_shrink` | `1` | How strongly the child gives up space when the line does not fit (weighted by its basis). `0` keeps its size. |
| `flex_align_self` | Auto | Cross-axis alignment of this child. |

A child never gets smaller than its minimum size (`custom_minimum_size`), so set a small minimum to allow shrinking.

Shrinking needs a parent that gives the container less than the sum of the basis sizes. A container whose parent is not a container grows to its desired size (the sum of the basis sizes), so nothing shrinks; put it in a container of fixed size or set `custom_maximum_size` on the host.

![Inspector of a child of a FlexContainer: the Flex Sizing group with Shrink, Basis and Align Self](images/Flex-Container/insp-flex-sizing.png)

**GDScript**
```gdscript
card.flex_basis = 160
card.flex_shrink = 0
card.custom_minimum_size.x = 80
```

**C#**
```csharp
card.FlexBasis = 160;
card.FlexShrink = 0;
card.CustomMinimumSize = new Vector2(80, card.CustomMinimumSize.Y);
```

## Align on the cross axis

`align_items` (`ALIGN_START`, `ALIGN_CENTER`, `ALIGN_END`, `ALIGN_STRETCH`, default stretch) aligns children inside their line. A child overrides it with `flex_align_self` (`Control.FLEX_ALIGN_AUTO` uses the container). Without wrap, the line is as high as the container; with wrap, as high as its largest child, and lines are packed at the start of the cross axis.

## Gap

`gap` (between children) and `line_gap` (between lines) are properties that view the theme constants of the same name: reading returns the override or the theme value, setting creates the override, a negative value removes it (the revert arrow in the Inspector does that).

## Platforms

All platforms and the web export: pure layout code, no threads, no files.

## Measurements

None (no performance claim).

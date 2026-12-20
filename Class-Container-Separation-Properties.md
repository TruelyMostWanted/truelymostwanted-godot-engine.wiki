# Container separation properties

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#472](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/472)

Properties added to existing Godot containers. Each is a shortcut for the theme constant override of the same name (`Control.add_theme_constant_override`). Not saved in scenes; the override is. Guide: [Container Separation](Container-Separation).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Property Descriptions](#property-descriptions)<br>
3\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Class | Property (GDScript / C#) | Type | Default |
|---|---|---|---|---|
| 0.3.0 | `BoxContainer` | `separation` / `Separation` | `int` | theme value (4) |
| 0.3.0 | `SplitContainer` | `separation` / `Separation` | `int` | theme value (12) |
| 0.3.0 | `FlowContainer` | `h_separation` / `HSeparation`, `v_separation` / `VSeparation` | `int` | theme value (4) |
| 0.3.0 | `GridContainer` | `h_separation` / `HSeparation`, `v_separation` / `VSeparation` | `int` | theme value (4) |
| 0.3.0 | `MarginContainer` | `margin_left`, `margin_top`, `margin_right`, `margin_bottom` / `MarginLeft`, ... | `int` | theme value (0) |

Methods: `set_<property>(value)` and `get_<property>()` for each, e.g. `set_h_separation`, `get_v_separation`.

## Property Descriptions

**separation** (`int`, `suffix:px`): the space between the children. Negative values are allowed. Setter creates the override `separation`; getter returns the override, else the theme value (default theme outside the tree). Inside the tree, setting the value the theme provides removes the override.

**h_separation**, **v_separation** (`int`, `suffix:px`): the horizontal and vertical space between columns/rows (`GridContainer`) or items (`FlowContainer`).

**margin_left**, **margin_top**, **margin_right**, **margin_bottom** (`int`, `suffix:px`, group "Margins"): offset of the children from each side.

The Theme Overrides section of the Inspector keeps the same value under `theme_override_constants`.

## Guides

- No guide yet.

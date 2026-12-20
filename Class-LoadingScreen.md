# LoadingScreen

> [!IMPORTANT]
> **CREATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **LAST UPDATED IN:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#399](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/399)

**Inherits:** [TransitionScreen](Class-TransitionScreen) < [CanvasLayer](https://docs.godotengine.org/en/stable/classes/class_canvaslayer.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A [TransitionScreen](Class-TransitionScreen) that rotates tips while the next scene loads.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [tip_interval](#tip_interval)<br>
&emsp;4.2\. [tip_label](#tip_label)<br>
&emsp;4.3\. [tips](#tips)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_current_tip](#get_current_tip)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A loading screen is a [TransitionScreen](Class-TransitionScreen) that shows `tips` one after another in the node at `tip_label` (any node with a `text` property: [Label](https://docs.godotengine.org/en/stable/classes/class_label.html), [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html), [Button](https://docs.godotengine.org/en/stable/classes/class_button.html)).

To show the progress, put a [LoadRequestObserver](Class-LoadRequestObserver) with `source` set to `SOURCE_RUNNING_TRANSITION` under a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) (it fills the bar) and under a [Label](https://docs.godotengine.org/en/stable/classes/class_label.html) (it writes "completed / total"). The loading template already has both. The request itself is `get_load_progress()`.

Design the loading screen as a scene with a `LoadingScreen` root, then start it with [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition):

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.2 | `float` | [tip_interval](#tip_interval) | `5.0` |
| 0.2.2 | `NodePath` | [tip_label](#tip_label) | `NodePath("")` |
| 0.2.2 | `PackedStringArray` | [tips](#tips) | `PackedStringArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.2 | `String` | [get_current_tip](#get_current_tip)() const |

## Property Descriptions

### tip_interval
`float` **tip_interval** = `5.0`
- `void set_tip_interval(value: float)`
- `float get_tip_interval()`

Seconds each tip is shown before the next one. `0.0` keeps the first tip.

### tip_label
`NodePath` **tip_label** = `NodePath("")`
- `void set_tip_label(value: NodePath)`
- `NodePath get_tip_label()`

Path to the node that shows the tips: any node with a `text` property, such as [Label](https://docs.godotengine.org/en/stable/classes/class_label.html), [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html) or [Button](https://docs.godotengine.org/en/stable/classes/class_button.html).

### tips
`PackedStringArray` **tips** = `PackedStringArray()`
- `void set_tips(value: PackedStringArray)`
- `PackedStringArray get_tips()`

Tips shown in order while the screen is visible, starting with the first one. Shuffle the array in a script for a random order. Translation keys are translated by the label as usual.

## Method Descriptions

### get_current_tip
`String` **get_current_tip**() const

Returns the tip that is shown now, or an empty string if `tips` is empty.

## Example

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/level_2.tscn", preload("res://ui/loading_screen.tscn"))
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn", GD.Load<PackedScene>("res://ui/loading_screen.tscn"));
```

## Guides

- [Load Requests](Load-Requests)
- [Scene Transitions](Scene-Transitions)

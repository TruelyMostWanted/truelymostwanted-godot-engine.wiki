# LoadingScreen

**Inherits:** [TransitionScreen](Class-TransitionScreen) < [CanvasLayer](https://docs.godotengine.org/en/stable/classes/class_canvaslayer.html) < [Node](Class-Node) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A [TransitionScreen](Class-TransitionScreen) that shows the load progress in a progress bar and rotates tips.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [count_format](#count_format)<br>
&emsp;4.2\. [count_label](#count_label)<br>
&emsp;4.3\. [progress_bar](#progress_bar)<br>
&emsp;4.4\. [tip_interval](#tip_interval)<br>
&emsp;4.5\. [tip_label](#tip_label)<br>
&emsp;4.6\. [tips](#tips)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [get_current_tip](#get_current_tip)
<!-- /toc -->

## Description

A loading screen is a [TransitionScreen](Class-TransitionScreen) with two optional helpers: it writes the load progress into the [Range](https://docs.godotengine.org/en/stable/classes/class_range.html) at `progress_bar` (for example a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) or [TextureProgressBar](https://docs.godotengine.org/en/stable/classes/class_textureprogressbar.html)) and shows `tips` one after another in the node at `tip_label` (any node with a `text` property: [Label](https://docs.godotengine.org/en/stable/classes/class_label.html), [RichTextLabel](https://docs.godotengine.org/en/stable/classes/class_richtextlabel.html), [Button](https://docs.godotengine.org/en/stable/classes/class_button.html)).

Design the loading screen as a scene with a `LoadingScreen` root, then start it with [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition):

**GDScript**
```gdscript
get_tree().change_scene_with_transition("res://levels/level_2.tscn", preload("res://ui/loading_screen.tscn"))
```

**C#**
```csharp
GetTree().ChangeSceneWithTransition("res://levels/level_2.tscn", GD.Load<PackedScene>("res://ui/loading_screen.tscn"));
```

## Properties

| Type | Name | Default |
|---|---|---|
| `String` | [count_format](#count_format) | `"%d / %d"` |
| `NodePath` | [count_label](#count_label) | `NodePath("")` |
| `NodePath` | [progress_bar](#progress_bar) | `NodePath("")` |
| `float` | [tip_interval](#tip_interval) | `5.0` |
| `NodePath` | [tip_label](#tip_label) | `NodePath("")` |
| `PackedStringArray` | [tips](#tips) | `PackedStringArray()` |

## Methods

| Return | Signature |
|---|---|
| `String` | [get_current_tip](#get_current_tip)() const |

## Property Descriptions

### count_format
`String` **count_format** = `"%d / %d"`
- `void set_count_format(value: String)`
- `String get_count_format()`

The format of the text in `count_label`: the loaded count, then the total count. Empty clears the text.

### count_label
`NodePath` **count_label** = `NodePath("")`
- `void set_count_label(value: NodePath)`
- `NodePath get_count_label()`

Path to a node with a `text` property that shows "loaded / total", for example `1 / 3`. The next scene counts as one file, plus the files of `preload_assets`.

### progress_bar
`NodePath` **progress_bar** = `NodePath("")`
- `void set_progress_bar(value: NodePath)`
- `NodePath get_progress_bar()`

Path to a [Range](https://docs.godotengine.org/en/stable/classes/class_range.html) (for example a [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html)) that shows the load progress. It is set through `Range.ratio`, so any `Range.min_value` and `Range.max_value` work.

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

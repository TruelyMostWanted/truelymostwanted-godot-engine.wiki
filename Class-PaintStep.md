# PaintStep

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#940](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/940)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

One finished change of a picture that can be taken back.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [apply](#apply)<br>
&emsp;4.2\. [get_action_name](#get_action_name)<br>
&emsp;4.3\. [get_memory_usage](#get_memory_usage)<br>
&emsp;4.4\. [revert](#revert)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** remembers what one change did, and can take it back or do it again.
- **Does not:** keep the order of changes (that is [UndoRedo](https://docs.godotengine.org/en/stable/classes/class_undoredo.html) in a game and [EditorUndoRedoManager](https://docs.godotengine.org/en/stable/classes/class_editorundoredomanager.html) in the editor).
- **Used by:** [PaintEditor](Class-PaintEditor), the paint window of the editor, the user's scripts.
- **Data model:** [#1284](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1284), model `PaintStep`

## Description

[PaintCanvas](Class-PaintCanvas) and [PaintLayerPanel](Class-PaintLayerPanel) create a step for everything the player does: a stroke, a fill, a moved layer. Give it to an `UndoRedo`, and the player has an undo button.

- **Already done:** the change is visible when the step arrives. Use `commit_action(false)`, or it is done twice.
- **Order:** take steps back in reverse order. `UndoRedo` does that. In another order, old pixels come back over newer ones.
- **Memory:** it keeps only the changed blocks of 64 x 64 pixels, compressed.
- **Lifetime:** `UndoRedo` holds the step as long as it needs it. You do not have to store it.
- **Not for scripts to create:** `new()` gives an empty step that does nothing.

It works on all platforms and on the web. Use it on the thread that changes the picture.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [apply](#apply)() |
| 0.4.0 | `String` | [get_action_name](#get_action_name)() const |
| 0.4.0 | `int` | [get_memory_usage](#get_memory_usage)() const |
| 0.4.0 | `void` | [revert](#revert)() |

## Method Descriptions

### apply
`void` **apply**()

Does the change again. Called twice, the result is the same. On invalid input: it takes none.

### get_action_name
`String` **get_action_name**() const

Returns what happened, such as `Brush Stroke`, `Fill` or `Move Layer`, for a button or a list. It is the English text, translate it with `tr()`. On invalid input: it takes none.

### get_memory_usage
`int` **get_memory_usage**() const

Returns the bytes this step needs. On invalid input: it takes none.

### revert
`void` **revert**()

Takes the change back. Called twice, the result is the same. On invalid input: it takes none.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not `undo()` and `redo()`? | Those belong to `UndoRedo`. A step is one change and knows no order. (decided by the agent, 2026-12-20) | `undo_redo.add_undo_method(step.revert)` |
| Why one class for pixels and layers? | The receiver treats both the same. (decided by the agent, 2026-12-20) | The same four lines record a stroke and a moved layer. |

## Example

**GDScript**
```gdscript
var undo_redo := UndoRedo.new()

func _on_step_finished(step: PaintStep) -> void:
	undo_redo.create_action(step.get_action_name())
	undo_redo.add_do_method(step.apply)
	undo_redo.add_undo_method(step.revert)
	undo_redo.commit_action(false)

func _exit_tree() -> void:
	undo_redo.free()
```

**C#**
```csharp
private readonly UndoRedo _undoRedo = new();

private void OnStepFinished(PaintStep step)
{
    _undoRedo.CreateAction(name: step.GetActionName());
    _undoRedo.AddDoMethod(callable: Callable.From(action: step.Apply));
    _undoRedo.AddUndoMethod(callable: Callable.From(action: step.Revert));
    _undoRedo.CommitAction(execute: false);
}

public override void _ExitTree()
{
    _undoRedo.Free();
}
```

## Guides

- [Paint-On-Textures](Paint-On-Textures)

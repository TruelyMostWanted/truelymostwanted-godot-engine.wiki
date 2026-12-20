# CheatStep

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One step of a `CheatCode`: at most one input event per kind.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A step has one field per kind of input: `key`, `mouse_button`, `joypad_button` and `joypad_motion`. The fields are alternatives: the step counts when an event equals the field of its kind, so one code can be typed on a keyboard and pressed on a gamepad in the same run. Mouse motion and touch are not steps.

Modifiers are part of the event: a `key` with `ctrl_pressed` needs Ctrl. A joypad motion counts when the stick reaches `0.5` of its range in the direction of `axis_value`, once; it is released when the stick falls below `0.3` and can count again after that. Going from one direction straight to the other releases the first and presses the second. Used as a `hold` step it is held while the stick stays in the direction.

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `InputEventJoypadButton` | `joypad_button` / `JoypadButton` | `null` |
| 0.3.0 | `InputEventJoypadMotion` | `joypad_motion` / `JoypadMotion` | `null` |
| 0.3.0 | `InputEventKey` | `key` / `Key` | `null` |
| 0.3.0 | `InputEventMouseButton` | `mouse_button` / `MouseButton` | `null` |

- `joypad_button`: the gamepad button of this step, or `null`.
- `joypad_motion`: the stick direction of this step (axis and the sign of `axis_value`), or `null`.
- `key`: the key of this step, or `null`. Keycode, physical keycode and key label work like in the Input Map.
- `mouse_button`: the mouse button of this step, or `null`.

## Methods

| Version | Return | Method (GDScript / C#) |
|---|---|---|
| 0.3.0 | `bool` | `is_empty() const` / `IsEmpty()` |
| 0.3.0 | `bool` | `matches_event(event: InputEvent) const` / `MatchesEvent(InputEvent)` |

- `is_empty()`: returns `true` if no field is set. Empty steps are skipped.
- `matches_event(event)`: returns `true` if `event` equals the field of its kind, modifiers included, like `Shortcut.matches_event()`. A joypad motion compares the axis and the direction.

## Example

GDScript:

```gdscript
var step := CheatStep.new()
var key := InputEventKey.new()
key.keycode = KEY_UP
step.key = key
var button := InputEventJoypadButton.new()
button.button_index = JOY_BUTTON_DPAD_UP
step.joypad_button = button
```

C#:

```csharp
var step = new CheatStep();
var key = new InputEventKey();
key.Keycode = Key.Up;
step.Key = key;
var button = new InputEventJoypadButton();
button.ButtonIndex = JoyButton.DpadUp;
step.JoypadButton = button;
```

C++ (GDExtension):

```cpp
Ref<CheatStep> step;
step.instantiate();
Ref<InputEventKey> key;
key.instantiate();
key->set_keycode(KEY_UP);
step->set_key(key);
```

## Guides

- [Commands](Commands)
- [Commands](Commands#cheat-codes) (guide)
- See also: [Class-CheatCode](Class-CheatCode)
- See also: [Class-CommandServer](Class-CommandServer)

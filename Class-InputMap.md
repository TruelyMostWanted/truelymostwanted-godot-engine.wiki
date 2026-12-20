# InputMap

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/172)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A singleton that manages all [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html)s.

> This page lists only what this engine adds to `InputMap`. Everything else is described in the official [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html) class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum InputActionLayer](#enum-inputactionlayer)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [action_add_event](#action_add_event)<br>
&emsp;5.2\. [action_erase_event](#action_erase_event)<br>
&emsp;5.3\. [action_erase_events](#action_erase_events)<br>
&emsp;5.4\. [action_get_deadzone](#action_get_deadzone)<br>
&emsp;5.5\. [action_get_events](#action_get_events)<br>
&emsp;5.6\. [action_has_event](#action_has_event)<br>
&emsp;5.7\. [action_set_deadzone](#action_set_deadzone)<br>
&emsp;5.8\. [add_action](#add_action)<br>
&emsp;5.9\. [erase_action](#erase_action)<br>
&emsp;5.10\. [event_is_action](#event_is_action)<br>
&emsp;5.11\. [get_action_description](#get_action_description)<br>
&emsp;5.12\. [get_actions](#get_actions)<br>
&emsp;5.13\. [get_input_action](#get_input_action)<br>
&emsp;5.14\. [get_input_action_layer](#get_input_action_layer)<br>
&emsp;5.15\. [get_input_actions](#get_input_actions)<br>
&emsp;5.16\. [has_action](#has_action)<br>
&emsp;5.17\. [is_builtin_input_action](#is_builtin_input_action)<br>
&emsp;5.18\. [is_custom_input_action](#is_custom_input_action)<br>
&emsp;5.19\. [load_from_project_settings](#load_from_project_settings)<br>
&emsp;5.20\. [set_input_action](#set_input_action)<br>
&emsp;5.21\. [set_input_actions](#set_input_actions)
<!-- /toc -->

## Description

Manages all [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html) which can be created/modified from the project settings menu **Project > Project Settings > Input Map** or in code with `add_action()` and `action_add_event()`. See `Node._input()`.

The actions are in two layers: the `INPUT_ACTION_LAYER_BUILTIN` layer holds Godot's built-in `ui_*` actions and the `INPUT_ACTION_LAYER_CUSTOM` layer holds every other action of the project or the game. `get_input_actions()` and `set_input_actions()` read and write a layer as an [InputActions](Class-InputActions) resource.

## Tutorials

- [Guide: Input-Map-Settings](Input-Map-Settings)

## Methods

| Version | Return | Signature |
|---|---|---|
| Godot | `void` | [action_add_event](#action_add_event)(action: `StringName`, event: `InputEvent`) |
| Godot | `void` | [action_erase_event](#action_erase_event)(action: `StringName`, event: `InputEvent`) |
| Godot | `void` | [action_erase_events](#action_erase_events)(action: `StringName`) |
| Godot | `float` | [action_get_deadzone](#action_get_deadzone)(action: `StringName`) |
| Godot | `Array[InputEvent]` | [action_get_events](#action_get_events)(action: `StringName`) |
| Godot | `bool` | [action_has_event](#action_has_event)(action: `StringName`, event: `InputEvent`) |
| Godot | `void` | [action_set_deadzone](#action_set_deadzone)(action: `StringName`, deadzone: `float`) |
| Godot | `void` | [add_action](#add_action)(action: `StringName`, deadzone: `float` = `0.2`) |
| Godot | `void` | [erase_action](#erase_action)(action: `StringName`) |
| Godot | `bool` | [event_is_action](#event_is_action)(event: `InputEvent`, action: `StringName`, exact_match: `bool` = `false`) const |
| Godot | `String` | [get_action_description](#get_action_description)(action: `StringName`) const |
| Godot | `Array[StringName]` | [get_actions](#get_actions)() |
| 0.1.0 | `InputAction` | [get_input_action](#get_input_action)(action: `StringName`) const |
| 0.1.0 | `InputActionLayer` | [get_input_action_layer](#get_input_action_layer)(action: `StringName`) const |
| 0.1.0 | `InputActions` | [get_input_actions](#get_input_actions)(layer: `InputActionLayer`) const |
| Godot | `bool` | [has_action](#has_action)(action: `StringName`) const |
| 0.1.0 | `bool` | [is_builtin_input_action](#is_builtin_input_action)(action: `StringName`) const |
| 0.1.0 | `bool` | [is_custom_input_action](#is_custom_input_action)(action: `StringName`) const |
| Godot | `void` | [load_from_project_settings](#load_from_project_settings)() |
| 0.1.0 | `void` | [set_input_action](#set_input_action)(action: `InputAction`) |
| 0.1.0 | `void` | [set_input_actions](#set_input_actions)(actions: `InputActions`) |

## Enumerations

### enum InputActionLayer

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `INPUT_ACTION_LAYER_BUILTIN` | 0 | The layer of Godot's built-in `ui_*` actions, also when the project changed their events. |
| 0.1.0 | `INPUT_ACTION_LAYER_CUSTOM` | 1 | The layer of all other actions: the ones of the project and the ones a game adds at runtime. |

## Method Descriptions

### action_add_event
`void` **action_add_event**(action: `StringName`, event: `InputEvent`)

Adds an [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) to an action. This [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) will trigger the action.

### action_erase_event
`void` **action_erase_event**(action: `StringName`, event: `InputEvent`)

Removes an [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) from an action.

### action_erase_events
`void` **action_erase_events**(action: `StringName`)

Removes all events from an action.

### action_get_deadzone
`float` **action_get_deadzone**(action: `StringName`)

Returns a deadzone value for the action.

### action_get_events
`Array[InputEvent]` **action_get_events**(action: `StringName`)

Returns an array of [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html)s associated with a given action.

**Note:** When used in the editor (e.g. a tool script or [EditorPlugin](https://docs.godotengine.org/en/stable/classes/class_editorplugin.html)), this method will return events for the editor action. If you want to access your project's input binds from the editor, read the `input/*` settings from [ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html).

### action_has_event
`bool` **action_has_event**(action: `StringName`, event: `InputEvent`)

Returns `true` if the action has the given [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) associated with it.

### action_set_deadzone
`void` **action_set_deadzone**(action: `StringName`, deadzone: `float`)

Sets a deadzone value for the action.

### add_action
`void` **add_action**(action: `StringName`, deadzone: `float` = `0.2`)

Adds an empty action to the [InputMap](Class-InputMap) with a configurable `deadzone`.

An [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) can then be added to this action with `action_add_event()`.

### erase_action
`void` **erase_action**(action: `StringName`)

Removes an action from the [InputMap](Class-InputMap).

### event_is_action
`bool` **event_is_action**(event: `InputEvent`, action: `StringName`, exact_match: `bool` = `false`) const

Returns `true` if the given event is part of an existing action. This method ignores keyboard modifiers if the given [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html) is not pressed (for proper release detection). See `action_has_event()` if you don't want this behavior.

If `exact_match` is `false`, it ignores additional input modifiers for [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html) and [InputEventMouseButton](https://docs.godotengine.org/en/stable/classes/class_inputeventmousebutton.html) events, and the direction for [InputEventJoypadMotion](https://docs.godotengine.org/en/stable/classes/class_inputeventjoypadmotion.html) events.

### get_action_description
`String` **get_action_description**(action: `StringName`) const

Returns the human-readable description of the given action.

### get_actions
`Array[StringName]` **get_actions**()

Returns an array of all actions in the [InputMap](Class-InputMap).

### get_input_action
`InputAction` **get_input_action**(action: `StringName`) const

Returns a copy of `action` as an [InputAction](Class-InputAction) with its deadzone and events, or `null` if the action does not exist. Changing the copy does not change the [InputMap](Class-InputMap); pass it to `set_input_action()` to apply it.

### get_input_action_layer
`InputActionLayer` **get_input_action_layer**(action: `StringName`) const

Returns the layer of `action`: `INPUT_ACTION_LAYER_BUILTIN` for the built-in `ui_*` actions (see `is_builtin_input_action()`), otherwise `INPUT_ACTION_LAYER_CUSTOM`.

### get_input_actions
`InputActions` **get_input_actions**(layer: `InputActionLayer`) const

Returns a copy of all actions of `layer` as an [InputActions](Class-InputActions) resource, in the order of `get_actions()`. Changing the copy does not change the [InputMap](Class-InputMap); pass it to `set_input_actions()` to apply it.

### has_action
`bool` **has_action**(action: `StringName`) const

Returns `true` if the [InputMap](Class-InputMap) has a registered action with the given name.

### is_builtin_input_action
`bool` **is_builtin_input_action**(action: `StringName`) const

Returns `true` if `action` is one of Godot's built-in actions (`ui_accept`, `ui_cancel`, ...), including their platform variants such as `ui_text_backspace_word.macos`. The check goes by name, so it is also `true` for a built-in action that is not in the [InputMap](Class-InputMap).

### is_custom_input_action
`bool` **is_custom_input_action**(action: `StringName`) const

Returns `true` if `action` exists in the [InputMap](Class-InputMap) and is not a built-in action.

### load_from_project_settings
`void` **load_from_project_settings**()

Clears all [InputEventAction](https://docs.godotengine.org/en/stable/classes/class_inputeventaction.html) in the [InputMap](Class-InputMap) and load it anew from [ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html).

### set_input_action
`void` **set_input_action**(action: `InputAction`)

Sets the deadzone and the events of the action named `InputAction.action` to those of `action`. The action is added if it does not exist yet; otherwise its old events are replaced.

### set_input_actions
`void` **set_input_actions**(actions: `InputActions`)

Calls `set_input_action()` for every action of `actions`. Actions of the [InputMap](Class-InputMap) that are not in `actions` stay unchanged.

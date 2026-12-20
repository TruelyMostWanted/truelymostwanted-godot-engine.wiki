# InputActions

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/172)

**Inherits:** [Settings](Class-Settings) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A collection of [InputAction](Class-InputAction)s with lookup by action name.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [actions](#actions)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_action](#add_action)<br>
&emsp;5.2\. [clear](#clear)<br>
&emsp;5.3\. [get_action](#get_action)<br>
&emsp;5.4\. [get_action_count](#get_action_count)<br>
&emsp;5.5\. [get_action_names](#get_action_names)<br>
&emsp;5.6\. [has_action](#has_action)<br>
&emsp;5.7\. [remove_action](#remove_action)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

An `InputActions` resource holds a list of [InputAction](Class-InputAction)s whose names are unique. The [InputMap](Class-InputMap) references two of them as its layers ([`InputMap.get_input_actions()`](Class-InputMap#get_input_actions)), and it is the settings resource of [InputMapSettingsServer](Class-InputMapSettingsServer). It emits `Resource.changed` when its list or one of its actions changes. Adding an action with a name that is already in the list replaces the old one in its place. Looking up an action by name is fast, also for hundreds of actions.

The list is the typed array `actions`, so it can be edited in the Inspector and saved as `.tres` or `.res` with the events as sub-resources. [InputMapSettingsServer](Class-InputMapSettingsServer) writes it to its settings file as records with named fields, one per action and one per event.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `InputAction[]` | [actions](#actions) | `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [add_action](#add_action)(action: `InputAction`) |
| 0.1.0 | `void` | [clear](#clear)() |
| 0.1.0 | `InputAction` | [get_action](#get_action)(action: `StringName`) const |
| 0.1.0 | `int` | [get_action_count](#get_action_count)() const |
| 0.1.0 | `StringName[]` | [get_action_names](#get_action_names)() const |
| 0.1.0 | `bool` | [has_action](#has_action)(action: `StringName`) const |
| 0.1.0 | `bool` | [remove_action](#remove_action)(action: `StringName`) |

## Property Descriptions

### actions
`InputAction[]` **actions** = `[]`
- `void set_actions(value: InputAction[])`
- `InputAction[] get_actions()`

The actions of the list. If several entries have the same name, the last one wins.

## Method Descriptions

### add_action
`void` **add_action**(action: `InputAction`)

Adds `action` at the end of `actions`. If an action with the same [`InputAction.action`](Class-InputAction#action) is already in the list, it is replaced by `action` in its place. Fails with an error if `action` is `null` or has no name.

### clear
`void` **clear**()

Removes all actions.

### get_action
`InputAction` **get_action**(action: `StringName`) const

Returns the action named `action`, or `null` if the list has none. The returned action is the one in the list, not a copy.

### get_action_count
`int` **get_action_count**() const

Returns the number of actions in the list.

### get_action_names
`StringName[]` **get_action_names**() const

Returns the names of all actions, in the order of `actions`.

### has_action
`bool` **has_action**(action: `StringName`) const

Returns `true` if the list has an action named `action`.

### remove_action
`bool` **remove_action**(action: `StringName`)

Removes the action named `action`. Returns `true` if an action was removed, `false` if the list has none with that name.

## Example

**GDScript**
```gdscript
var actions = InputActions.new()
var jump = InputAction.new()
jump.action = &"jump"
jump.events = InputMapSettingsServer.text_to_events("KeyboardLabel:Space; Gamepad:A")
actions.add_action(jump)
InputMap.set_input_actions(actions)
print(actions.has_action(&"jump")) # Prints true
```

**C#**
```csharp
var actions = new InputActions();
var jump = new InputAction();
jump.Action = "jump";
jump.Events = InputMapSettingsServer.TextToEvents("KeyboardLabel:Space; Gamepad:A");
actions.AddAction(jump);
InputMap.Singleton.SetInputActions(actions);
GD.Print(actions.HasAction("jump")); // Prints True
```

## Guides

- [Guide: Input-Map-Settings](Input-Map-Settings)
- [Guide: Settings-Servers](Settings-Servers)

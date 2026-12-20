# InputActionRebinder

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#191](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/191)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Captures the next input of the player, filters it and binds it to an action through [InputMapSettingsServer](Class-InputMapSettingsServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [canceled(action: `StringName`, event_index: `int`)](#canceledaction-stringname-event_index-int)<br>
&emsp;4.2\. [completed(action: `StringName`, event_index: `int`, event: `InputEvent`)](#completedaction-stringname-event_index-int-event-inputevent)<br>
&emsp;4.3\. [conflict(source_action: `StringName`, source_event_index: `int`, dest_action: `StringName`, dest_event_index: `int`)](#conflictsource_action-stringname-source_event_index-int-dest_action-stringname-dest_event_index-int)<br>
&emsp;4.4\. [started(action: `StringName`, event_index: `int`)](#startedaction-stringname-event_index-int)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum DeviceFilter](#enum-devicefilter)<br>
&emsp;5.2\. [enum ConflictMode](#enum-conflictmode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [axis_threshold](#axis_threshold)<br>
&emsp;6.2\. [conflict_mode](#conflict_mode)<br>
&emsp;6.3\. [device_filter](#device_filter)<br>
&emsp;6.4\. [gamepad_device](#gamepad_device)<br>
&emsp;6.5\. [ignored_actions](#ignored_actions)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [begin](#begin)<br>
&emsp;7.2\. [cancel](#cancel)<br>
&emsp;7.3\. [get_action](#get_action)<br>
&emsp;7.4\. [get_conflict_event](#get_conflict_event)<br>
&emsp;7.5\. [get_event_index](#get_event_index)<br>
&emsp;7.6\. [is_active](#is_active)<br>
&emsp;7.7\. [is_conflict_pending](#is_conflict_pending)<br>
&emsp;7.8\. [resolve_conflict_allow](#resolve_conflict_allow)<br>
&emsp;7.9\. [resolve_conflict_swap](#resolve_conflict_swap)<br>
&emsp;7.10\. [update](#update)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`InputActionRebinder` is the "press a key now" flow of a rebinding menu. `begin()` picks an action and an event index, the menu forwards its input events to `update()`, and the first usable event is bound at once through [InputMapSettingsServer](Class-InputMapSettingsServer). Mouse motion, released keys and buttons, echo events, weak stick moves and a modifier key pressed on its own are not used. The event is stored like the server stores it (a pressed key by its physical keycode, a stick by its axis and direction, for all devices), so it is exactly what a save and load of the settings gives back.

If another action already uses the event, `conflict_mode` decides: ask the menu (`CONFLICT_ASK`, the default), refuse and wait for another input, swap the two events, or allow both actions to use it. Conflicts are looked up in the merged [InputMap](Class-InputMap): the built-in and the custom actions, with the pending events of the actions that [InputMapSettingsServer](Class-InputMapSettingsServer) stores. Only events of the device class of `device_filter` are compared.

The signals of this class describe the flow (`started`, `conflict`, `completed`, `canceled`). The new events themselves are announced by the server: [`InputMapSettingsServer.action_events_changed`](Class-InputMapSettingsServer#action_events_changedaction-stringname) is emitted for every action that changed (both actions on a swap) after the change is applied to the [InputMap](Class-InputMap) and before `completed`. There is no built-in cancel key, because Escape can be a binding; the menu calls `cancel()`.

Several rebinders can run at the same time, for example one per player in local co-op with `device_filter` `DEVICE_GAMEPAD` and their own `gamepad_device`. Use it from the main thread.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `float` | [axis_threshold](#axis_threshold) | `0.5` |
| 0.1.0 | `ConflictMode` | [conflict_mode](#conflict_mode) | `0` |
| 0.1.0 | `DeviceFilter` | [device_filter](#device_filter) | `0` |
| 0.1.0 | `int` | [gamepad_device](#gamepad_device) | `-1` |
| 0.1.0 | `PackedStringArray` | [ignored_actions](#ignored_actions) | `PackedStringArray()` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [begin](#begin)(action: `StringName`, event_index: `int`) |
| 0.1.0 | `void` | [cancel](#cancel)() |
| 0.1.0 | `StringName` | [get_action](#get_action)() const |
| 0.1.0 | `InputEvent` | [get_conflict_event](#get_conflict_event)() const |
| 0.1.0 | `int` | [get_event_index](#get_event_index)() const |
| 0.1.0 | `bool` | [is_active](#is_active)() const |
| 0.1.0 | `bool` | [is_conflict_pending](#is_conflict_pending)() const |
| 0.1.0 | `Error` | [resolve_conflict_allow](#resolve_conflict_allow)() |
| 0.1.0 | `Error` | [resolve_conflict_swap](#resolve_conflict_swap)() |
| 0.1.0 | `bool` | [update](#update)(event: `InputEvent`) |

## Signals

### canceled(action: `StringName`, event_index: `int`)

Emitted when `cancel()` ends the session, or `begin()` starts a new one while this one was active. Nothing was changed.

### completed(action: `StringName`, event_index: `int`, event: `InputEvent`)

Emitted when the session ended with `event` bound to `action`. `event_index` is the index where the event is now, counted like in `begin()` (an index behind the last event becomes the index of the added event). `event` is in the stored form of [InputMapSettingsServer](Class-InputMapSettingsServer).

It is emitted after the server changed the events and after [`InputMapSettingsServer.action_events_changed`](Class-InputMapSettingsServer#action_events_changedaction-stringname) was emitted for every changed action (both actions on a swap). In `SettingsServer.APPLY_MODE_IMMEDIATE` the new binding is in [InputMap](Class-InputMap) already. Also emitted if the event was already in this slot (nothing changed, so the server emits nothing).

### conflict(source_action: `StringName`, source_event_index: `int`, dest_action: `StringName`, dest_event_index: `int`)

Emitted once for each other action that uses the captured event, in `CONFLICT_ASK` and `CONFLICT_REJECT` (and in `CONFLICT_SWAP` if the other action can't be changed, which is then handled like `CONFLICT_REJECT`). `source_action` and `source_event_index` are the slot being rebound, `dest_action` and `dest_event_index` the slot of the other action that has the event, counted like in `begin()`. `get_conflict_event()` returns the event.

### started(action: `StringName`, event_index: `int`)

Emitted by `begin()` when the rebinder starts waiting for the input of `action`. A menu shows "Press a key..." here.

## Enumerations

### enum DeviceFilter

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `DEVICE_ANY` | 0 | Keys, mouse buttons, joypad buttons and joypad axes are captured. the event index of `begin()` counts all events of the action. |
| 0.1.0 | `DEVICE_KEYBOARD_MOUSE` | 1 | Only keys and mouse buttons are captured; the event index of `begin()` counts the key and mouse button events of the action together. |
| 0.1.0 | `DEVICE_GAMEPAD` | 2 | Only joypad buttons and axes are captured (of `gamepad_device`, if set); the event index of `begin()` counts the joypad events of the action. |

### enum ConflictMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `CONFLICT_ASK` | 0 | `conflict` is emitted and the rebinder waits for the decision of the menu: `resolve_conflict_swap()`, `resolve_conflict_allow()` or `cancel()`. |
| 0.1.0 | `CONFLICT_REJECT` | 1 | `conflict` is emitted, nothing is bound and the rebinder waits for another input. |
| 0.1.0 | `CONFLICT_SWAP` | 2 | The event is bound, and the other action gets the old event of the slot in exchange (if the slot was empty, the other action only loses the event). Both actions change in one step of [InputMapSettingsServer](Class-InputMapSettingsServer): one apply and one save. If more than one action uses the event, the first gets the old event and the others lose it. An action the server does not store can't be changed; then it is handled like `CONFLICT_REJECT`. |
| 0.1.0 | `CONFLICT_ALLOW` | 3 | The event is bound and the other actions keep it too; no `conflict` is emitted. |

## Property Descriptions

### axis_threshold
`float` **axis_threshold** = `0.5`
- `void set_axis_threshold(value: float)`
- `float get_axis_threshold()`

How far a stick or trigger must move (from `0.0` to `1.0`) before its motion is bound. The direction of the axis is part of the binding (`GamepadAxis:LeftStickUp`).

### conflict_mode
`ConflictMode` **conflict_mode** = `0`
- `void set_conflict_mode(value: ConflictMode)`
- `ConflictMode get_conflict_mode()`

What happens if another action already uses the captured event.

### device_filter
`DeviceFilter` **device_filter** = `0`
- `void set_device_filter(value: DeviceFilter)`
- `DeviceFilter get_device_filter()`

Which devices are captured. It also decides how the event index of `begin()` counts and which events are compared for conflicts.

### gamepad_device
`int` **gamepad_device** = `-1`
- `void set_gamepad_device(value: int)`
- `int get_gamepad_device()`

The device id of the only joypad whose input is captured, or `-1` for any joypad. The binding itself is stored for all joypads, like [`InputMapSettingsServer.rebind()`](Class-InputMapSettingsServer#rebind) stores it.

### ignored_actions
`PackedStringArray` **ignored_actions** = `PackedStringArray()`
- `void set_ignored_actions(value: PackedStringArray)`
- `PackedStringArray get_ignored_actions()`

Actions that never count as a conflict, for example the built-in `ui_*` actions when the game does not mind that `Space` also presses a focused button.

## Method Descriptions

### begin
`Error` **begin**(action: `StringName`, event_index: `int`)

Starts waiting for the input that becomes event `event_index` of `action` and emits `started`. `event_index` counts the events of the action in the device class of `device_filter`: keys and mouse buttons together for `DEVICE_KEYBOARD_MOUSE`, joypad buttons and axes for `DEVICE_GAMEPAD`, all events for `DEVICE_ANY`. It matches a column of a menu such as "Keyboard 1", "Keyboard 2" and "Gamepad". An index behind the last event adds the event at the end. A session that is still active is canceled first (`canceled`).

Returns `ERR_DOES_NOT_EXIST` if there is no such action, `ERR_UNAVAILABLE` if [InputMapSettingsServer](Class-InputMapSettingsServer) does not store the action in its [`InputMapSettingsServer.save_mode`](Class-InputMapSettingsServer#save_mode) (a built-in `ui_*` action in `InputMapSettingsServer.SAVE_MODE_CUSTOM_ONLY`), and `ERR_INVALID_PARAMETER` for a negative index.

### cancel
`void` **cancel**()

Ends the session without a change and emits `canceled`. Also closes an open conflict of `CONFLICT_ASK`. Does nothing if no session is active.

### get_action
`StringName` **get_action**() const

Returns the action of the active session, or an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if no session is active.

### get_conflict_event
`InputEvent` **get_conflict_event**() const

Returns the event of the last conflict of the active session in its stored form (see [`InputMapSettingsServer.get_event_label()`](Class-InputMapSettingsServer#get_event_label) for the text of a menu), or `null` if there was none. Use it in `conflict` to show a question such as "Space is already used by Jump".

### get_event_index
`int` **get_event_index**() const

Returns the event index of the active session, or `-1` if no session is active.

### is_active
`bool` **is_active**() const

Returns `true` between `begin()` and the end of the session (`completed` or `canceled`).

### is_conflict_pending
`bool` **is_conflict_pending**() const

Returns `true` if a conflict of `CONFLICT_ASK` waits for `resolve_conflict_swap()`, `resolve_conflict_allow()` or `cancel()`. Meanwhile `update()` uses no events.

### resolve_conflict_allow
`Error` **resolve_conflict_allow**()

Answers an open conflict of `CONFLICT_ASK`: the event is bound and the other actions keep it too. Emits `completed`.

Returns `ERR_UNCONFIGURED` if no conflict is open.

### resolve_conflict_swap
`Error` **resolve_conflict_swap**()

Answers an open conflict of `CONFLICT_ASK` by swapping, like `CONFLICT_SWAP`. Emits `completed`.

Returns `ERR_UNCONFIGURED` if no conflict is open, and `ERR_UNAVAILABLE` if an action in conflict is not stored by [InputMapSettingsServer](Class-InputMapSettingsServer); then the conflict stays open.

### update
`bool` **update**(event: `InputEvent`)

Gives the rebinder an input event, usually from [`Node._input()`](https://docs.godotengine.org/en/latest/classes/class_node.html#class-node-private-method-input). Returns `true` if the event was used, so the caller can mark it as handled (`Viewport.set_input_as_handled()`).

Not used: events while no session is active or a conflict of `CONFLICT_ASK` is open, mouse motion and other events that can't be bound (touch, MIDI, actions), released keys and buttons, echo events, joypad motion weaker than `axis_threshold`, and events outside `device_filter` or from another pad than `gamepad_device`.

A modifier key (`Shift`, `Ctrl`, `Alt`, `Meta`) pressed on its own is used but not bound yet: if another key follows, the combination is bound (`Keyboard:Ctrl+S`); if the modifier is released first, the modifier alone is bound.

A usable event without conflict is bound at once and `completed` is emitted. With a conflict, `conflict_mode` decides.

## Example

**GDScript**
```gdscript
var rebinder := InputActionRebinder.new()

func _ready():
	rebinder.device_filter = InputActionRebinder.DEVICE_KEYBOARD_MOUSE
	rebinder.completed.connect(func(action, index, event): print("%s: %s" % [action, InputMapSettingsServer.get_event_label(event)]))

func _on_jump_button_pressed():
	rebinder.begin(&"jump", 0)

func _input(event):
	if rebinder.update(event):
		get_viewport().set_input_as_handled()
```

**C#**
```csharp
private InputActionRebinder _rebinder = new InputActionRebinder();

public override void _Ready()
{
	_rebinder.DeviceFilter = InputActionRebinder.DeviceFilterEnum.KeyboardMouse;
	_rebinder.Completed += (action, index, @event) => GD.Print($"{action}: {InputMapSettingsServer.GetEventLabel(@event)}");
}

private void OnJumpButtonPressed()
{
	_rebinder.Begin("jump", 0);
}

public override void _Input(InputEvent @event)
{
	if (_rebinder.Update(@event))
	{
		GetViewport().SetInputAsHandled();
	}
}
```

**C#**
```csharp
private InputActionRebinder _rebinder = new InputActionRebinder();

public override void _Ready()
{
    _rebinder.DeviceFilter = InputActionRebinder.DeviceFilterEnum.KeyboardMouse;
    _rebinder.Completed += (action, index, @event) => GD.Print($"{action}: {InputMapSettingsServer.GetEventLabel(@event)}");
}

private void OnJumpButtonPressed()
{
    _rebinder.Begin("jump", 0);
}

public override void _Input(InputEvent @event)
{
    if (_rebinder.Update(@event))
    {
        GetViewport().SetInputAsHandled();
    }
}

```

## Guides

- [Input Icons](Input-Icons)
- [Input Map Settings](Input-Map-Settings)

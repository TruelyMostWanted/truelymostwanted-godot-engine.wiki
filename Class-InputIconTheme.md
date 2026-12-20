# InputIconTheme

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Custom icons per key, mouse button, gamepad button and gamepad axis direction.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [fallback_joy_axis_icon](#fallback_joy_axis_icon)<br>
&emsp;4.2\. [fallback_joy_button_icon](#fallback_joy_button_icon)<br>
&emsp;4.3\. [fallback_key_icon](#fallback_key_icon)<br>
&emsp;4.4\. [fallback_mouse_button_icon](#fallback_mouse_button_icon)<br>
&emsp;4.5\. [joy_axis_icons](#joy_axis_icons)<br>
&emsp;4.6\. [joy_button_icons](#joy_button_icons)<br>
&emsp;4.7\. [key_icons](#key_icons)<br>
&emsp;4.8\. [mouse_button_icons](#mouse_button_icons)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [clear](#clear)<br>
&emsp;5.2\. [get_fallback_icon](#get_fallback_icon)<br>
&emsp;5.3\. [get_icon](#get_icon)<br>
&emsp;5.4\. [get_icon_for_text](#get_icon_for_text)<br>
&emsp;5.5\. [get_joy_axis_icon](#get_joy_axis_icon)<br>
&emsp;5.6\. [get_joy_button_icon](#get_joy_button_icon)<br>
&emsp;5.7\. [get_key_icon](#get_key_icon)<br>
&emsp;5.8\. [get_mouse_button_icon](#get_mouse_button_icon)<br>
&emsp;5.9\. [has_icon](#has_icon)<br>
&emsp;5.10\. [set_joy_axis_icon](#set_joy_axis_icon)<br>
&emsp;5.11\. [set_joy_button_icon](#set_joy_button_icon)<br>
&emsp;5.12\. [set_key_icon](#set_key_icon)<br>
&emsp;5.13\. [set_mouse_button_icon](#set_mouse_button_icon)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

An `InputIconTheme` assigns a [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) to each `Key`, `MouseButton`, `JoyButton` and gamepad axis direction, plus one fallback icon per event type. Use it for in-game button prompts, and register it in [InputIconServer](Class-InputIconServer) (or in the project settings `input_devices/icons/*`) so the editor's Input Map shows the icons too.

A new theme made in the editor (FileSystem dock, resource picker or the Inspector toolbar's **New Resource**) starts with the icons of the Input Map: the four fallback icons and the 9 mouse button icons, as [DPITexture](https://docs.godotengine.org/en/stable/classes/class_dpitexture.html)s that keep their SVG text, so they are saved with the theme and can be replaced or extracted with **Make Unique**. A theme made in code starts empty.

In the Inspector, every value has its own property, grouped as **Keyboard**, **Mouse**, **Gamepad Buttons** and **Gamepad Axes**. The icons are saved in `key_icons`, `mouse_button_icons`, `joy_button_icons` and `joy_axis_icons`, keyed by the text names of [`InputAction.event_to_text()`](Class-InputAction#event_to_text) (`"Space"`, `"Left"`, `"LeftStickPress"`, `"LeftStickLeft"`).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `Texture2D` | [fallback_joy_axis_icon](#fallback_joy_axis_icon) |  |
| 0.3.0 | `Texture2D` | [fallback_joy_button_icon](#fallback_joy_button_icon) |  |
| 0.3.0 | `Texture2D` | [fallback_key_icon](#fallback_key_icon) |  |
| 0.3.0 | `Texture2D` | [fallback_mouse_button_icon](#fallback_mouse_button_icon) |  |
| 0.3.0 | `Dictionary` | [joy_axis_icons](#joy_axis_icons) | `{}` |
| 0.3.0 | `Dictionary` | [joy_button_icons](#joy_button_icons) | `{}` |
| 0.3.0 | `Dictionary` | [key_icons](#key_icons) | `{}` |
| 0.3.0 | `Dictionary` | [mouse_button_icons](#mouse_button_icons) | `{}` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `void` | [clear](#clear)() |
| 0.3.0 | `Texture2D` | [get_fallback_icon](#get_fallback_icon)(event: `InputEvent`) const |
| 0.3.0 | `Texture2D` | [get_icon](#get_icon)(event: `InputEvent`, use_fallback: `bool` = `true`) const |
| 0.3.0 | `Texture2D` | [get_icon_for_text](#get_icon_for_text)(text: `String`, use_fallback: `bool` = `true`) const |
| 0.3.0 | `Texture2D` | [get_joy_axis_icon](#get_joy_axis_icon)(axis: `JoyAxis`, direction: `float`) const |
| 0.3.0 | `Texture2D` | [get_joy_button_icon](#get_joy_button_icon)(button: `JoyButton`) const |
| 0.3.0 | `Texture2D` | [get_key_icon](#get_key_icon)(key: `Key`) const |
| 0.3.0 | `Texture2D` | [get_mouse_button_icon](#get_mouse_button_icon)(button: `MouseButton`) const |
| 0.3.0 | `bool` | [has_icon](#has_icon)(event: `InputEvent`) const |
| 0.3.0 | `void` | [set_joy_axis_icon](#set_joy_axis_icon)(axis: `JoyAxis`, direction: `float`, icon: `Texture2D`) |
| 0.3.0 | `void` | [set_joy_button_icon](#set_joy_button_icon)(button: `JoyButton`, icon: `Texture2D`) |
| 0.3.0 | `void` | [set_key_icon](#set_key_icon)(key: `Key`, icon: `Texture2D`) |
| 0.3.0 | `void` | [set_mouse_button_icon](#set_mouse_button_icon)(button: `MouseButton`, icon: `Texture2D`) |

## Property Descriptions

### fallback_joy_axis_icon
`Texture2D` **fallback_joy_axis_icon**
- `void set_fallback_joy_axis_icon(value: Texture2D)`
- `Texture2D get_fallback_joy_axis_icon()`

Icon for gamepad axis directions without an own icon.

### fallback_joy_button_icon
`Texture2D` **fallback_joy_button_icon**
- `void set_fallback_joy_button_icon(value: Texture2D)`
- `Texture2D get_fallback_joy_button_icon()`

Icon for gamepad buttons without an own icon.

### fallback_key_icon
`Texture2D` **fallback_key_icon**
- `void set_fallback_key_icon(value: Texture2D)`
- `Texture2D get_fallback_key_icon()`

Icon for keys without an own icon.

### fallback_mouse_button_icon
`Texture2D` **fallback_mouse_button_icon**
- `void set_fallback_mouse_button_icon(value: Texture2D)`
- `Texture2D get_fallback_mouse_button_icon()`

Icon for mouse buttons without an own icon.

### joy_axis_icons
`Dictionary` **joy_axis_icons** = `{}`
- `void set_joy_axis_icons(value: Dictionary)`
- `Dictionary get_joy_axis_icons()`

The icons of the gamepad axis directions, keyed by the direction names of [`InputAction.event_to_text()`](Class-InputAction#event_to_text) (`"LeftStickLeft"`, `"LeftStickRight"`, `"LeftStickUp"`, `"LeftStickDown"`, the same for `RightStick`, `"LeftTrigger"`, `"RightTrigger"`). Setting it replaces all axis icons; unknown names are reported and skipped.

### joy_button_icons
`Dictionary` **joy_button_icons** = `{}`
- `void set_joy_button_icons(value: Dictionary)`
- `Dictionary get_joy_button_icons()`

The icons of the gamepad buttons, keyed by the button names of [`InputAction.event_to_text()`](Class-InputAction#event_to_text) (`"A"`, `"LeftStickPress"`, `"DPadUp"`, ...). `JoyButton` values are accepted as keys when it is set.

### key_icons
`Dictionary` **key_icons** = `{}`
- `void set_key_icons(value: Dictionary)`
- `Dictionary get_key_icons()`

The icons of the keys, keyed by the key names of [`InputAction.event_to_text()`](Class-InputAction#event_to_text) (`"Space"`, `"A"`, `"Escape"`, ...). `Key` values are accepted as keys when it is set.

### mouse_button_icons
`Dictionary` **mouse_button_icons** = `{}`
- `void set_mouse_button_icons(value: Dictionary)`
- `Dictionary get_mouse_button_icons()`

The icons of the mouse buttons, keyed by the button names of [`InputAction.event_to_text()`](Class-InputAction#event_to_text) (`"Left"`, `"Right"`, `"WheelUp"`, ...). `MouseButton` values are accepted as keys when it is set.

## Method Descriptions

### clear
`void` **clear**()

Removes all icons, including the fallback icons.

### get_fallback_icon
`Texture2D` **get_fallback_icon**(event: `InputEvent`) const

Returns the fallback icon of the event's type (`fallback_key_icon`, `fallback_mouse_button_icon`, `fallback_joy_button_icon` or `fallback_joy_axis_icon`), or `null` for other event types.

### get_icon
`Texture2D` **get_icon**(event: `InputEvent`, use_fallback: `bool` = `true`) const

Returns the icon of the event's key, mouse button, gamepad button or axis direction. If there is none and `use_fallback` is `true`, returns the fallback icon of the event's type. Returns `null` if there is no icon.

Modifiers and the device of the event are ignored. For keys, the physical keycode is used, else the keycode, else the key label.

### get_icon_for_text
`Texture2D` **get_icon_for_text**(text: `String`, use_fallback: `bool` = `true`) const

Like `get_icon()` for the event of a text form of [`InputAction.text_to_event()`](Class-InputAction#text_to_event), for example `"Keyboard:Space"`, `"Gamepad:A"` or `"GamepadAxis:LeftStickLeft"`. Returns `null` if the text is not valid.

### get_joy_axis_icon
`Texture2D` **get_joy_axis_icon**(axis: `JoyAxis`, direction: `float`) const

Returns the icon of a gamepad axis direction, or `null`. Only the sign of `direction` counts: below `0.0` is the negative direction (left or up on a stick).

### get_joy_button_icon
`Texture2D` **get_joy_button_icon**(button: `JoyButton`) const

Returns the icon of a gamepad button, or `null`.

### get_key_icon
`Texture2D` **get_key_icon**(key: `Key`) const

Returns the icon of a key, or `null`. Modifier masks in `key` are ignored.

### get_mouse_button_icon
`Texture2D` **get_mouse_button_icon**(button: `MouseButton`) const

Returns the icon of a mouse button, or `null`.

### has_icon
`bool` **has_icon**(event: `InputEvent`) const

Returns `true` if the theme has an icon for the event's key, button or axis direction (fallback icons do not count).

### set_joy_axis_icon
`void` **set_joy_axis_icon**(axis: `JoyAxis`, direction: `float`, icon: `Texture2D`)

Sets the icon of a gamepad axis direction; `null` removes it. Only the sign of `direction` counts. Triggers only use the positive direction.

### set_joy_button_icon
`void` **set_joy_button_icon**(button: `JoyButton`, icon: `Texture2D`)

Sets the icon of a gamepad button; `null` removes it.

### set_key_icon
`void` **set_key_icon**(key: `Key`, icon: `Texture2D`)

Sets the icon of a key; `null` removes it. Modifier masks in `key` are ignored.

### set_mouse_button_icon
`void` **set_mouse_button_icon**(button: `MouseButton`, icon: `Texture2D`)

Sets the icon of a mouse button; `null` removes it.

## Example

**GDScript**
```gdscript
var icons = InputIconTheme.new()
icons.set_key_icon(KEY_SPACE, preload("res://prompts/space.png"))
icons.set_joy_button_icon(JOY_BUTTON_A, preload("res://prompts/a.png"))
icons.set_joy_axis_icon(JOY_AXIS_LEFT_X, -1.0, preload("res://prompts/left_stick_left.png"))
var icon = icons.get_icon_for_text("Gamepad:A")
```

**C#**
```csharp
var icons = new InputIconTheme();
icons.SetKeyIcon(Key.Space, GD.Load<Texture2D>("res://prompts/space.png"));
icons.SetJoyButtonIcon(JoyButton.A, GD.Load<Texture2D>("res://prompts/a.png"));
icons.SetJoyAxisIcon(JoyAxis.LeftX, -1.0f, GD.Load<Texture2D>("res://prompts/left_stick_left.png"));
Texture2D icon = icons.GetIconForText("Gamepad:A");
```

**C++ (GDExtension)**
```cpp
Ref<InputIconTheme> icons;
icons.instantiate();
ResourceLoader *loader = ResourceLoader::get_singleton();
icons->set_key_icon(KEY_SPACE, loader->load("res://prompts/space.png"));
icons->set_joy_button_icon(JOY_BUTTON_A, loader->load("res://prompts/a.png"));
icons->set_joy_axis_icon(JOY_AXIS_LEFT_X, -1.0, loader->load("res://prompts/left_stick_left.png"));
Ref<Texture2D> icon = icons->get_icon_for_text("Gamepad:A");
```

## Guides

- [Guide: Input Icons](Input-Icons)

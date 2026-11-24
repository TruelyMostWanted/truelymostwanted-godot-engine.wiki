# InputIconServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Returns the icon of an input event from one [InputIconSet](Class-InputIconSet) per device family.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [icon_set_changed(family: `InputIconServer.InputIconFamily`)](#icon_set_changedfamily-inputiconserverinputiconfamily)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum InputIconFamily](#enum-inputiconfamily)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [gamepad_family](#gamepad_family)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_device_family](#get_device_family)<br>
&emsp;8.2\. [get_event_family](#get_event_family)<br>
&emsp;8.3\. [get_family_for_joy_name](#get_family_for_joy_name)<br>
&emsp;8.4\. [get_icon](#get_icon)<br>
&emsp;8.5\. [get_icon_for_text](#get_icon_for_text)<br>
&emsp;8.6\. [get_icon_set](#get_icon_set)<br>
&emsp;8.7\. [has_icon_set_override](#has_icon_set_override)<br>
&emsp;8.8\. [reset_icon_set](#reset_icon_set)<br>
&emsp;8.9\. [set_icon_set](#set_icon_set)
<!-- /toc -->

## Description

`InputIconServer` holds one [InputIconSet](Class-InputIconSet) per `InputIconFamily` (keyboard and mouse, generic gamepad, Xbox, PlayStation, Nintendo). The sets come from the project settings `input_devices/icons/keyboard_mouse`, `input_devices/icons/generic_gamepad`, `input_devices/icons/xbox`, `input_devices/icons/playstation` and `input_devices/icons/nintendo` (loaded on first use), or from `set_icon_set()` at runtime.

`get_icon()` picks the family from the event: keys and mouse buttons use `INPUT_ICON_FAMILY_KEYBOARD_MOUSE`; gamepad events use `gamepad_family` if it is set, else the family of the event's device (joypad name and vendor id), else, for events of all devices, the family of the first connected gamepad, else `INPUT_ICON_FAMILY_GENERIC_GAMEPAD`.

The editor's Input Map uses the same icons when they are set and the theme icons otherwise.

The singleton is `InputIconServer` in GDScript, the static class `InputIconServer` in C# (instance type `InputIconServerInstance`) and `InputIconServer::get_singleton()` in GDExtension. The C# enum is `InputIconServer.InputIconFamily` with values like `InputIconFamily.Xbox`.

**GDScript**
```gdscript
func _ready():
    InputIconServer.icon_set_changed.connect(_update_prompt)
    _update_prompt(InputIconServer.INPUT_ICON_FAMILY_AUTO)

func _update_prompt(_family):
    var events = InputMap.action_get_events("jump")
    if not events.is_empty():
        $Prompt.texture = InputIconServer.get_icon(events[0])
```

**C#**
```csharp
public override void _Ready()
{
    InputIconServer.IconSetChanged += family => UpdatePrompt();
    UpdatePrompt();
}

private void UpdatePrompt()
{
    var events = InputMap.ActionGetEvents("jump");
    if (events.Count > 0)
    {
        GetNode<TextureRect>("Prompt").Texture = InputIconServer.GetIcon(events[0]);
    }
}
```

**C++ (GDExtension)**
```cpp
InputIconServer *server = InputIconServer::get_singleton();

Ref<InputIconSet> icons;
icons.instantiate();
icons->set_key_icon(KEY_SPACE, ResourceLoader::get_singleton()->load("res://prompts/space.png"));
icons->set_joy_button_icon(JOY_BUTTON_A, ResourceLoader::get_singleton()->load("res://prompts/a.png"));
icons->set_joy_axis_icon(JOY_AXIS_LEFT_X, -1.0, ResourceLoader::get_singleton()->load("res://prompts/left_stick_left.png"));
server->set_icon_set(InputIconServer::INPUT_ICON_FAMILY_XBOX, icons);

TypedArray<InputEvent> events = InputMap::get_singleton()->action_get_events("jump");
if (!events.is_empty()) {
    Ref<Texture2D> icon = server->get_icon(events[0]);
}
```

**Note:** No icon images are shipped with the engine; a project brings its own.

## Tutorials

- [Guide: Input Icons](Input-Icons)

## Properties

| Type | Name | Default |
|---|---|---|
| `InputIconServer.InputIconFamily` | [gamepad_family](#gamepad_family) | `-1` |

## Methods

| Return | Signature |
|---|---|
| `InputIconServer.InputIconFamily` | [get_device_family](#get_device_family)(device: `int`) const |
| `InputIconServer.InputIconFamily` | [get_event_family](#get_event_family)(event: `InputEvent`) const |
| `InputIconServer.InputIconFamily` | [get_family_for_joy_name](#get_family_for_joy_name)(joy_name: `String`, vendor_id: `int` = `-1`) static |
| `Texture2D` | [get_icon](#get_icon)(event: `InputEvent`, family: `InputIconServer.InputIconFamily` = `-1`) |
| `Texture2D` | [get_icon_for_text](#get_icon_for_text)(text: `String`, family: `InputIconServer.InputIconFamily` = `-1`) |
| `InputIconSet` | [get_icon_set](#get_icon_set)(family: `InputIconServer.InputIconFamily`) |
| `bool` | [has_icon_set_override](#has_icon_set_override)(family: `InputIconServer.InputIconFamily`) const |
| `void` | [reset_icon_set](#reset_icon_set)(family: `InputIconServer.InputIconFamily`) |
| `void` | [set_icon_set](#set_icon_set)(family: `InputIconServer.InputIconFamily`, set: `InputIconSet`) |

## Signals

### icon_set_changed(family: `InputIconServer.InputIconFamily`)

Emitted when the set of `family` was replaced or reset, when its project setting changed, or when the set itself changed (for example when it is edited in the Inspector). Prompts should look up their icons again. When `gamepad_family` changes, it is emitted with `INPUT_ICON_FAMILY_GENERIC_GAMEPAD`.

## Enumerations

### enum InputIconFamily

| Constant | Value | Description |
|---|---|---|
| `INPUT_ICON_FAMILY_AUTO` | -1 | Chooses the family from the event and its device. |
| `INPUT_ICON_FAMILY_KEYBOARD_MOUSE` | 0 | Icons for keys and mouse buttons. |
| `INPUT_ICON_FAMILY_GENERIC_GAMEPAD` | 1 | Icons for gamepads of unknown make; also the second choice for the other gamepad families. |
| `INPUT_ICON_FAMILY_XBOX` | 2 | Icons for Xbox and XInput gamepads. |
| `INPUT_ICON_FAMILY_PLAYSTATION` | 3 | Icons for PlayStation gamepads. |
| `INPUT_ICON_FAMILY_NINTENDO` | 4 | Icons for Nintendo gamepads (Switch Pro Controller, Joy-Con). |
| `INPUT_ICON_FAMILY_MAX` | 5 | Number of families. |

## Property Descriptions

### gamepad_family

`InputIconServer.InputIconFamily` gamepad_family = `-1`

If not `INPUT_ICON_FAMILY_AUTO`, all gamepad events use this family, for example when the player chooses "PlayStation prompts" in the options.

## Method Descriptions

### get_device_family

`InputIconServer.InputIconFamily` get_device_family(device: `int`) const

Returns the family of a connected joypad from its name and vendor id (`Input.get_joy_name()`, `Input.get_joy_info()`). Returns `INPUT_ICON_FAMILY_GENERIC_GAMEPAD` if the joypad is unknown or not connected.

### get_event_family

`InputIconServer.InputIconFamily` get_event_family(event: `InputEvent`) const

Returns the family `get_icon()` uses for `event` with `INPUT_ICON_FAMILY_AUTO`.

### get_family_for_joy_name

`InputIconServer.InputIconFamily` get_family_for_joy_name(joy_name: `String`, vendor_id: `int` = `-1`) static

Returns the family of a joypad name and USB vendor id. The vendor ids of Microsoft (`0x045E`), Sony (`0x054C`) and Nintendo (`0x057E`) decide first, also as hex text in the name (the `Gamepad.id` of browsers, for example `"054c-0ce6-Wireless Controller"`); then names such as `Xbox`, `XInput`, `PS5`, `DualSense`, `Nintendo` or `Joy-Con`. Returns `INPUT_ICON_FAMILY_GENERIC_GAMEPAD` for other names.

### get_icon

`Texture2D` get_icon(event: `InputEvent`, family: `InputIconServer.InputIconFamily` = `-1`)

Returns the icon of `event`. With `INPUT_ICON_FAMILY_AUTO`, the family is chosen as described in the class description. The lookup order is: the icon of the event in the family's set, the icon in the `INPUT_ICON_FAMILY_GENERIC_GAMEPAD` set (for the Xbox, PlayStation and Nintendo families), the fallback icon of the event type in the same order. Returns `null` if no set has an icon.

### get_icon_for_text

`Texture2D` get_icon_for_text(text: `String`, family: `InputIconServer.InputIconFamily` = `-1`)

Like `get_icon()` for the event of a text form of `InputAction.text_to_event()`, for example `"Gamepad:A"` or `"Keyboard:Space"`.

### get_icon_set

`InputIconSet` get_icon_set(family: `InputIconServer.InputIconFamily`)

Returns the set of a family: the set of `set_icon_set()`, else the set of the project setting `input_devices/icons/<family>`, else `null`.

### has_icon_set_override

`bool` has_icon_set_override(family: `InputIconServer.InputIconFamily`) const

Returns `true` if the family's set was set with `set_icon_set()` and the project setting is ignored.

### reset_icon_set

`void` reset_icon_set(family: `InputIconServer.InputIconFamily`)

Drops the set of `set_icon_set()`; the project setting applies again. Emits `icon_set_changed`.

### set_icon_set

`void` set_icon_set(family: `InputIconServer.InputIconFamily`, set: `InputIconSet`)

Sets the set of a family at runtime, in place of the project setting. `null` means no set for this family; use `reset_icon_set()` to return to the project setting. Emits `icon_set_changed`.

Issue: #198

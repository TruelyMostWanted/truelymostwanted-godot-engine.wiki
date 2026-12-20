# Input Icons

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#198](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/198) [!209](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/209)

Button prompts ("Press A to jump") need one icon per key, mouse button, gamepad button and stick direction, and the right gamepad family (Xbox, PlayStation, Nintendo). `InputIconTheme` holds the icons, `InputIconServer` picks the theme for the player's device. The editor's Input Map shows the same icons.

To follow along, open the folder `input-icons/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/input-icons): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`example_icons.tres`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Create an icon theme](#create-an-icon-theme)<br>
3\. [Register the themes in the project settings](#register-the-themes-in-the-project-settings)<br>
4\. [Editor](#editor)<br>
5\. [Show the prompt of an action](#show-the-prompt-of-an-action)<br>
6\. [Let the player choose the gamepad icons](#let-the-player-choose-the-gamepad-icons)<br>
7\. [Fallback icons](#fallback-icons)<br>
8\. [Further](#further)
<!-- /toc -->

## How it works

An `InputIconTheme` is a resource with one `Texture2D` per value: keys, the 9 mouse buttons, the gamepad buttons and the 10 axis directions (`LeftStickLeft` … `RightTrigger`), plus one fallback icon per event type. The names are the text names of [InputAction](Class-InputAction) (`Keyboard:Space`, `Gamepad:A`, `GamepadAxis:LeftStickLeft`).

`InputIconServer` holds one theme per family: `KEYBOARD_MOUSE`, `GENERIC_GAMEPAD`, `XBOX`, `PLAYSTATION`, `NINTENDO`. `get_icon(event)` uses `KEYBOARD_MOUSE` for keys and mouse buttons and the family of the gamepad for gamepad events (from its name and vendor id). It looks for the icon in the family's set, then in the `GENERIC_GAMEPAD` set, then for the fallback icons in the same order, and returns `null` if nothing matches.

## Create an icon theme

In the FileSystem dock: **New Resource > InputIconTheme**. The Inspector shows one slot per value, grouped as **Keyboard**, **Mouse**, **Gamepad Buttons** and **Gamepad Axes**; drag the images of a prompt pack (for example a CC0 pack) onto the slots. Only filled slots are saved.

A new theme made in the editor (**New InputIconTheme** on an Inspector property, the Inspector toolbar's **New Resource**, or FileSystem **New Resource**) starts with the icons of the Input Map as `DPITexture`s that keep their SVG text: the four fallback icons (`Keyboard`, `Mouse`, `JoyButton`, `JoyAxis`) and the 9 mouse button icons. They are saved in the `.tres` and exported with it. Replace a slot like any other, clear it with one click, or extract one with **Make Unique** or **Save As** on the icon. The editor's `KeyboardPhysical` and `KeyboardLabel` icons get no slot. The SVGs are the dark editor theme's colors. A theme made in code (`InputIconTheme.new()`) stays empty: the editor icons are not part of export templates.

![Inspector of a new InputIconTheme: it starts with the default mouse icons and the fallback icons](images/Input-Icons/insp-input-icon-set.png)

From code:

**GDScript**
```gdscript
var xbox := InputIconTheme.new()
xbox.set_joy_button_icon(JOY_BUTTON_A, preload("res://prompts/xbox/a.png"))
xbox.set_joy_axis_icon(JOY_AXIS_LEFT_X, -1.0, preload("res://prompts/xbox/left_stick_left.png"))
xbox.joy_button_icons = {"B": preload("res://prompts/xbox/b.png"), "LeftStickPress": preload("res://prompts/xbox/ls.png")}
ResourceSaver.save(xbox, "res://prompts/xbox.tres")
```

**C#**
```csharp
var xbox = new InputIconTheme();
xbox.SetJoyButtonIcon(JoyButton.A, GD.Load<Texture2D>("res://prompts/xbox/a.png"));
xbox.SetJoyAxisIcon(JoyAxis.LeftX, -1.0f, GD.Load<Texture2D>("res://prompts/xbox/left_stick_left.png"));
xbox.JoyButtonIcons = new Godot.Collections.Dictionary
{
    { "B", GD.Load<Texture2D>("res://prompts/xbox/b.png") },
    { "LeftStickPress", GD.Load<Texture2D>("res://prompts/xbox/ls.png") },
};
ResourceSaver.Save(xbox, "res://prompts/xbox.tres");
```

**C++ (GDExtension)**
```cpp
Ref<InputIconTheme> xbox;
xbox.instantiate();
ResourceLoader *loader = ResourceLoader::get_singleton();
xbox->set_joy_button_icon(JOY_BUTTON_A, loader->load("res://prompts/xbox/a.png"));
xbox->set_joy_axis_icon(JOY_AXIS_LEFT_X, -1.0, loader->load("res://prompts/xbox/left_stick_left.png"));
ResourceSaver::get_singleton()->save(xbox, "res://prompts/xbox.tres");
```

The `.tres` file stores the icons by name (`joy_button_icons = {"A": ..., "LeftStickPress": ...}`), so it stays readable.

## Register the themes in the project settings

**Project Settings > Input Devices > Icons** has one path per family (`input_devices/icons/keyboard_mouse`, `generic_gamepad`, `xbox`, `playstation`, `nintendo`). The themes load on first use, also in the editor. At runtime, `set_icon_theme()` replaces a set and `reset_icon_theme()` returns to the project setting.

Here only the Xbox family has its own theme; the other families use the built-in icons:

![Project Settings, Input Devices > Icons: one path field per family, Xbox theme to an InputIconTheme .tres](images/Input-Icons/ps-input-devices-icons.png)

**GDScript**
```gdscript
InputIconServer.set_icon_theme(InputIconServer.INPUT_ICON_FAMILY_PLAYSTATION, load("res://prompts/ps5.tres"))
InputIconServer.reset_icon_theme(InputIconServer.INPUT_ICON_FAMILY_PLAYSTATION)
```

**C#**
```csharp
InputIconServer.SetIconTheme(InputIconServer.InputIconFamily.Playstation, GD.Load<InputIconTheme>("res://prompts/ps5.tres"));
InputIconServer.ResetIconTheme(InputIconServer.InputIconFamily.Playstation);
```

**C++ (GDExtension)**
```cpp
InputIconServer *icons = InputIconServer::get_singleton();
icons->set_icon_theme(InputIconServer::INPUT_ICON_FAMILY_PLAYSTATION, ResourceLoader::get_singleton()->load("res://prompts/ps5.tres"));
icons->reset_icon_theme(InputIconServer::INPUT_ICON_FAMILY_PLAYSTATION);
```

## Editor

**Project Settings > Input Map** and the event dialog show the icon of `InputIconServer.get_icon()` when there is one and the editor's own icons otherwise. Custom icons are scaled to the editor icon size. Editing a theme in the Inspector updates the Input Map.

## Show the prompt of an action

Look up the icon of the action's first event, and again when `icon_theme_changed` fires (theme replaced, theme edited, gamepad family changed). With the rebinding of [InputActionRebinder](Class-InputActionRebinder), look up the icon again after a rebind.

**GDScript**
```gdscript
func _ready() -> void:
    InputIconServer.icon_theme_changed.connect(func(_family): _update_prompt())
    _update_prompt()

func _update_prompt() -> void:
    var events := InputMap.action_get_events("jump")
    $Prompt.texture = InputIconServer.get_icon(events[0]) if not events.is_empty() else null
```

**C#**
```csharp
public override void _Ready()
{
    InputIconServer.IconThemeChanged += family => UpdatePrompt();
    UpdatePrompt();
}

private void UpdatePrompt()
{
    var events = InputMap.ActionGetEvents("jump");
    GetNode<TextureRect>("Prompt").Texture = events.Count > 0 ? InputIconServer.GetIcon(events[0]) : null;
}
```

**C++ (GDExtension)**
```cpp
TypedArray<InputEvent> events = InputMap::get_singleton()->action_get_events("jump");
if (!events.is_empty()) {
    prompt->set_texture(InputIconServer::get_singleton()->get_icon(events[0]));
}
```

The text form works too: `InputIconServer.get_icon_for_text("Gamepad:A")`.

## Let the player choose the gamepad icons

`gamepad_family` forces one family for all gamepad events, for an option such as "Button prompts: Xbox / PlayStation / Nintendo". `INPUT_ICON_FAMILY_AUTO` (the default) detects the family per device.

**GDScript**
```gdscript
InputIconServer.gamepad_family = InputIconServer.INPUT_ICON_FAMILY_NINTENDO
```

**C#**
```csharp
InputIconServer.GamepadFamily = InputIconServer.InputIconFamily.Nintendo;
```

**C++ (GDExtension)**
```cpp
InputIconServer::get_singleton()->set_gamepad_family(InputIconServer::INPUT_ICON_FAMILY_NINTENDO);
```

`get_device_family(device)` returns the detected family of a connected gamepad, `get_family_for_joy_name(name)` the family of a name.

## Fallback icons

`fallback_key_icon`, `fallback_mouse_button_icon`, `fallback_joy_button_icon` and `fallback_joy_axis_icon` are used for values without an own icon, for example one generic key cap for all keys. The server tries all specific icons (family, then generic gamepad) before any fallback icon.

## Further

**Platforms.** All platforms, including the Web: the lookup is a hash map access, the themes and images load from the PCK. The gamepad family comes from the name the platform reports; on the Web it is the browser's `Gamepad.id`, which contains the vendor id. Unknown gamepads use `GENERIC_GAMEPAD`.

**Limits**

- No icon images are shipped; bring your own prompt pack.
- Modifiers are not part of the lookup: `Ctrl+S` shows the icon of `S`.
- Keys use their physical keycode (as in the text form), not the label of the current keyboard layout.
- No animated prompts and no `RichTextLabel` tag.
- Gamepad events for all devices (device `-1`, the default in the Input Map) use the family of the first connected gamepad.

Class reference: [InputIconTheme](Class-InputIconTheme), [InputIconServer](Class-InputIconServer), [InputActionRebinder](Class-InputActionRebinder). Rebinding keys: [Input Map Settings](Input-Map-Settings).

Issue: #198

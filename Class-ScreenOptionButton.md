# ScreenOptionButton

Inherits: `OptionButton`

A menu that lists the screens with their size and refresh rate. Guide: [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Descriptions](#descriptions)
<!-- /toc -->

## Properties

| Type | Name | Default |
|---|---|---|
| bool | `apply_to_settings` | `false` |
| int | `screen` | `-2` (`DisplayServer.SCREEN_PRIMARY`) |

## Methods

| Return | Method |
|---|---|
| void | `refresh()` |

## Signals

- `screen_selected(screen: int)`: the player selected an entry (after the settings were set, if `apply_to_settings`).

## Descriptions

- `apply_to_settings`: selecting sets `WindowSettingsServer.screen`; the button follows `screen_changed`.
- `screen`: `SCREEN_PRIMARY` or a screen index; a screen that is not connected stays listed.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/screen_option_button.h`.

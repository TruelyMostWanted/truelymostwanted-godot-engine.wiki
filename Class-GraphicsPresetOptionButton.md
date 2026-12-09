# GraphicsPresetOptionButton

Inherits: `OptionButton`

A menu that lists the graphics presets plus "Custom". Guide: [Device Option Buttons](Device-Option-Buttons).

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
| String | `preset` | `""` |

## Methods

| Return | Method |
|---|---|
| void | `refresh()` |

## Signals

- `preset_selected(preset: String)`: the player selected an entry (after the preset was applied, if `apply_to_settings`).

## Descriptions

- `apply_to_settings`: selecting calls `GraphicsPresetSettingsServer.apply_preset()` ("Custom" applies nothing); the button follows `preset_changed`.
- `preset`: the selected name; empty selects nothing; a preset that no longer exists stays listed.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/graphics_preset_option_button.h`.

# InputActionOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the actions of the InputMap. Guide: [Device Option Buttons](Device-Option-Buttons).

<!-- toc -->
**Contents**

1\. [Properties](#properties)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
4\. [Descriptions](#descriptions)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.1 | StringName | `action` | `&""` |
| 0.3.1 | bool | `show_builtin_actions` | `false` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | void | `refresh()` |

## Signals

- `action_selected(action: StringName)`: the player selected an entry.

## Descriptions

- `action`: the selected action; empty or unknown selects nothing.
- `show_builtin_actions` (getter `is_showing_builtin_actions()`): lists Godot's `ui_*` actions too.
- Entries show the `InputIconServer` icon of the first event of their action.
- The list follows the `changed` signal of both action layers and `InputMap.project_settings_loaded`, once per frame.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/input_action_option_button.h`. C#: `InputActionOptionButton`.

## Guides

- [Device Option Buttons](Device-Option-Buttons)

# WindowOptionButton

> [!IMPORTANT]
> **CREATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **LAST UPDATED IN:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#500](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/500) [!672](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/672) [!564](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/564)

Inherits: `OptionButton`

A menu that lists the windows of the running game. Guide: [Device Option Buttons](Device-Option-Buttons).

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
| 0.3.1 | — | — | — |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.1 | Window | `get_selected_window()` const |
| 0.3.1 | void | `refresh()` |

## Signals

- `window_selected(window: Window)`: the player selected an entry.

## Descriptions

- Entries: the root window, then every `Window` node in the tree (no popups), by title or node name.
- The list follows `SceneTree.node_added` and `node_removed` for windows, once per frame.
- `get_selected_window()`: the window of the selected entry, or `null`.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/window_option_button.h`. C#: `WindowOptionButton`.

## Guides

- [Device Option Buttons](Device-Option-Buttons)

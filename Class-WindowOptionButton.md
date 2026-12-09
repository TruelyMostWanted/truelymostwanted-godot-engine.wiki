# WindowOptionButton

Inherits: `OptionButton`

A menu that lists the windows of the running game. Guide: [Device Option Buttons](Device-Option-Buttons).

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
| — | — | — |

## Methods

| Return | Method |
|---|---|
| Window | `get_selected_window()` const |
| void | `refresh()` |

## Signals

- `window_selected(window: Window)`: the player selected an entry.

## Descriptions

- Entries: the root window, then every `Window` node in the tree (no popups), by title or node name.
- The list follows `SceneTree.node_added` and `node_removed` for windows, once per frame.
- `get_selected_window()`: the window of the selected entry, or `null`.
- `refresh()`: rebuilds the list; does nothing in the editor.

C++ header: `scene/gui/window_option_button.h`. C#: `WindowOptionButton`.

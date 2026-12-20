# CommandConsole

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

Inherits: Control

An in-app console with an input line, a log, history and completion, built on `CommandServer`. See [Commands](Commands) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Theme Properties](#theme-properties)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

- Type a command line, press Enter: the log shows the command, then the result or the error.
- Up and Down walk the history, Tab completes the word (names, subcommands, enum values, `{` placeholders), Escape closes.
- It holds a [CommandLine](Class-CommandLine) (input, history, completion) and a log, and shows the signal `output_added` of `CommandServer`.
- Starts closed when the project runs. Open it with `open()`, an input action or a three-finger tap.
- Available in debug builds. In release builds the control stays hidden unless the project setting `application/commands/console` is on (`CommandServer.is_console_available()`).
- Lines without the prefix (`/`) are chat text; the console ignores them (the game connects `CommandLine.text_submitted_plain` for chat).
- The `CommandLine` and the log are internal children, they do not show up in the scene tree.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `int` | `max_lines` | `500` | Most lines the log keeps; the oldest are dropped. |
| 0.3.0 | `StringName` | `open_action` | `&""` | Input action that opens and closes the console. Empty: no shortcut. |
| 0.3.0 | `bool` | `touch_open_enabled` | `true` | A short three-finger tap opens and closes the console. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `void` | `clear()` |
| 0.3.0 | `void` | `close()` |
| 0.3.0 | `bool` | `is_open() const` |
| 0.3.0 | `void` | `open()` |
| 0.3.0 | `CommandResult` | `submit(line: String)` |
| 0.3.0 | `void` | `toggle()` |

- `clear`: removes all lines from the log. The history of `CommandServer` stays.
- `close`: hides the console, emits `closed`, gives the focus back to the control that had it before `open()`.
- `is_open`: `true` while the console is open (visible in the tree).
- `open`: shows the console and focuses the input line, emits `opened`. Does nothing when the console is not available.
- `submit`: delegates to `CommandLine.submit()`: runs `line` as if it was typed (`CommandServer.run(line, true)`, so it enters the history) and returns the `CommandResult`; `ERR_UNAVAILABLE` (nothing runs) in the editor or when the console is not available.
- `toggle`: `close()` if visible, else `open()`.

## Signals

- `opened()`: the console was opened (by code, the shortcut, the tap or by showing the control).
- `closed()`: the console was closed.

## Theme Properties

Theme type `CommandConsole`.

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `Color` | `command_color` | `Color(0.55, 0.8, 1, 1)` | Lines that show an executed command. |
| 0.3.0 | `Color` | `error_color` | `Color(1, 0.47, 0.42, 1)` | Error lines. |
| 0.3.0 | `Color` | `font_color` | `Color(0.875, 0.875, 0.875, 1)` | Input line and normal log lines. |
| 0.3.0 | `Color` | `warning_color` | `Color(1, 0.87, 0.4, 1)` | Warning lines. |
| 0.3.0 | `int` | `separation` | `4` | Space between the log and the input line. |
| 0.3.0 | `Font` | `font` | default font | Font of log and input. |
| 0.3.0 | `int` | `font_size` | default size | Font size of log and input. |
| 0.3.0 | `StyleBox` | `panel` | flat, black 80 % | Background. |

## Example

```gdscript
var console := CommandConsole.new()
console.open_action = &"toggle_console"
console.set_anchors_and_offsets_preset(Control.PRESET_TOP_WIDE)
console.custom_minimum_size.y = 240
$CanvasLayer.add_child(console)
console.opened.connect(func(): get_tree().paused = true)
console.closed.connect(func(): get_tree().paused = false)
```

```csharp
var console = new CommandConsole();
console.OpenAction = "toggle_console";
console.SetAnchorsAndOffsetsPreset(Control.LayoutPreset.TopWide);
console.CustomMinimumSize = new Vector2(0, 240);
GetNode("CanvasLayer").AddChild(console);
console.Opened += () => GetTree().Paused = true;
console.Closed += () => GetTree().Paused = false;
```

```cpp
// GDExtension
CommandConsole *console = memnew(CommandConsole);
console->set_open_action("toggle_console");
console->set_custom_minimum_size(Size2(0, 240));
canvas_layer->add_child(console);
console->connect("opened", callable_mp(this, &Game::_on_console_opened));
```

Back to [Commands](Commands).

## Guides

- [Commands](Commands)

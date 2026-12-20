# CommandLine

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

Inherits: LineEdit

A line edit for chat and console input: lines with the command prefix run as commands, other lines are chat text. See [Commands](Commands) for the guide.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

- Enter submits the line and clears the field.
- A line that starts with `command_prefix` (default `/`) runs with `CommandServer.run(line, true)`; `executed` reports the `CommandResult`.
- Any other line emits `text_submitted_plain(text)`; nothing runs and nothing enters the history. Empty lines do nothing.
- Up and Down walk `CommandServer.history`. Down past the newest line restores what you typed.
- Tab completes the word being typed with `CommandServer.complete()`: command names, subcommands, enum values, `{` placeholders, and the domains after `/help`. One match is completed; with several, the common start is typed and `completions_listed` is emitted; each further Tab cycles through the candidates. Chat text is not completed.
- Works alone (a chat box, a debug menu) and inside a [CommandConsole](Class-CommandConsole).
- In the editor nothing runs. If `CommandServer` is missing, `submit()` returns a result with `ERR_UNAVAILABLE`.
- Theme: it uses the `LineEdit` items; the theme type `CommandLine` can override them.

## Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `String` | `command_prefix` | `"/"` | Text that marks a line as a command. Empty: every line is a command. |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | `CommandResult` | `submit(line: String)` |

- `submit`: clears the field and submits `line` like Enter. Returns the `CommandResult` of a command line, `null` for chat and empty lines.

## Signals

- `executed(result: CommandResult)`: a command line ran; check `result.ok`.
- `text_submitted_plain(text: String)`: a line without the prefix was submitted (chat).
- `completions_listed(candidates: PackedStringArray)`: Tab found several matches (a console prints them).

## Example

```gdscript
var line := CommandLine.new()
line.executed.connect(func(result: CommandResult): print(result.value))
line.text_submitted_plain.connect(func(text: String): chat.send(text))
add_child(line)
line.submit("/item add torch 20 {self}")
line.submit("hello everyone")
```

```csharp
var line = new CommandLine();
line.Executed += result => GD.Print(result.Value);
line.TextSubmittedPlain += text => chat.Send(text);
AddChild(line);
line.Submit("/item add torch 20 {self}");
line.Submit("hello everyone");
```

```cpp
// GDExtension
CommandLine *line = memnew(CommandLine);
line->connect("executed", callable_mp(this, &Game::_on_executed));
line->connect("text_submitted_plain", callable_mp(this, &Game::_on_chat));
add_child(line);
line->submit("/item add torch 20 {self}");
```

Back to [Commands](Commands).

## Guides

- [Commands](Commands)

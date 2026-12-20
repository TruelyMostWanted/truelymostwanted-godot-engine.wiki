# CheatCode

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#639](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/639)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A sequence of `CheatStep`s that runs a command line through the `CommandServer`.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

Press the `steps` in order (like `IDDQD`, or hold Ctrl and type `TRIBLADE2002`) and `CommandServer` runs `command_line` and emits `cheat_code_matched`. A wrong press or a pause longer than `step_time` starts over at step 0: a wrong press that is itself the first step counts as it, but there is no fallback to a shorter partial match (typing `AAAB` does not match `AAB`). Pressing only modifier keys never counts as a wrong press. Releasing the `hold` step starts over.

If the window loses focus, all holds and progress are dropped. A key pressed while a `LineEdit`, `TextEdit` or open `CommandConsole` has the input also starts every code over, but is not counted; releases of a hold are still seen.

Codes are edited in the Project Settings tab "Cheat Codes" (stored as `cheat_codes/<name>`) or registered from code with `CommandServer.add_cheat_code()`.

The command line follows the kind rules of `CommandServer.run()`: `KIND_API` commands always run, so a code can unlock the `KIND_CHEAT` commands with a game command like `/cheats enable`.

## Properties

| Version | Type | Name (GDScript / C#) | Default |
|---|---|---|---|
| 0.3.0 | `String` | `command_line` / `CommandLine` | `""` |
| 0.3.0 | `CheatStep` | `hold` / `Hold` | `null` |
| 0.3.0 | `String` | `name` / `Name` | `""` |
| 0.3.0 | `bool` | `once` / `Once` | `false` |
| 0.3.0 | `float` | `step_time` / `StepTime` | `1.0` |
| 0.3.0 | `CheatStep[]` | `steps` / `Steps` | `[]` |

- `command_line`: the line `CommandServer.run()` runs when the code matches, for example `/cheats enable`. Empty runs nothing; `cheat_code_matched` is emitted anyway.
- `hold`: an optional step that must stay pressed for the whole code, for example Ctrl or a shoulder button. Every kind it has must be pressed (Ctrl and L1); releasing one starts over. The modifiers of a hold key are ignored in the steps, so with Ctrl held the step `T` matches Ctrl+T.
- `name`: the name of the code. `CommandServer.add_cheat_code()` replaces a code with the same name. The project setting `cheat_codes/<name>` uses it as key. C++: `set_code_name()` / `get_code_name()`.
- `once`: if `true`, the code matches only once per run (until it is added again).
- `step_time`: the longest pause between two steps in seconds; a longer pause starts over. `0` waits forever.
- `steps`: the steps in order. Empty steps are skipped.

## Methods

| Version | Return | Method (GDScript / C#) |
|---|---|---|
| 0.3.0 | `void` | `fill_keys_from_name()` / `FillKeysFromName()` |

- `fill_keys_from_name()`: sets one step per character of `name` to the key of that character (letters, digits, space and ASCII punctuation; other characters are skipped). The other kinds of existing steps stay; steps beyond the length of the name are removed. The Project Settings tab does this when a code is added and with "Fill From Name".

## Example

GDScript:

```gdscript
var code := CheatCode.new()
code.name = "TRIBLADE2002"
code.fill_keys_from_name()
var hold := CheatStep.new()
var ctrl := InputEventKey.new()
ctrl.keycode = KEY_CTRL
hold.key = ctrl
code.hold = hold
code.command_line = "/cheats enable"
CommandServer.add_cheat_code(code)
```

C#:

```csharp
var code = new CheatCode();
code.Name = "TRIBLADE2002";
code.FillKeysFromName();
var hold = new CheatStep();
var ctrl = new InputEventKey();
ctrl.Keycode = Key.Ctrl;
hold.Key = ctrl;
code.Hold = hold;
code.CommandLine = "/cheats enable";
CommandServer.AddCheatCode(code);
```

C++ (GDExtension):

```cpp
Ref<CheatCode> code;
code.instantiate();
code->set_code_name("TRIBLADE2002");
code->fill_keys_from_name();
code->set_command_line("/cheats enable");
CommandServer::get_singleton()->add_cheat_code(code);
```

## Guides

- [Commands](Commands)
- [Commands](Commands#cheat-codes) (guide)
- See also: [Class-CheatStep](Class-CheatStep)
- See also: [Class-CommandServer](Class-CommandServer)

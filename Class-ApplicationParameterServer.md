# ApplicationParameterServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Knows every parameter that the game was started with, also those the engine used itself.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_parameter](#get_parameter)<br>
&emsp;4.2\. [get_parameters](#get_parameters)<br>
&emsp;4.3\. [get_value](#get_value)<br>
&emsp;4.4\. [get_values](#get_values)<br>
&emsp;4.5\. [has_parameter](#has_parameter)<br>
&emsp;4.6\. [to_arguments](#to_arguments)<br>
&emsp;4.7\. [to_command_line](#to_command_line)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why not two arrays or a dictionary?](#why-not-two-arrays-or-a-dictionary)<br>
&emsp;5.2\. [Does "has" mean that the engine knows it?](#does-has-mean-that-the-engine-knows-it)<br>
&emsp;5.3\. [Is `foo` a value in `--custom foo`?](#is-foo-a-value-in---custom-foo)<br>
&emsp;5.4\. [Why does the default decide the type?](#why-does-the-default-decide-the-type)<br>
&emsp;5.5\. [Why do the methods of `OS` stay?](#why-do-the-methods-of-os-stay)<br>
&emsp;5.6\. [Why can I not add a parameter?](#why-can-i-not-add-a-parameter)<br>
&emsp;5.7\. [Why `to_arguments()` and not `get_arguments()`?](#why-to_arguments-and-not-get_arguments)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps the parameters of this start, and lets you ask, filter and format them.
- **Does not:**
  - change, add or remove a parameter.
  - run commands typed into the game (that is [CommandServer](Class-CommandServer)).
  - report focus and background (that is [ApplicationServer](Class-ApplicationServer)).
  - start a program (that is `OS`).
- **Used by:** scripts and extensions.
- **Data model:** [#1557](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1557), `ApplicationParameterServer`

## Description

An engine singleton, ready in every script, in the first autoload and in an extension. In the editor, it knows the parameters of the editor itself.

The examples on this page use a game that was started like this:

```
godot --headless --max-fps 30 -- --level=2 --name "Red Fox" --hardcore
```

**GDScript**

**Names**

- With or without dashes: `level`, `-level` and `--level` ask for the same.
- Upper and lower case differ, as in the engine.
- The short and the long name of an engine parameter are the same: `v` and `verbose`.
- An empty name stands for words without a name, such as a file dropped on the game.

**Values**

- `--level=2` and `--level 2` both give `2`. Only the first `=` counts.
- The next word is the value if it does not start with a dash. Negative numbers are fine. To be sure, write `=`.
- The engine itself reads the form with a space. `--max-fps=30` is not used by it, so it is a parameter of the game.
- The only exception is `--streaming-assets-path=...` in debug builds: there the engine only reads the form with `=`.
- What the engine uses is never the value of another parameter. In `--custom foo.tscn` before `--`, the engine starts that scene.
- Given twice, the last value counts. `get_values()` returns all.
- `%20` arrives as a space, always.

**Good to know**

- The list is complete before the first script runs and never changes. Every thread can ask.
- Nothing here prints a value on its own. Still, do not pass passwords this way: other programs on the same computer can read the parameters of a game.
- Web: the parameters come from `args` of the page. Android: `--background_color`, `--debug_opengl`, `--disable_godot_splash`, `--edge_to_edge` and `--xr_mode_...` never reach the engine, so they are missing here. iOS: also `godot_cmdline` of the Info.plist. macOS: files opened with the app come last.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | [ApplicationParameter](Class-ApplicationParameter) | [get_parameter](#get_parameter)(name: `String`, kinds: `BitField[ParameterKind]` = 7) const |
| 0.4.0 | `Array[ApplicationParameter]` | [get_parameters](#get_parameters)(kinds: `BitField[ParameterKind]` = 7) const |
| 0.4.0 | `Variant` | [get_value](#get_value)(name: `String`, default_value: `Variant` = null, kinds: `BitField[ParameterKind]` = 7) const |
| 0.4.0 | `PackedStringArray` | [get_values](#get_values)(name: `String`, kinds: `BitField[ParameterKind]` = 7) const |
| 0.4.0 | `bool` | [has_parameter](#has_parameter)(name: `String`, kinds: `BitField[ParameterKind]` = 7) const |
| 0.4.0 | `PackedStringArray` | [to_arguments](#to_arguments)(kinds: `BitField[ParameterKind]` = 3) const |
| 0.4.0 | `String` | [to_command_line](#to_command_line)(kinds: `BitField[ParameterKind]` = 3, hidden_names: `PackedStringArray` = PackedStringArray()) const |

`kinds` is a filter of `ApplicationParameter.ParameterKind`: 7 is `KIND_ALL`, 3 is `KIND_GAME | KIND_ENGINE`. With 0, nothing matches.

## Method Descriptions

### get_parameter
[ApplicationParameter](Class-ApplicationParameter) **get_parameter**(name: `String`, kinds: `BitField[ParameterKind]` = 7) const

Returns the last parameter with this name. On invalid input: a name that was not passed gives `null`, without an error.

### get_parameters
`Array[ApplicationParameter]` **get_parameters**(kinds: `BitField[ParameterKind]` = 7) const

Returns all parameters in their order. The array is a copy, so sorting it changes nothing here.

On invalid input: a filter that matches nothing gives an empty array.

### get_value
`Variant` **get_value**(name: `String`, default_value: `Variant` = null, kinds: `BitField[ParameterKind]` = 7) const

Returns the value of the last parameter with this name. It has the type of `default_value`:

| Type of the default | Result |
|---|---|
| none, `String` | the text |
| `int`, `float` | the number |
| `bool` | `true` for `true`, `1` and a parameter without a value, `false` for `false` and `0` |

On invalid input:

- Not passed: `default_value`. Without a default, the empty text.
- Passed without a value, such as `--level`: the same. Only a `bool` gives `true`, so `--hardcore` is a switch.
- An empty value, such as `--level=`: the empty text for a `String`. A number or `bool` gives `default_value` and a warning.
- Another text that does not fit, such as `--level=abc` for a number: `default_value` and a warning. It names the parameter, not the value.
- A default of another type, such as `Vector2`: `default_value` and an error.

### get_values
`PackedStringArray` **get_values**(name: `String`, kinds: `BitField[ParameterKind]` = 7) const

Returns the values of all parameters with this name, in their order. Entries without a value are left out. `get_values("")` returns the words without a name.

On invalid input: a name that was not passed gives an empty array.

### has_parameter
`bool` **has_parameter**(name: `String`, kinds: `BitField[ParameterKind]` = 7) const

Returns `true` if the parameter was passed at this start, with or without a value. It does not say whether the engine knows such a parameter.

On invalid input: an unknown name gives `false`, without an error.

### to_arguments
`PackedStringArray` **to_arguments**(kinds: `BitField[ParameterKind]` = 3) const

Returns the parameters as a list for `OS.create_instance()` and `OS.set_restart_on_exit()`. The new game gets the same parameters. `--` is added where it is needed.

- A relative `--path` or `project.godot` becomes the full path, because the game already stands in that folder.
- The connection to the editor is left out. Otherwise the second game would also connect to the debugger and the Game tab.
- On invalid input: a filter that matches nothing gives an empty list.
- It contains all values, also secret ones.
- With `KIND_GAME` alone, the parameters of the engine are missing. If the list then starts with a scene file of the game, such as `save.tscn`, the engine starts that scene. Put `--` in front of such a list.
- On Windows, `OS.create_process()` and `OS.execute()` lose a `"`, an empty value and a `\` at the end. The two calls above keep them.

### to_command_line
`String` **to_command_line**(kinds: `BitField[ParameterKind]` = 3, hidden_names: `PackedStringArray` = PackedStringArray()) const

Returns the same list as one line of text, without the program. The quotes fit the current system: double ones for the command prompt of Windows, single ones for the shell of Linux, macOS and the others.

- The value of every parameter in `hidden_names` is shown as `***`. On invalid input: a name that was not passed is ignored.
- The password of `--remote-fs-password` is always hidden.
- To start a game, use `to_arguments()`. The line is for people.
- The command prompt of Windows replaces `%NAME%` in a line, also between quotes. No quotes can prevent that.

## Decisions

### Why not two arrays or a dictionary?

One list keeps the order, parameters given twice and files without a name. A filter gives each of the two arrays.

```gdscript
var own := ApplicationParameterServer.get_parameters(ApplicationParameter.KIND_GAME)
```

### Does "has" mean that the engine knows it?

No, it means that it was passed. Nobody knows all names that a game may use, so only this question always has a clear answer.

### Is `foo` a value in `--custom foo`?

Yes. Most people type it like this. If a file follows a switch, the form with `=` or another order makes it clear:

```
--hardcore save.dat    the value of hardcore is save.dat
save.dat --hardcore    a file, and a switch
```

### Why does the default decide the type?

`get_value("level", 1)` is one short call, and the result is a number. A typo of the player does not stop the game.

### Why do the methods of `OS` stay?

Existing projects split these lists themselves. They get the same texts as before.

### Why can I not add a parameter?

The list says how this game was started. For values that change, use a setting or an autoload.

### Why `to_arguments()` and not `get_arguments()`?

The list is turned into another form: arguments for a new start, or one line of text. `get_...` would sound like the stored list.

## Example

```gdscript
var level: int = ApplicationParameterServer.get_value("level", 1)            # 2
var player: String = ApplicationParameterServer.get_value("name", "Player")  # Red Fox
if ApplicationParameterServer.has_parameter("headless"):
	print("No window")
```

**C#**
```csharp
int level = (int)ApplicationParameterServer.GetValue(name: "level", defaultValue: 1);                        // 2
string player = (string)ApplicationParameterServer.GetValue(name: "name", defaultValue: "Player");           // Red Fox
if (ApplicationParameterServer.HasParameter(name: "headless"))
    GD.Print("No window");
```

## Guides

- [Application Parameters](Application-Parameters)

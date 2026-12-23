# ApplicationParameter

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

One parameter that the game was started with: its name, its value, and who uses it.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum ParameterKind](#enum-parameterkind)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [kind](#kind)<br>
&emsp;6.2\. [name](#name)<br>
&emsp;6.3\. [value](#value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [has_value](#has_value)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why a class and not a Dictionary?](#why-a-class-and-not-a-dictionary)<br>
&emsp;8.2\. [Why is there no property for the dashes?](#why-is-there-no-property-for-the-dashes)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds one start parameter, read only.
- **Does not:** search, convert or format (that is [ApplicationParameterServer](Class-ApplicationParameterServer)).
- **Used by:** scripts that go through all parameters, and the window "Run Instances" of the editor.
- **Data model:** [#1557](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1557), `ApplicationParameter`

## Description

You get it from `ApplicationParameterServer.get_parameter()` and `ApplicationParameterServer.get_parameters()`. Most scripts do not need it, because `ApplicationParameterServer.get_value()` is shorter.

- All properties are read only. An object that you create yourself is empty and belongs to no start.
- `print()` shows the name without the value, such as `<ApplicationParameter --token>`. A password does not land in a log by accident.
- It never changes, so every thread can read it.

**GDScript**

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `ParameterKind` | [kind](#kind) = `KIND_GAME` |
| 0.4.0 | `String` | [name](#name) = `""` |
| 0.4.0 | `String` | [value](#value) = `""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [has_value](#has_value)() const |

## Enumerations

### enum ParameterKind

A bit field: several kinds can be combined with `|`, for the filters of `ApplicationParameterServer`. In C#, it is a `[Flags]` enum.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `KIND_GAME` | 1 | The engine does not use it. Everything after `--` or `++`, and every unknown name before it. |
| 0.4.0 | `KIND_ENGINE` | 2 | The engine uses it, such as `--headless` or the scene file to start. |
| 0.4.0 | `KIND_EDITOR` | 4 | Connects the game to the editor that started it: `--remote-debug`, `--editor-pid`, `--wid`, `--embedded`. |
| 0.4.0 | `KIND_ALL` | 7 | All of them. |

## Property Descriptions

### kind
`ParameterKind` **kind** = `KIND_GAME`
- `ParameterKind get_kind()`

Who uses the parameter. A typo in the name of an engine parameter shows up here as `KIND_GAME`. Read only.

### name
`String` **name** = `""`
- `String get_name()`

The name without dashes, such as `level`. Engine parameters always have the long name: `-v` gives `verbose`. Empty for a word without a name, such as a file. Read only.

### value
`String` **value** = `""`
- `String get_value()`

The value as it was passed, always a text. `ApplicationParameterServer.get_value()` turns it into a number. Read only.

## Method Descriptions

### has_value
`bool` **has_value**() const

Returns `true` if a value was given. `--name=` has a value, the empty text. `--name` has none. There is no invalid input. An object that you created yourself returns `false`.

## Decisions

### Why a class and not a Dictionary?

The editor completes its names, and a script cannot change it.

### Why is there no property for the dashes?

Only a formatted line needs them, and `to_command_line()` writes it.

```gdscript
# Started with: -v --level=2
parameter.name  # "verbose", then "level"
```

## Example

```gdscript
for parameter: ApplicationParameter in ApplicationParameterServer.get_parameters():
	if parameter.kind == ApplicationParameter.KIND_GAME:
		print(parameter.name, " = ", parameter.value)
```

**C#**
```csharp
foreach (ApplicationParameter parameter in ApplicationParameterServer.GetParameters())
{
    if (parameter.Kind == ApplicationParameter.ParameterKind.Game)
        GD.Print($"{parameter.Name} = {parameter.Value}");
}
```

## Guides

- [Application Parameters](Application-Parameters)

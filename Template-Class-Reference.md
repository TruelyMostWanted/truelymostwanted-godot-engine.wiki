> Template for a class reference page. Copy it to a page named `Class-<ClassName>`, e.g. `Class-TTSServer`.
> The structure follows the class reference of the Godot docs, e.g. [ResourceLoader](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html),
> and matches `doc/classes/<ClassName>.xml`. Remove this note.

# ClassName

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

One sentence: what the class is for.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [something_done(value: `String`)](#something_donevalue-string)<br>
6\. [Enumerations](#enumerations)<br>
&emsp;6.1\. [enum Mode](#enum-mode)<br>
7\. [Constants](#constants)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [enabled](#enabled)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [do_something](#do_something)
<!-- /toc -->

## Description

What the class does, when to use it, how it relates to other classes. If it is a singleton: it is available as `ClassName` in GDScript,
as the static class `ClassName` in C# (instance type `ClassNameInstance`) and through `ClassName::get_singleton()` in GDExtension.

**GDScript**
```gdscript
ClassName.do_something("value")
```

**C#**
```csharp
ClassName.DoSomething(value: "value");
```

**C++ (GDExtension)**
```cpp
ClassName::get_singleton()->do_something("value");
```

## Tutorials

- [Guide: feature-name](feature-name)

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [enabled](#enabled) | `true` |

## Methods

| Return | Signature |
|---|---|
| `Error` | [do_something](#do_something)(value: `String`) |

## Signals

### something_done(value: `String`)

Emitted when …

## Enumerations

### enum Mode

| Constant | Value | Description |
|---|---|---|
| `MODE_DEFAULT` | `0` | … |

## Constants

| Constant | Value | Description |
|---|---|---|
| `MAX_ITEMS` | `64` | … |

## Property Descriptions

### enabled

`bool` **enabled** = `true`
- `void set_enabled(value: bool)`
- `bool is_enabled()`

What the property does.

## Method Descriptions

### do_something

`Error` **do_something**(value: `String`)

What the method does, what it returns, errors and platform notes (Web: …).

# CFG

**Inherits:** [TextDataFile](Class-TextDataFile)

A flat settings file for `.cfg`. `data` is a `Dictionary` of `String` keys to `Variant` values, written as `key=value` lines in Godot `Variant` syntax. Sections are not supported: use [INI](Class-INI) or [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) for them.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [erase_key](#erase_key)<br>
&emsp;5.2\. [get_keys](#get_keys)<br>
&emsp;5.3\. [get_value](#get_value)<br>
&emsp;5.4\. [has_key](#has_key)<br>
&emsp;5.5\. [set_value](#set_value)
<!-- /toc -->

## Description

`CFG` reads and writes a flat list of values. Each line is `key=value`. The value is written with the Godot `Variant` syntax, so `true`, `0.8`, `"text"`, `Vector2(1, 2)` and `[1, 2]` keep their type.

- Lines that start with `;` or `#` are comments. They are kept while `data` does not change.
- A `[section]` line is a parse error. The error message gives the line number.
- A parse error is read with `get_error_message()`, `get_error_line()` and `get_error_column()` of [TextFile](Class-TextFile).
- The `.cfg` extension is the only one of this class. See [Guide: Text Files](Text-Files).

**GDScript**
```gdscript
var cfg := CFG.new()
cfg.set_value("volume", 0.8)
cfg.set_value("fullscreen", true)
cfg.save("user://settings.cfg")
```

**C#**
```csharp
var cfg = new CFG();
cfg.SetValue("volume", 0.8);
cfg.SetValue("fullscreen", true);
cfg.Save("user://settings.cfg");
```

**C++ (GDExtension)**
```cpp
Ref<CFG> cfg;
cfg.instantiate();
cfg->set_value("volume", 0.8);
cfg->set_value("fullscreen", true);
cfg->save("user://settings.cfg");
```

## Tutorials

- [Guide: Text Files](Text-Files)

## Properties

The properties of [TextDataFile](Class-TextDataFile) are inherited, among them `data`.

## Methods

| Return | Signature |
|---|---|
| `void` | [set_value](#set_value)(key: `String`, value: `Variant`) |
| `Variant` | [get_value](#get_value)(key: `String`, default: `Variant` = `null`) const |
| `bool` | [has_key](#has_key)(key: `String`) const |
| `PackedStringArray` | [get_keys](#get_keys)() const |
| `void` | [erase_key](#erase_key)(key: `String`) |

## Method Descriptions

### erase_key
`void` **erase_key**(key: `String`)

Removes `key` and its value. Does nothing if the key does not exist.

### get_keys
`PackedStringArray` **get_keys**() const

Returns all keys, in the order of the file.

### get_value
`Variant` **get_value**(key: `String`, default: `Variant` = `null`) const

Returns the value of `key`, or `default` if the key does not exist.

### has_key
`bool` **has_key**(key: `String`) const

Returns `true` if `key` exists.

### set_value
`void` **set_value**(key: `String`, value: `Variant`)

Sets `key` to `value`. A new key is added at the end of the file.

**GDScript**
```gdscript
var cfg := CFG.new()
cfg.set_value("volume", 0.8)
print(cfg.get_value("volume", 1.0))
```

**C#**
```csharp
var cfg = new CFG();
cfg.SetValue("volume", 0.8);
GD.Print(cfg.GetValue("volume", 1.0));
```

**C++ (GDExtension)**
```cpp
Ref<CFG> cfg;
cfg.instantiate();
cfg->set_value("volume", 0.8);
UtilityFunctions::print(cfg->get_value("volume", 1.0));
```

# KeyBindingList

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Settings resource of [KeyBindingSettingsServer](Class-KeyBindingSettingsServer): the key bindings of all actions.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [bindings](#bindings)
<!-- /toc -->

## Description

The data of the settings domain `"key_bindings"`: one [KeyBinding](Class-KeyBinding) per bound slot of every action, grouped by action. It holds nothing but the list, so [KeyBindingSettingsServer](Class-KeyBindingSettingsServer) can store it as CSV with one row per event. [KeyBindingSettingsServer](Class-KeyBindingSettingsServer) keeps three copies of it (defaults, applied and pending values, see `SettingsServer.get_settings()`); use the methods of [KeyBindingSettingsServer](Class-KeyBindingSettingsServer) to change the bindings.

## Tutorials

- [Guide: Key-Bindings](Key-Bindings)
- [Guide: Settings-Servers](Settings-Servers)

## Properties

| Type | Name | Default |
|---|---|---|
| `KeyBinding[]` | [bindings](#bindings) | `[]` |

## Methods

None besides the property accessors.

## Property Descriptions

### bindings
`KeyBinding[]` **bindings** = `[]`
- `void set_bindings(value: KeyBinding[])`
- `KeyBinding[] get_bindings()`

The rows, one per slot. An action without any binding has one empty row that carries its `KeyBinding.deadzone`.

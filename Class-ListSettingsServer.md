# ListSettingsServer

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A [SettingsServer](Class-SettingsServer) whose settings are a list of entries, such as audio buses, input map actions or voices.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [_get_entry_key](#_get_entry_key)<br>
&emsp;4.2\. [_get_list_property](#_get_list_property)<br>
&emsp;4.3\. [_validate_entry_value](#_validate_entry_value)<br>
&emsp;4.4\. [add_entry](#add_entry)<br>
&emsp;4.5\. [clear_entries](#clear_entries)<br>
&emsp;4.6\. [find_entry](#find_entry)<br>
&emsp;4.7\. [get_entries](#get_entries)<br>
&emsp;4.8\. [get_entry](#get_entry)<br>
&emsp;4.9\. [get_entry_count](#get_entry_count)<br>
&emsp;4.10\. [get_entry_key](#get_entry_key)<br>
&emsp;4.11\. [get_entry_value](#get_entry_value)<br>
&emsp;4.12\. [get_list_property](#get_list_property)<br>
&emsp;4.13\. [move_entry](#move_entry)<br>
&emsp;4.14\. [remove_entry](#remove_entry)<br>
&emsp;4.15\. [set_entry_value](#set_entry_value)
<!-- /toc -->

## Description

A `ListSettingsServer` is a [SettingsServer](Class-SettingsServer) whose settings resource holds a list of entry resources in one typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property, for example the buses of an audio layout or the personas of a game. The entries are found by their index or by the value of a key property (see `_get_entry_key()`).

Every change of the list or of an entry emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) for the list property and, in `SettingsServer.APPLY_MODE_IMMEDIATE`, applies the settings. The list property is the name that [`SettingsServer.get_dirty_setting_names()`](Class-SettingsServer#get_dirty_setting_names) and [`SettingsServer.applied`](Class-SettingsServer#applied) report.

A list domain can be stored as CSV (`ProjectSettings.settings/general/default_format`, or the format of the domain group `settings/<domain>/`, set to `ResourceTextSerializer.FORMAT_CSV`) if its settings resource has exactly one typed array of resources with simple properties (see [`ResourceTextSerializer.can_serialize()`](Class-ResourceTextSerializer#can_serialize) with `ResourceTextSerializer.FORMAT_CSV`). The file then has one row per entry. If the domain does not fit, INI is used and a warning is printed once.

**GDScript**
```gdscript
# voices_settings.gd, listed in settings/startup/custom_servers.
extends ListSettingsServer

func _get_domain() -> StringName:
	return &"voices"

func _get_entry_key() -> StringName:
	return &"voice_name"

func _create_settings() -> Resource:
	return VoiceList.new() # A Resource with "@export var entries: Array[VoiceEntry]".

# Anywhere in the game:
func add_voice():
	var voices = SettingsServerManager.get_server(&"voices")
	var entry = VoiceEntry.new()
	entry.voice_name = "guard"
	voices.add_entry(entry)

	var index = voices.find_entry("guard")
	voices.set_entry_value(index, "pitch", 0.8)
```

**C#**
```csharp
// VoicesSettings.cs, listed in settings/startup/custom_servers.
public partial class VoicesSettings : ListSettingsServer
{
    public override StringName _GetDomain() => "voices";

    public override StringName _GetEntryKey() => "voice_name";

    public override Resource _CreateSettings() => new VoiceList();
}

// Anywhere in the game:
var voices = (ListSettingsServer)SettingsServerManager.GetServer("voices");
var entry = new VoiceEntry { VoiceName = "guard" };
voices.AddEntry(entry);

int index = voices.FindEntry("guard");
voices.SetEntryValue(index, "pitch", 0.8f);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/list_settings_server.hpp>
#include <godot_cpp/classes/settings_server_manager.hpp>

using namespace godot;

class VoicesSettings : public ListSettingsServer {
	GDCLASS(VoicesSettings, ListSettingsServer)

protected:
	static void _bind_methods() {}

public:
	StringName _get_domain() const override { return "voices"; }
	StringName _get_entry_key() const override { return "voice_name"; }

	Ref<Resource> _create_settings() const override {
		Ref<VoiceList> list; // A Resource class with one typed Array of VoiceEntry.
		list.instantiate();
		return list;
	}
};

// After GDREGISTER_CLASS(VoicesSettings) and register_server():
Ref<VoiceEntry> entry;
entry.instantiate();
entry->set_voice_name("guard");
voices->add_entry(entry);
voices->set_entry_value(voices->find_entry("guard"), "pitch", 0.8);
```

## Tutorials

- [Guide: Settings-Servers](Settings-Servers)

## Methods

| Return | Signature |
|---|---|
| `StringName` | [_get_entry_key](#_get_entry_key)() virtual const |
| `StringName` | [_get_list_property](#_get_list_property)() virtual const |
| `Variant` | [_validate_entry_value](#_validate_entry_value)(index: `int`, name: `StringName`, value: `Variant`) virtual const |
| `void` | [add_entry](#add_entry)(entry: `Resource`, at_index: `int` = `-1`) |
| `void` | [clear_entries](#clear_entries)() |
| `int` | [find_entry](#find_entry)(key: `Variant`) const |
| `Resource[]` | [get_entries](#get_entries)() const |
| `Resource` | [get_entry](#get_entry)(index: `int`) const |
| `int` | [get_entry_count](#get_entry_count)() const |
| `StringName` | [get_entry_key](#get_entry_key)() const |
| `Variant` | [get_entry_value](#get_entry_value)(index: `int`, name: `StringName`) const |
| `StringName` | [get_list_property](#get_list_property)() const |
| `void` | [move_entry](#move_entry)(from: `int`, to: `int`) |
| `void` | [remove_entry](#remove_entry)(index: `int`) |
| `void` | [set_entry_value](#set_entry_value)(index: `int`, name: `StringName`, value: `Variant`) |

## Method Descriptions

### _get_entry_key
`StringName` **_get_entry_key**() virtual const

Returns the name of the property of an entry that identifies it in `find_entry()`, for example `&"bus_name"`. The default is an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html): entries can only be found by index.

### _get_list_property
`StringName` **_get_list_property**() virtual const

Returns the name of the [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource that holds the entries. If it returns an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) (the default), the first [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource is used.

### _validate_entry_value
`Variant` **_validate_entry_value**(index: `int`, name: `StringName`, value: `Variant`) virtual const

Returns the valid form of `value` for the property `name` of the entry at `index`, like [`SettingsServer._validate_value()`](Class-SettingsServer#_validate_value) does for single values. Called by `set_entry_value()` and for every entry value read by [`SettingsServer.load()`](Class-SettingsServer#load), after `value` was checked against the range and enum hints of the entry's property. The default returns `value` unchanged.

### add_entry
`void` **add_entry**(entry: `Resource`, at_index: `int` = `-1`)

Inserts `entry` at `at_index`. If `at_index` is negative or not smaller than the size of the list, the entry is added to the end. Reports an error if `entry` is `null`. The `float` values of `entry` are snapped to three decimals first (see [`SettingsServer.snap_float()`](Class-SettingsServer#snap_float)). Emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changed).

### clear_entries
`void` **clear_entries**()

Removes all entries. Does nothing if the list is empty.

### find_entry
`int` **find_entry**(key: `Variant`) const

Returns the index of the first entry whose key property (see `get_entry_key()`) is equal to `key`, or `-1` if there is none. Reports an error and returns `-1` if the domain has no entry key.

### get_entries
`Resource[]` **get_entries**() const

Returns a copy of the list of entries. Changing the returned array does not change the settings; the entries in it are the same objects as in the settings.

### get_entry
`Resource` **get_entry**(index: `int`) const

Returns the entry at `index`. Reports an error and returns `null` if `index` is out of range. Changes to the returned entry are not noticed by the server; use `set_entry_value()` instead.

### get_entry_count
`int` **get_entry_count**() const

Returns the number of entries in the pending list.

### get_entry_key
`StringName` **get_entry_key**() const

Returns the name of the property that identifies an entry, from `_get_entry_key()`. Empty by default.

### get_entry_value
`Variant` **get_entry_value**(index: `int`, name: `StringName`) const

Returns the value of the property `name` of the entry at `index`. A `float` is returned snapped to the step of its range hint (`0.2`, not `0.20000000298023224` for a 32-bit member). Reports an error and returns `null` if `index` is out of range.

### get_list_property
`StringName` **get_list_property**() const

Returns the name of the [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource that holds the entries, from `_get_list_property()`. By default this is the first [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource.

### move_entry
`void` **move_entry**(from: `int`, to: `int`)

Moves the entry at index `from` to index `to`. Reports an error if an index is out of range. Does nothing if both are equal.

### remove_entry
`void` **remove_entry**(index: `int`)

Removes the entry at `index`. Reports an error if `index` is out of range.

### set_entry_value
`void` **set_entry_value**(index: `int`, name: `StringName`, value: `Variant`)

Sets the property `name` of the entry at `index`. The value is validated like a single value: a `float` is snapped to the step of its range hint or to `0.001` (see [`SettingsServer.snap_float()`](Class-SettingsServer#snap_float)), a number is clamped to the range hint of the entry's property (`PROPERTY_HINT_RANGE`), a value that is not one of its enum values (`PROPERTY_HINT_ENUM`) is rejected with an error and the current value is kept, then `_validate_entry_value()` is called and a `float` it returns is snapped again. Does nothing if the valid value does not change. Reports an error if `index` is out of range or the entry has no such property. Emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changed) for the list property.

Entry values in a hand-edited settings file are validated the same way when it is loaded.

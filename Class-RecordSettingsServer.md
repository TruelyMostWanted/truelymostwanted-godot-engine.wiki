# RecordSettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#499](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/499) [!635](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/635)

**Inherits:** [SettingsServer](Class-SettingsServer) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A [SettingsServer](Class-SettingsServer) whose settings are a list of records, such as audio buses, input map actions or voices.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [_get_record_key](#_get_record_key)<br>
&emsp;3.2\. [_get_records_property](#_get_records_property)<br>
&emsp;3.3\. [_validate_record_value](#_validate_record_value)<br>
&emsp;3.4\. [add_record](#add_record)<br>
&emsp;3.5\. [clear_records](#clear_records)<br>
&emsp;3.6\. [find_record](#find_record)<br>
&emsp;3.7\. [get_records](#get_records)<br>
&emsp;3.8\. [get_record](#get_record)<br>
&emsp;3.9\. [get_record_count](#get_record_count)<br>
&emsp;3.10\. [get_record_key](#get_record_key)<br>
&emsp;3.11\. [get_record_value](#get_record_value)<br>
&emsp;3.12\. [get_records_property](#get_records_property)<br>
&emsp;3.13\. [move_record](#move_record)<br>
&emsp;3.14\. [remove_record](#remove_record)<br>
&emsp;3.15\. [set_record_value](#set_record_value)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


A `RecordSettingsServer` is a [SettingsServer](Class-SettingsServer) whose settings resource holds a list of record resources in one typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property, for example the buses of an audio layout or the personas of a game. The records are found by their index or by the value of a key property (see `_get_record_key()`).

Every change of the list or of a record emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) for the list property and, in `SettingsServer.APPLY_MODE_IMMEDIATE`, applies the settings. The list property is the name that [`SettingsServer.get_dirty_setting_names()`](Class-SettingsServer#get_dirty_setting_names) and [`SettingsServer.applied`](Class-SettingsServer#appliednames-packedstringarray) report.

A list domain can be stored as CSV (`ProjectSettings.settings/general/default_format`, or the format of the domain group `settings/<domain>/`, set to `ResourceTextSerializer.FORMAT_CSV`) if its settings resource has exactly one typed array of resources with simple properties (see `ResourceTextSerializer.can_serialize()` with `ResourceTextSerializer.FORMAT_CSV`). The file then has one row per record. If the domain does not fit, INI is used and a warning is printed once.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/list_settings_server.hpp>
#include <godot_cpp/classes/settings_server_manager.hpp>

using namespace godot;

class VoicesSettings : public RecordSettingsServer {
	GDCLASS(VoicesSettings, RecordSettingsServer)

protected:
	static void _bind_methods() {}

public:
	StringName _get_domain() const override { return "voices"; }
	StringName _get_record_key() const override { return "voice_name"; }

	Ref<Resource> _create_settings() const override {
		Ref<VoiceList> list; // A Resource class with one typed Array of VoiceRecord.
		list.instantiate();
		return list;
	}
};

// After GDREGISTER_CLASS(VoicesSettings) and register_server():
Ref<VoiceRecord> record;
record.instantiate();
record->set_voice_name("guard");
voices->add_record(record);
voices->set_record_value(voices->find_record("guard"), "pitch", 0.8);
```

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `StringName` | [_get_record_key](#_get_record_key)() virtual const |
| 0.3.0 | `StringName` | [_get_records_property](#_get_records_property)() virtual const |
| 0.3.0 | `Variant` | [_validate_record_value](#_validate_record_value)(index: `int`, name: `StringName`, value: `Variant`) virtual const |
| 0.3.0 | `void` | [add_record](#add_record)(record: `Resource`, at_index: `int` = `-1`) |
| 0.3.0 | `void` | [clear_records](#clear_records)() |
| 0.3.0 | `int` | [find_record](#find_record)(key: `Variant`) const |
| 0.3.0 | `Resource[]` | [get_records](#get_records)() const |
| 0.3.0 | `Resource` | [get_record](#get_record)(index: `int`) const |
| 0.3.0 | `int` | [get_record_count](#get_record_count)() const |
| 0.3.0 | `StringName` | [get_record_key](#get_record_key)() const |
| 0.3.0 | `Variant` | [get_record_value](#get_record_value)(index: `int`, name: `StringName`) const |
| 0.3.0 | `StringName` | [get_records_property](#get_records_property)() const |
| 0.3.0 | `void` | [move_record](#move_record)(from: `int`, to: `int`) |
| 0.3.0 | `void` | [remove_record](#remove_record)(index: `int`) |
| 0.3.0 | `void` | [set_record_value](#set_record_value)(index: `int`, name: `StringName`, value: `Variant`) |

## Method Descriptions


### _get_record_key
`StringName` **_get_record_key**() virtual const

Returns the name of the property of a record that identifies it in `find_record()`, for example `&"bus_name"`. The default is an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html): records can only be found by index.

### _get_records_property
`StringName` **_get_records_property**() virtual const

Returns the name of the [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource that holds the records. If it returns an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) (the default), the first [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource is used.

### _validate_record_value
`Variant` **_validate_record_value**(index: `int`, name: `StringName`, value: `Variant`) virtual const

Returns the valid form of `value` for the property `name` of the record at `index`, like [`SettingsServer._validate_value()`](Class-SettingsServer#_validate_value) does for single values. Called by `set_record_value()` and for every record value read by [`SettingsServer.load()`](Class-SettingsServer#load), after `value` was checked against the range and enum hints of the record's property. The default returns `value` unchanged.

### add_record
`void` **add_record**(record: `Resource`, at_index: `int` = `-1`)

Inserts `record` at `at_index`. If `at_index` is negative or not smaller than the size of the list, the record is added to the end. Reports an error if `record` is `null`. The `float` values of `record` are snapped to three decimals first (see [`SettingsServer.snap_float()`](Class-SettingsServer#snap_float)). Emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant).

### clear_records
`void` **clear_records**()

Removes all records. Does nothing if the list is empty.

### find_record
`int` **find_record**(key: `Variant`) const

Returns the index of the first record whose key property (see `get_record_key()`) is equal to `key`, or `-1` if there is none. Reports an error and returns `-1` if the domain has no record key.

### get_records
`Resource[]` **get_records**() const

Returns a copy of the list of records. Changing the returned array does not change the settings; the records in it are the same objects as in the settings.

### get_record
`Resource` **get_record**(index: `int`) const

Returns the record at `index`. Reports an error and returns `null` if `index` is out of range. Changes to the returned record are not noticed by the server; use `set_record_value()` instead.

### get_record_count
`int` **get_record_count**() const

Returns the number of records in the pending list.

### get_record_key
`StringName` **get_record_key**() const

Returns the name of the property that identifies a record, from `_get_record_key()`. Empty by default.

### get_record_value
`Variant` **get_record_value**(index: `int`, name: `StringName`) const

Returns the value of the property `name` of the record at `index`. A `float` is returned snapped to the step of its range hint (`0.2`, not `0.20000000298023224` for a 32-bit member). Reports an error and returns `null` if `index` is out of range.

### get_records_property
`StringName` **get_records_property**() const

Returns the name of the [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource that holds the records, from `_get_records_property()`. By default this is the first [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) property of the settings resource.

### move_record
`void` **move_record**(from: `int`, to: `int`)

Moves the record at index `from` to index `to`. Reports an error if an index is out of range. Does nothing if both are equal.

### remove_record
`void` **remove_record**(index: `int`)

Removes the record at `index`. Reports an error if `index` is out of range.

### set_record_value
`void` **set_record_value**(index: `int`, name: `StringName`, value: `Variant`)

Sets the property `name` of the record at `index`. The value is validated like a single value: a `float` is snapped to the step of its range hint or to `0.001` (see [`SettingsServer.snap_float()`](Class-SettingsServer#snap_float)), a number is clamped to the range hint of the record's property (`PROPERTY_HINT_RANGE`), a value that is not one of its enum values (`PROPERTY_HINT_ENUM`) is rejected with an error and the current value is kept, then `_validate_record_value()` is called and a `float` it returns is snapped again. Does nothing if the valid value does not change. Reports an error if `index` is out of range or the record has no such property. Emits [`SettingsServer.value_changed`](Class-SettingsServer#value_changedname-stringname-value-variant) for the list property.

Record values in a hand-edited settings file are validated the same way when it is loaded.

## Example

**GDScript**
```gdscript
# voices_settings.gd, listed in settings/general/custom_servers.
extends RecordSettingsServer

func _get_domain() -> StringName:
	return &"voices"

func _get_record_key() -> StringName:
	return &"voice_name"

func _create_settings() -> Resource:
	return VoiceList.new() # A Resource with "@export var records: Array[VoiceRecord]".

# Anywhere in the game:
func add_voice():
	var voices = SettingsServerManager.get_server(&"voices")
	var record = VoiceRecord.new()
	record.voice_name = "guard"
	voices.add_record(record)

	var index = voices.find_record("guard")
	voices.set_record_value(index, "pitch", 0.8)
```

**C#**
```csharp
// VoicesSettings.cs, listed in settings/general/custom_servers.
public partial class VoicesSettings : RecordSettingsServer
{
    public override StringName _GetDomain() => "voices";

    public override StringName GetRecordKey() => "voice_name";

    public override Resource _CreateSettings() => new VoiceList();
}

// Anywhere in the game:
var voices = (RecordSettingsServer)SettingsServerManager.GetServer("voices");
var record = new VoiceRecord { VoiceName = "guard" };
voices.AddRecord(record);

int index = voices.FindRecord("guard");
voices.SetRecordValue(index, "pitch", 0.8f);
```

## Guides

- [Guide: Settings-Servers](Settings-Servers)
- [Audio Bus Settings](Audio-Bus-Settings)
- [Input Map Settings](Input-Map-Settings)
- [TTS Persona Settings](TTS-Persona-Settings)

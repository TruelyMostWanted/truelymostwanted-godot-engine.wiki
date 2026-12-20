# PCKBuildPlan

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#86](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/86)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of [`PCKPackageExporter.plan_description()`](Class-PCKPackageExporter#plan_description).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [errors](#errors)<br>
&emsp;3.2\. [export_sources](#export_sources)<br>
&emsp;3.3\. [raw_files](#raw_files)<br>
&emsp;3.4\. [removals](#removals)<br>
&emsp;3.5\. [skipped](#skipped)<br>
&emsp;3.6\. [valid](#valid)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

A `PCKBuildPlan` is returned by [`PCKPackageExporter.plan_description()`](Class-PCKPackageExporter#plan_description). It tells how [PCKPackageExporter](Class-PCKPackageExporter) builds the entries of one [PCKPackage](Class-PCKPackage) description, without building anything: which `res://` sources go through the export pipeline, which files are copied as they are, which paths are written as removals, which `.import`, `.remap` and `.uid` entries are skipped, and which entries can't be built. It is read-only after creation.

**C++ (GDExtension)**
```cpp
Ref<PCKBuildPlan> plan = PCKPackageExporter::plan_description(description);
if (!plan->is_valid()) {
	for (const String &message : plan->get_errors()) {
		UtilityFunctions::push_error(message);
	}
}
```

**Note:** This class is only available in editor builds.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `PackedStringArray` | [errors](#errors) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [export_sources](#export_sources) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [raw_files](#raw_files) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [removals](#removals) | `PackedStringArray()` |
| 0.1.0 | `PackedStringArray` | [skipped](#skipped) | `PackedStringArray()` |
| 0.1.0 | `bool` | [valid](#valid) | `true` |

## Property Descriptions

### errors
`PackedStringArray` **errors** = `PackedStringArray()`
- `PackedStringArray get_errors()`

One message per entry that can't be built: a delta patch, a `res://` source whose target is not its source path, or a `.import`, `.remap` or `.uid` entry listed without its source. For a null description, one message that says so. Nothing is built while this array is not empty.

### export_sources
`PackedStringArray` **export_sources** = `PackedStringArray()`
- `PackedStringArray get_export_sources()`

The `res://` sources that go through the export pipeline of the preset, in exported form for its platform. The target path of each is its source path without `res://`.

### raw_files
`PackedStringArray` **raw_files** = `PackedStringArray()`
- `PackedStringArray get_raw_files()`

The pack paths of the entries copied as they are: entries with data in memory, with a source outside `res://`, and entries read from [`PCKPackage.base_pack`](Class-PCKPackage#base_pack).

### removals
`PackedStringArray` **removals** = `PackedStringArray()`
- `PackedStringArray get_removals()`

The pack paths written as removal entries.

### skipped
`PackedStringArray` **skipped** = `PackedStringArray()`
- `PackedStringArray get_skipped()`

The pack paths of `.import`, `.remap` and `.uid` entries that are not written from the description, because the export writes them for their source in `export_sources`.

### valid
`bool` **valid** = `true`
- `bool is_valid()`

`true` if `errors` is empty, so the description can be built.

## Example

**GDScript**
```gdscript
var plan := PCKPackageExporter.plan_description(description)
if not plan.valid:
	for message in plan.errors:
		push_error(message)
```

**C#**
```csharp
PckBuildPlan plan = PckPackageExporter.PlanDescription(description);
if (!plan.Valid)
{
	foreach (string message in plan.Errors)
	{
		GD.PushError(message);
	}
}
```

## Guides

- [Guide: PCK Packages, Build a pack with the export pipeline](PCK-Packages#build-a-dlc-pack-with-imported-resources)

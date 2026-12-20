# ResourceLocalizationCatalog

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341)

**Inherits:** [LocalizationCatalog](Class-LocalizationCatalog) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A catalog of localized resource paths.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [channel](#channel)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_translation_remaps](#add_translation_remaps)<br>
&emsp;5.2\. [get_expected_type](#get_expected_type)<br>
&emsp;5.3\. [get_localized_path](#get_localized_path)<br>
&emsp;5.4\. [set_expected_type](#set_expected_type)<br>
&emsp;5.5\. [set_localized_path](#set_localized_path)<br>
&emsp;5.6\. [to_translation_remaps](#to_translation_remaps)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

A `ResourceLocalizationCatalog` maps the path of a resource (the key) to its localized path per locale, for example `res://voice/intro.ogg` to `res://voice/de/intro.ogg` in `"de"`. Each key can name the resource type it expects. See [LocalizationCatalog](Class-LocalizationCatalog) for the file formats; in CSV the expected type is the `?type` column, in the other formats the `_type` field.

It holds the same data as the project setting `internationalization/locale/translation_remaps`; `add_translation_remaps()` and `to_translation_remaps()` convert between both.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.0 | `StringName` | [channel](#channel) | `&""` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [add_translation_remaps](#add_translation_remaps)(remaps: `Dictionary`) |
| 0.2.0 | `StringName` | [get_expected_type](#get_expected_type)(key: `StringName`) const |
| 0.2.0 | `String` | [get_localized_path](#get_localized_path)(key: `StringName`, locale: `String`) const |
| 0.2.0 | `void` | [set_expected_type](#set_expected_type)(key: `StringName`, type: `StringName`) |
| 0.2.0 | `void` | [set_localized_path](#set_localized_path)(key: `StringName`, locale: `String`, path: `String`) |
| 0.2.0 | `Dictionary` | [to_translation_remaps](#to_translation_remaps)() |

## Property Descriptions

### channel
`StringName` **channel** = `&""`
- `void set_channel(value: StringName)`
- `StringName get_channel()`

## Method Descriptions

### add_translation_remaps
`void` **add_translation_remaps**(remaps: `Dictionary`)

Adds the entries of `remaps`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) in the form of the project setting `internationalization/locale/translation_remaps`: each key is a resource path, each value a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) of `"localized_path:locale"`. No file is opened: the expected type of each key comes from its file when it is requested (see `get_expected_type()`).

### get_expected_type
`StringName` **get_expected_type**(key: `StringName`) const

Returns the resource type expected for `key`: the type set with `set_expected_type()`, else the resource type of the file `key` (resolved on each call, not stored). Returns an empty [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) if the key is unknown or neither is available.

### get_localized_path
`String` **get_localized_path**(key: `StringName`, locale: `String`) const

Returns the path of `key` in `locale`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if the resource is not localized for that locale.

### set_expected_type
`void` **set_expected_type**(key: `StringName`, type: `StringName`)

Sets the resource type expected for `key` (a class name such as `"Texture2D"`). Adds the key if needed.

### set_localized_path
`void` **set_localized_path**(key: `StringName`, locale: `String`, path: `String`)

Sets the path of `key` in `locale`. Adds the key and the locale if needed. An empty `path` removes the localization for that locale.

### to_translation_remaps
`Dictionary` **to_translation_remaps**()

Returns the catalog as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) in the form of the project setting `internationalization/locale/translation_remaps`. Keys without a localized path are left out. Loads all locales.

## Example

**GDScript**
```gdscript
var catalog = ResourceLocalizationCatalog.new()
catalog.set_localized_path("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg")
catalog.set_expected_type("res://voice/intro.ogg", &"AudioStream")
print(catalog.to_translation_remaps()) # { "res://voice/intro.ogg": ["res://voice/de/intro.ogg:de"] }
```

**C#**
```csharp
var catalog = new ResourceLocalizationCatalog();
catalog.SetLocalizedPath("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg");
catalog.SetExpectedType("res://voice/intro.ogg", "AudioStream");
GD.Print(catalog.ToTranslationRemaps());
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource_localization_catalog.hpp>

Ref<ResourceLocalizationCatalog> catalog;
catalog.instantiate();
catalog->set_localized_path("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg");
catalog->set_expected_type("res://voice/intro.ogg", "AudioStream");
UtilityFunctions::print(catalog->to_translation_remaps());
```

## Guides

- [Guide: Localization catalogs](Localization-Catalogs)
- [Editing Catalogs](Localization-Editor)
- [Localization](Localization)

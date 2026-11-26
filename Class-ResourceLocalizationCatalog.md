# ResourceLocalizationCatalog

**Inherits:** [LocalizationCatalog](Class-LocalizationCatalog) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A catalog of localized resource paths.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [add_translation_remaps](#add_translation_remaps)<br>
&emsp;4.2\. [get_expected_type](#get_expected_type)<br>
&emsp;4.3\. [get_localized_path](#get_localized_path)<br>
&emsp;4.4\. [set_expected_type](#set_expected_type)<br>
&emsp;4.5\. [set_localized_path](#set_localized_path)<br>
&emsp;4.6\. [to_translation_remaps](#to_translation_remaps)
<!-- /toc -->

## Description

A `ResourceLocalizationCatalog` maps the path of a resource (the key) to its localized path per locale, for example `res://voice/intro.ogg` to `res://voice/de/intro.ogg` in `"de"`. Each key can name the resource type it expects. See [LocalizationCatalog](Class-LocalizationCatalog) for the file formats; in CSV the expected type is the `?type` column, in the other formats the `_type` field.

It holds the same data as the project setting `internationalization/locale/translation_remaps`; [`add_translation_remaps()`](#add_translation_remaps) and [`to_translation_remaps()`](#to_translation_remaps) convert between both.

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

## Tutorials

- [Guide: 341-feature-localization-catalog](341-feature-localization-catalog)

## Methods

| Return | Signature |
|---|---|
| `void` | [add_translation_remaps](#add_translation_remaps)(remaps: `Dictionary`) |
| `StringName` | [get_expected_type](#get_expected_type)(key: `StringName`) const |
| `String` | [get_localized_path](#get_localized_path)(key: `StringName`, locale: `String`) const |
| `void` | [set_expected_type](#set_expected_type)(key: `StringName`, type: `StringName`) |
| `void` | [set_localized_path](#set_localized_path)(key: `StringName`, locale: `String`, path: `String`) |
| `Dictionary` | [to_translation_remaps](#to_translation_remaps)() |

## Method Descriptions

### add_translation_remaps
`void` **add_translation_remaps**(remaps: `Dictionary`)

Adds the entries of `remaps`, a `Dictionary` in the form of the project setting `internationalization/locale/translation_remaps`: each key is a resource path, each value a `PackedStringArray` of `"localized_path:locale"`. The expected type of each key is the resource type of its file, when the file exists.

**GDScript**
```gdscript
catalog.add_translation_remaps(ProjectSettings.get_setting("internationalization/locale/translation_remaps"))
```

**C#**
```csharp
catalog.AddTranslationRemaps((Godot.Collections.Dictionary)ProjectSettings.GetSetting("internationalization/locale/translation_remaps"));
```

**C++ (GDExtension)**
```cpp
catalog->add_translation_remaps(ProjectSettings::get_singleton()->get_setting("internationalization/locale/translation_remaps"));
```

### get_expected_type
`StringName` **get_expected_type**(key: `StringName`) const

Returns the resource type expected for `key`, or an empty `StringName`.

### get_localized_path
`String` **get_localized_path**(key: `StringName`, locale: `String`) const

Returns the path of `key` in `locale`, or an empty `String` if the resource is not localized for that locale.

### set_expected_type
`void` **set_expected_type**(key: `StringName`, type: `StringName`)

Sets the resource type expected for `key` (a class name such as `"Texture2D"`). Adds the key if needed.

### set_localized_path
`void` **set_localized_path**(key: `StringName`, locale: `String`, path: `String`)

Sets the path of `key` in `locale`. Adds the key and the locale if needed. An empty `path` removes the localization for that locale.

### to_translation_remaps
`Dictionary` **to_translation_remaps**()

Returns the catalog as a `Dictionary` in the form of the project setting `internationalization/locale/translation_remaps`. Keys without a localized path are left out. Loads all locales.

# TextLocalizationCatalog

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341)

**Inherits:** [LocalizationCatalog](Class-LocalizationCatalog) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A catalog of localized texts with context, plural forms and plural rules.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [add_translation](#add_translation)<br>
&emsp;3.2\. [get_plural_form](#get_plural_form)<br>
&emsp;3.3\. [get_plural_key](#get_plural_key)<br>
&emsp;3.4\. [get_plural_rule](#get_plural_rule)<br>
&emsp;3.5\. [get_plural_text](#get_plural_text)<br>
&emsp;3.6\. [get_plural_texts](#get_plural_texts)<br>
&emsp;3.7\. [get_text](#get_text)<br>
&emsp;3.8\. [set_plural_key](#set_plural_key)<br>
&emsp;3.9\. [set_plural_rule](#set_plural_rule)<br>
&emsp;3.10\. [set_plural_texts](#set_plural_texts)<br>
&emsp;3.11\. [set_text](#set_text)<br>
&emsp;3.12\. [to_po](#to_po)<br>
&emsp;3.13\. [to_translations](#to_translations)<br>
4\. [Guides](#guides)
<!-- /toc -->

## Description

A `TextLocalizationCatalog` stores the texts of many keys in many locales (see [LocalizationCatalog](Class-LocalizationCatalog) for the layout, the file formats and loading per locale). A key can have a context (`"menu"` for the same key in another place), and each locale can have plural forms with its own plural rule.

It replaces a set of [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) resources (one per locale and file) with one resource per table. `to_translations()` and `add_translation()` convert between both.

**GDScript**
```gdscript
var catalog = TextLocalizationCatalog.new()
catalog.set_text("HELLO", "en", "Hello")
catalog.set_text("HELLO", "de", "Hallo")
catalog.set_text("HELLO", "de", "Hallo!", "menu")
catalog.set_plural_texts("APPLE", "de", ["%d Apfel", "%d Äpfel"])
print(catalog.get_plural_text("APPLE", "de", 3) % 3) # 3 Äpfel
print(catalog.to_text(ResourceTextSerializer.FORMAT_JSON))
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.SetText("HELLO", "en", "Hello");
catalog.SetText("HELLO", "de", "Hallo");
catalog.SetText("HELLO", "de", "Hallo!", "menu");
catalog.SetPluralTexts("APPLE", "de", ["%d Apfel", "%d Äpfel"]);
GD.Print(catalog.GetPluralText("APPLE", "de", 3)); // %d Äpfel
GD.Print(catalog.ToText(ResourceTextSerializer.Format.Json));
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/text_localization_catalog.hpp>

Ref<TextLocalizationCatalog> catalog;
catalog.instantiate();
catalog->set_text("HELLO", "en", "Hello");
catalog->set_text("HELLO", "de", "Hallo");
catalog->set_text("HELLO", "de", "Hallo!", "menu");
PackedStringArray forms;
forms.push_back("%d Apfel");
forms.push_back("%d Äpfel");
catalog->set_plural_texts("APPLE", "de", forms);
UtilityFunctions::print(catalog->get_plural_text("APPLE", "de", 3)); // %d Äpfel
UtilityFunctions::print(catalog->to_text(ResourceTextSerializer::FORMAT_JSON));
```


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [add_translation](#add_translation)(translation: `Translation`) |
| 0.2.0 | `int` | [get_plural_form](#get_plural_form)(locale: `String`, n: `int`) const |
| 0.2.0 | `String` | [get_plural_key](#get_plural_key)(key: `StringName`, context: `StringName` = `&""`) const |
| 0.2.0 | `String` | [get_plural_rule](#get_plural_rule)(locale: `String`) const |
| 0.2.0 | `String` | [get_plural_text](#get_plural_text)(key: `StringName`, locale: `String`, n: `int`, context: `StringName` = `&""`) const |
| 0.2.0 | `PackedStringArray` | [get_plural_texts](#get_plural_texts)(key: `StringName`, locale: `String`, context: `StringName` = `&""`) const |
| 0.2.0 | `String` | [get_text](#get_text)(key: `StringName`, locale: `String`, context: `StringName` = `&""`) const |
| 0.2.0 | `void` | [set_plural_key](#set_plural_key)(key: `StringName`, plural_key: `String`, context: `StringName` = `&""`) |
| 0.2.0 | `void` | [set_plural_rule](#set_plural_rule)(locale: `String`, rule: `String`) |
| 0.2.0 | `void` | [set_plural_texts](#set_plural_texts)(key: `StringName`, locale: `String`, texts: `PackedStringArray`, context: `StringName` = `&""`) |
| 0.2.0 | `void` | [set_text](#set_text)(key: `StringName`, locale: `String`, text: `String`, context: `StringName` = `&""`) |
| 0.2.0 | `String` | [to_po](#to_po)(locale: `String` = `""`) const |
| 0.2.0 | `Translation[]` | [to_translations](#to_translations)() |


## Method Descriptions

### add_translation
`void` **add_translation**(translation: `Translation`)

Adds all messages of `translation` to the column of its locale, with their context and plural forms, and takes over its `Translation.plural_rules_override`. Existing texts of the same keys are replaced.

**Note:** [OptimizedTranslation](https://docs.godotengine.org/en/stable/classes/class_optimizedtranslation.html) does not store its keys, so it can't be converted; convert the source [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) or CSV instead.

### get_plural_form
`int` **get_plural_form**(locale: `String`, n: `int`) const

Returns the index of the plural form to use for the number `n` in `locale`. The rule is the one set with `set_plural_rule()`, otherwise the default rule of the locale ([`TranslationServer.get_plural_rules()`](Class-TranslationServer#get_plural_rules)), otherwise the English rule, like in [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html).

### get_plural_key
`String` **get_plural_key**(key: `StringName`, context: `StringName` = `&""`) const

Returns the plural key of `key` (the `?plural` column of a CSV file, the untranslated plural text), or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html).

### get_plural_rule
`String` **get_plural_rule**(locale: `String`) const

Returns the plural rule set for `locale`, or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html) if the locale uses its default rule.

### get_plural_text
`String` **get_plural_text**(key: `StringName`, locale: `String`, n: `int`, context: `StringName` = `&""`) const

Returns the plural form of `key` in `locale` for the number `n` (see `get_plural_form()`). Without plural forms, returns the text of the key.

### get_plural_texts
`PackedStringArray` **get_plural_texts**(key: `StringName`, locale: `String`, context: `StringName` = `&""`) const

Returns all plural forms of `key` in `locale`. Without plural forms, returns the text as the only element (or an empty array if there is no text).

### get_text
`String` **get_text**(key: `StringName`, locale: `String`, context: `StringName` = `&""`) const

Returns the text of `key` with `context` in `locale` (the first plural form for plural keys), or an empty [String](https://docs.godotengine.org/en/stable/classes/class_string.html). The locale is not resolved: `"de_DE"` does not fall back to `"de"` here (that is the job of the localization server).

### set_plural_key
`void` **set_plural_key**(key: `StringName`, plural_key: `String`, context: `StringName` = `&""`)

Sets the plural key of `key` (see `get_plural_key()`). Adds the key if needed.

### set_plural_rule
`void` **set_plural_rule**(locale: `String`, rule: `String`)

Sets the plural rule of `locale` in gettext form, for example `"nplurals=2; plural=(n != 1);"`. An empty `rule` uses the default rule of the locale.

### set_plural_texts
`void` **set_plural_texts**(key: `StringName`, locale: `String`, texts: `PackedStringArray`, context: `StringName` = `&""`)

Sets the plural forms of `key` in `locale`. The first form is also the text returned by `get_text()`. Adds the key and the locale if needed.

### set_text
`void` **set_text**(key: `StringName`, locale: `String`, text: `String`, context: `StringName` = `&""`)

Sets the text of `key` with `context` in `locale`. Adds the key and the locale if needed. An empty `text` marks the key as missing in that locale.

### to_po
`String` **to_po**(locale: `String` = `""`) const

Returns the catalog in the gettext format: a template (POT) with empty translations if `locale` is empty, otherwise a PO file of `locale` with its texts, its plural rule as `Plural-Forms` header and `Language` header. Contexts become `msgctxt`, plural keys `msgid_plural` with `msgstr[N]` per form, translator notes `#.` comments (`#. max_length: 12` for other note columns than `notes`). Godot's PO loader reads the PO files as [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html). The inspector of a text catalog has a "Save POT..." button.

**GDScript**
```gdscript
var file = FileAccess.open("res://localization/ui.pot", FileAccess.WRITE)
file.store_string(catalog.to_po())
```

**C#**
```csharp
using var file = FileAccess.Open("res://localization/ui.pot", FileAccess.ModeFlags.Write);
file.StoreString(catalog.ToPo());
```

### to_translations
`Translation[]` **to_translations**()

Returns one [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) per locale with all texts, contexts, plural forms and plural rules, for example to add them to the [TranslationServer](Class-TranslationServer). Loads all locales.


## Guides

- [Guide: Localization catalogs](Localization-Catalogs)
- [Editing Catalogs](Localization-Editor)
- [Localization](Localization)
- [Text Localization](Text-Localization)


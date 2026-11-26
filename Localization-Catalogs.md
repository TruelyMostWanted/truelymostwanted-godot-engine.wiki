# Localization catalogs

A game with 12 languages and thousands of texts needs one table, not 12 resources with one `StringName` per message. A `TextLocalizationCatalog` is that table: one row per key (and context), one column per locale. A `ResourceLocalizationCatalog` does the same for localized files (voice, textures). Catalogs read CSV, JSON, YAML, TOML, INI and XML, and a compact binary `.lcat` format that loads one locale at a time.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Store and read texts](#store-and-read-texts)<br>
3\. [Plurals and contexts](#plurals-and-contexts)<br>
4\. [Localized resources](#localized-resources)<br>
5\. [Text formats](#text-formats)<br>
6\. [Binary format and lazy loading](#binary-format-and-lazy-loading)<br>
7\. [Convert from and to Translation and translation_remaps](#convert-from-and-to-translation-and-translation_remaps)<br>
8\. [Lists with priorities and wildcards](#lists-with-priorities-and-wildcards)<br>
9\. [Inspector](#inspector)<br>
10\. [Memory](#memory)<br>
11\. [Further](#further)<br>
&emsp;11.1\. [Reference](#reference)<br>
&emsp;11.2\. [Platforms](#platforms)<br>
&emsp;11.3\. [Next](#next)
<!-- /toc -->

## How it works

A catalog is a table. Rows are keys (a key plus an optional context), columns are locales. Every locale is one column of UTF-8 text with one 4-byte offset per row; the keys are a column of the same layout (`context` + `\x04` + `key`, like `Translation.get_message_list()`). So a message costs its text plus 4 bytes, not an interned `StringName`. Lookup inside a catalog uses an open-addressing table of row numbers.

`TextLocalizationCatalog` stores texts with plural forms and a plural rule per locale. `ResourceLocalizationCatalog` stores localized paths and the expected resource type per key. Both inherit `LocalizationCatalog` (rows, locales, files, loading). The locale is not resolved: `"de_DE"` does not fall back to `"de"` in a catalog (that is the job of the localization server, see Next).

Full API: [LocalizationCatalog](Class-LocalizationCatalog), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog), [LocalizationCatalogList](Class-LocalizationCatalogList).

## Store and read texts

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.set_text("HELLO", "en", "Hello")
catalog.set_text("HELLO", "de", "Hallo")
print(catalog.get_text("HELLO", "de"))   # Hallo
print(catalog.key_count, catalog.locales) # 1["en", "de"]
catalog.save_to_file("user://ui.lcat")
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.SetText("HELLO", "en", "Hello");
catalog.SetText("HELLO", "de", "Hallo");
GD.Print(catalog.GetText("HELLO", "de")); // Hallo
GD.Print(catalog.KeyCount, catalog.Locales);
catalog.SaveToFile("user://ui.lcat");
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> c;
c.instantiate();
c->set_text("HELLO", "en", "Hello");
c->set_text("HELLO", "de", "Hallo");
UtilityFunctions::print(c->get_text("HELLO", "de")); // Hallo
c->save_to_file("user://ui.lcat");
```

An empty text marks a key as missing in that locale. `get_translated_count(locale)` and `get_missing_rows(locale)` find the gaps.

## Plurals and contexts

The same key can exist once per context. Plural forms are set per locale; `get_plural_text()` picks the form with the plural rule of the locale (the one from `set_plural_rule()`, else `TranslationServer.get_plural_rules()`, else English).

**GDScript**
```gdscript
catalog.set_text("HELLO", "de", "Hallo!", "menu")
catalog.set_plural_texts("APPLE", "de", ["%d Apfel", "%d Äpfel"])
print(catalog.get_plural_text("APPLE", "de", 3) % 3) # 3 Äpfel
catalog.set_plural_rule("de", "nplurals=2; plural=(n != 1);")
```

**C#**
```csharp
catalog.SetText("HELLO", "de", "Hallo!", "menu");
catalog.SetPluralTexts("APPLE", "de", ["%d Apfel", "%d Äpfel"]);
GD.Print(catalog.GetPluralText("APPLE", "de", 3)); // %d Äpfel
catalog.SetPluralRule("de", "nplurals=2; plural=(n != 1);");
```

**C++ (GDExtension)**
```cpp
c->set_text("HELLO", "de", "Hallo!", "menu");
PackedStringArray forms;
forms.push_back("%d Apfel");
forms.push_back("%d Äpfel");
c->set_plural_texts("APPLE", "de", forms);
UtilityFunctions::print(c->get_plural_text("APPLE", "de", 3)); // %d Äpfel
c->set_plural_rule("de", "nplurals=2; plural=(n != 1);");
```

## Localized resources

The key is the original path, the value is the path in each locale.

**GDScript**
```gdscript
var res_catalog := ResourceLocalizationCatalog.new()
res_catalog.set_localized_path("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg")
res_catalog.set_expected_type("res://voice/intro.ogg", &"AudioStream")
print(res_catalog.get_localized_path("res://voice/intro.ogg", "de"))
```

**C#**
```csharp
var resCatalog = new ResourceLocalizationCatalog();
resCatalog.SetLocalizedPath("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg");
resCatalog.SetExpectedType("res://voice/intro.ogg", "AudioStream");
GD.Print(resCatalog.GetLocalizedPath("res://voice/intro.ogg", "de"));
```

**C++ (GDExtension)**
```cpp
Ref<ResourceLocalizationCatalog> r;
r.instantiate();
r->set_localized_path("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg");
r->set_expected_type("res://voice/intro.ogg", "AudioStream");
UtilityFunctions::print(r->get_localized_path("res://voice/intro.ogg", "de"));
```

## Text formats

`load_from_file()` and `save_to_file()` choose the format by the file extension (`lcat`, `csv`, `json`, `yaml`/`yml`, `toml`, `ini`, `xml`). `load_from_text()` and `to_text()` take a `ResourceTextSerializer.Format`. Saving keeps the row order, so text formats round-trip. YAML and TOML return `ERR_UNAVAILABLE` if their module is disabled.

**CSV** follows Godot's CSV translation importer:

- Column 0 holds the keys; every other column is a locale.
- `?context` holds the context, `?plural` the plural key and starts a plural row; the following rows with an empty key are the next plural forms.
- `?type` holds the expected type (resource catalogs).
- Columns starting with `_` are ignored (notes).
- A row starting with `?pluralrule` holds the plural rule per locale.
- Translations are unescaped (`\n` is a line break), keys are not. Empty cells and rows without a key are skipped.

```
keys,?context,?plural,_notes,en,de
HELLO,,,greeting,Hello,Hallo
HELLO,menu,,,Hello (menu),Hallo (Menü)
?pluralrule,,,,,nplurals=2; plural=(n != 1);
APPLE,,APPLES,,%d apple,%d Apfel
,,,,%d apples,%d Äpfel
```

**JSON, YAML, TOML, INI** use one entry per key, `key: {locale: text}`; a plural is an array of forms. Fields starting with `_` are not locales:

- `_context`: the context.
- `_key`: the real key, when the entry name differs from it (for example `"BACK@menu"` for a second context).
- `_plural`: the plural key (text catalogs). `_type`: the expected type (resource catalogs).
- The entry `?catalog` holds `locales` (their order) and `plural_rules`. In INI every key is a `[section]`.

```json
{
	"?catalog": { "locales": ["en", "de"], "plural_rules": { "de": "nplurals=2; plural=(n != 1);" } },
	"HELLO": { "en": "Hello", "de": "Hallo" },
	"BACK@menu": { "_key": "BACK", "_context": "menu", "en": "Back", "de": "Zurück" },
	"APPLE": { "_plural": "APPLES", "en": ["%d apple", "%d apples"], "de": ["%d Apfel", "%d Äpfel"] }
}
```

**XML** has one `<message>` per key, one `<text>` per locale (repeated per plural form) and `<plural_rule>` elements:

```xml
<catalog locales="en,de">
	<message key="HELLO" context="menu">
		<text locale="en">Hello</text>
		<text locale="de">Hallo</text>
	</message>
	<plural_rule locale="de">nplurals=2; plural=(n != 1);</plural_rule>
</catalog>
```

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.load_from_file("res://translations/ui.json")
var json := catalog.to_text(ResourceTextSerializer.FORMAT_JSON)
catalog.load_from_text(json, ResourceTextSerializer.FORMAT_JSON)
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.LoadFromFile("res://translations/ui.json");
string json = catalog.ToText(ResourceTextSerializer.Format.Json);
catalog.LoadFromText(json, ResourceTextSerializer.Format.Json);
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> c;
c.instantiate();
c->load_from_file("res://translations/ui.json");
String json = c->to_text(ResourceTextSerializer::FORMAT_JSON);
c->load_from_text(json, ResourceTextSerializer::FORMAT_JSON);
```

**Note:** `.csv` files in a project are imported by Godot's CSV translation importer. To read them at runtime with `load_from_file()`, set their import mode to "Keep File (exported as is)", or convert them to `.lcat` (recommended).

## Binary format and lazy loading

`save_to_file("….lcat")` writes one format for text and resource catalogs: header, key block, locale table (locale, plural rule, translated count, offset) and one block per locale. `load()`, `ResourceSaver.save()` and `load_from_file()` read it. A loaded catalog holds only the keys and the table; the texts of a locale are read with one `seek()` when it is first used, or with `load_locale()`. Only `FileAccess` is used and no file stays open, so it works from the PCK and `user://` everywhere. A `.tres` or `.res` catalog stores all locales in one block.

`get_translated_count()` (and so the inspector) needs no locale load. `unload_locale()` frees a locale again; it fails if the locale was changed or the catalog does not come from an `.lcat` file. `locale_loaded(locale)` is emitted on the main thread after a locale was read.

**GDScript**
```gdscript
var lazy := load("user://ui.lcat") as TextLocalizationCatalog
lazy.locale_loaded.connect(func(locale): print("loaded ", locale))
print(lazy.is_locale_loaded("de")) # false
print(lazy.get_text("HELLO", "de")) # loads "de" only
lazy.unload_locale("de")
```

**C#**
```csharp
var lazy = GD.Load<TextLocalizationCatalog>("user://ui.lcat");
lazy.LocaleLoaded += locale => GD.Print("loaded ", locale);
GD.Print(lazy.IsLocaleLoaded("de")); // false
GD.Print(lazy.GetText("HELLO", "de")); // loads "de" only
lazy.UnloadLocale("de");
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> lazy = ResourceLoader::get_singleton()->load("user://ui.lcat");
lazy->connect("locale_loaded", callable_method(this, &MyNode::_on_locale_loaded));
UtilityFunctions::print(lazy->is_locale_loaded("de")); // false
UtilityFunctions::print(lazy->get_text("HELLO", "de")); // loads "de" only
lazy->unload_locale("de");
```

Reading one catalog from several threads is safe (a locale load is guarded by a lock); changing it while others read is not.

## Convert from and to Translation and translation_remaps

`add_translation()` takes all messages of a `Translation` (context, plural forms and `plural_rules_override` included) into the column of its locale; `to_translations()` returns one `Translation` per locale. An `OptimizedTranslation` does not store its keys and can't be converted. `ResourceLocalizationCatalog` converts from and to the Dictionary of the project setting `internationalization/locale/translation_remaps`.

**GDScript**
```gdscript
var catalog := TextLocalizationCatalog.new()
catalog.add_translation(load("res://translations/ui.de.translation"))
for t in catalog.to_translations():
	TranslationServer.add_translation(t)

var remaps = ProjectSettings.get_setting("internationalization/locale/translation_remaps")
var res_catalog := ResourceLocalizationCatalog.new()
res_catalog.add_translation_remaps(remaps)
var back: Dictionary = res_catalog.to_translation_remaps()
```

**C#**
```csharp
var catalog = new TextLocalizationCatalog();
catalog.AddTranslation(GD.Load<Translation>("res://translations/ui.de.translation"));
foreach (Translation t in catalog.ToTranslations())
{
	TranslationServer.AddTranslation(t);
}

var remaps = (Godot.Collections.Dictionary)ProjectSettings.GetSetting("internationalization/locale/translation_remaps");
var resCatalog = new ResourceLocalizationCatalog();
resCatalog.AddTranslationRemaps(remaps);
Godot.Collections.Dictionary back = resCatalog.ToTranslationRemaps();
```

**C++ (GDExtension)**
```cpp
Ref<TextLocalizationCatalog> c;
c.instantiate();
c->add_translation(ResourceLoader::get_singleton()->load("res://translations/ui.de.translation"));
TypedArray<Translation> translations = c->to_translations();
for (int i = 0; i < translations.size(); i++) {
	TranslationServer::get_singleton()->add_translation(translations[i]);
}

Dictionary remaps = ProjectSettings::get_singleton()->get_setting("internationalization/locale/translation_remaps");
Ref<ResourceLocalizationCatalog> r;
r.instantiate();
r->add_translation_remaps(remaps);
Dictionary back = r->to_translation_remaps();
```

## Lists with priorities and wildcards

A `LocalizationCatalogList` names the catalog files of a project, a DLC or a mod. `get_catalog_paths()` expands `*` and `?` in the file name (for example `exec://mods/*.lcat`; only catalog extensions, alphabetical, a missing folder gives no files) and sorts all paths by priority. Entries with the same priority keep their order. The later (higher priority) catalog wins for the same key.

**GDScript**
```gdscript
var list := LocalizationCatalogList.new()
list.add_entry("res://translations/game.lcat")
list.add_entry("exec://mods/*.lcat", 10)
for path in list.get_catalog_paths():
	var catalog := TextLocalizationCatalog.new()
	catalog.load_from_file(path)
```

**C#**
```csharp
var list = new LocalizationCatalogList();
list.AddEntry("res://translations/game.lcat");
list.AddEntry("exec://mods/*.lcat", 10);
foreach (string path in list.GetCatalogPaths())
{
	var catalog = new TextLocalizationCatalog();
	catalog.LoadFromFile(path);
}
```

**C++ (GDExtension)**
```cpp
Ref<LocalizationCatalogList> list;
list.instantiate();
list->add_entry("res://translations/game.lcat");
list->add_entry("exec://mods/*.lcat", 10);
PackedStringArray paths = list->get_catalog_paths();
for (int i = 0; i < paths.size(); i++) {
	Ref<TextLocalizationCatalog> c;
	c.instantiate();
	c->load_from_file(paths[i]);
}
```

## Inspector

A catalog saved as a resource shows a read-only summary: `key_count`, `locales` and, per locale, "N of M translated". The numbers come from the locale table, so no locale is loaded. A `LocalizationCatalogList` shows its entries as an array of path and priority. Editing the rows in the editor follows with #346.

## Memory

Per message a catalog costs its UTF-8 bytes, 4 bytes for the offset and its share of the key (the key's bytes plus 12 bytes, divided by the number of locales). Baseline of #340 (5000 keys, 12 locales, about 57 bytes of text per message):

| Type | Bytes per message |
|---|---|
| `Translation` | about 380 |
| `OptimizedTranslation` | about 72, plus about 300 ns per hit (decompression) |
| Catalog | text + 4, expected 63 to 75 |

The catalog numbers are measured in the unit test (`[LocalizationCatalog] Memory per message`).

## Further

### Reference

- [LocalizationCatalog](Class-LocalizationCatalog), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [ResourceLocalizationCatalog](Class-ResourceLocalizationCatalog), [LocalizationCatalogList](Class-LocalizationCatalogList)
- [CSV](CSV), [JSON](JSON), [INI](INI), [TOML](TOML)

### Platforms

Windows, Linux, macOS, Android, iOS and Web. Only `FileAccess` and `DirAccess` are used; `.lcat` locales are read with `seek()` from the PCK or `user://`, wildcards list folders through `DirAccess`. Loading a locale works single-threaded (Web). In an exported game, `.csv` files are imported by the CSV translation importer: use the import mode "Keep File" or convert them to `.lcat`.

### Next

- The localization server (#343): a global key index, locale fallback, `tr()` adapter and a project setting with the catalog list.
- `ResourceLocalizationServer` (#344): replaces `translation_remaps` for game code.
- Editor (#346): editing catalogs in a table, an importer for `.csv`/`.json`/... to `.lcat` and an export option to convert text catalogs to binary.

Issue: #341

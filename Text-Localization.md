# Text Localization

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/341) [#343](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/343) [#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344) [!350](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/350) [!351](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/351) [!355](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/355)

`TextLocalizationServer` answers one question for your game: what is this text in the player's language? It reads the [catalogs](Localization-Catalogs) of the game, a DLC or a mod, follows the locale (`de_AT` falls back to `de`, then to the fallback locale) and returns texts with context, plural forms and `{placeholders}`. It replaces `TranslationServer` for game code, while `tr()`, auto-translated controls, POT generation and pseudolocalization keep working. How the pieces fit: [Localization](Localization).

<!-- toc -->
**Contents**

1\. [Project settings](#project-settings)<br>
2\. [The catalogs](#the-catalogs)<br>
3\. [How a text is chosen](#how-a-text-is-chosen)<br>
4\. [Using the API](#using-the-api)<br>
5\. [The greeting in the player's language](#the-greeting-in-the-players-language)<br>
6\. [A French mod](#a-french-mod)<br>
7\. [Migrate from TranslationServer](#migrate-from-translationserver)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Signals](#signals)<br>
&emsp;8.2\. [Missing texts and reverse lookup](#missing-texts-and-reverse-lookup)<br>
&emsp;8.3\. [Memory and on-demand locales](#memory-and-on-demand-locales)<br>
&emsp;8.4\. [Threads](#threads)<br>
&emsp;8.5\. [Performance](#performance)<br>
&emsp;8.6\. [Platforms](#platforms)<br>
&emsp;8.7\. [Limitations](#limitations)<br>
&emsp;8.8\. [Reference](#reference)<br>
9\. [Measurements](#measurements)<br>
&emsp;9.1\. [Lookup, GDScript (ns per call incl. ~137 ns call overhead)](#lookup-gdscript-ns-per-call-incl-137-ns-call-overhead)<br>
&emsp;9.2\. [Lookup, C# (ns per call)](#lookup-c-ns-per-call)<br>
&emsp;9.3\. [Load, memory, references (GDScript)](#load-memory-references-gdscript)<br>
&emsp;9.4\. [Locale switch and UI (5k keys, 12 locales, 1 file, 1 000 controls each)](#locale-switch-and-ui-5k-keys-12-locales-1-file-1-000-controls-each)<br>
&emsp;9.5\. [Parity](#parity)<br>
&emsp;9.6\. [Verdict](#verdict)
<!-- /toc -->

## Project settings

Open **Project Settings > Localization** with **Advanced Settings** on. **Catalog Manifests** lists the [FilesManifest](File-Manifests)s with the catalogs of the game, DLCs and mods; the list order is the priority, so a later manifest wins over the game's. A manifest names files and folders (wildcards `*` and `?` work in folder names, a missing folder gives no files), and its `type_hint` says whether it lists text or resource catalogs. The manifests are loaded at startup and again when a watched file appears or goes away.

![Inspector of a FilesManifest for the mods: type hint TextLocalizationCatalog, folder user://mods/*/translations](images/Text-Localization/insp-catalog-manifest.png)

You no longer list translations under **Localization > Legacy Translations**; that list belongs to the deprecated `TranslationServer` path.

## The catalogs

The game's texts are in `ui.csv`, built on [Localization Catalogs](Localization-Catalogs#the-source-file): `menu.play`, `menu.quit`, `npc.greeting` with the placeholder `{player_name}` and the plural `enemy.count`, in English and German.

![Data Tables dock with ui.csv: keys menu.play, menu.quit, npc.greeting, enemy.count; columns en and de](images/Localization-Catalogs/csv-table-dock-ui.png)

Any catalog format works: `.lcat`, `.tres`, CSV, JSON, YAML, TOML, INI and XML. The server only takes `TextLocalizationCatalog`s; resource catalogs in the same list are skipped.

## How a text is chosen

The server holds the catalogs as layers with a priority. For a key, two rules decide which text wins:

1. **The locale chain first.** `get_locale_chain("de_AT")` is `de_AT`, `de`, then the fallback locale (`en`). A `de_AT` text beats a `de` text, whatever the layer.
2. **Then the priority.** The higher layer wins; with equal priority, the catalog added later wins.

On a locale change the server resolves one column of texts for the whole chain, so `translate()` is one hash lookup and one array read. A key without a text returns the key itself.

The locale itself lives in `TranslationServer`, so `TranslationServer.set_locale()`, `--language` and the editor reach the server too. While the server has catalogs, an adapter `Translation` in `TranslationServer` answers `tr()`, `atr()` and auto-translated controls from the same data: a `Button` with the text `menu.play` shows `Spielen` in German. Without catalogs the adapter is removed and costs nothing.

## Using the API

Switch the locale, translate a key, pick a plural and fill placeholders. With `args`, the placeholders are filled by the [Text Insertion](Text-Insertion) server, including its providers and values; without `args` the text comes back as it is, which keeps the plain lookup fast. For hot code, look the key up once and translate by id.

In C#, the text methods are static on `TextLocalizationServer`; the catalog methods and the signals `LocaleLoaded` and `CatalogsChanged` come from the base class and go through `TextLocalizationServer.Singleton`. The locale lives in `TranslationServer`: `TranslationServer.SetLocale()` and the signal `TranslationServer.Singleton.LocaleChanged`.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	TranslationServer.set_locale("de")
	print(TextLocalizationServer.get_locale_chain("de_AT"))  # ["de_AT", "de", "en"]

	print(TextLocalizationServer.translate(&"menu.play"))  # Spielen
	print(tr("menu.quit"))  # Beenden, through the adapter
	print(TextLocalizationServer.translate(&"unknown.key"))  # unknown.key

	# A plural form, with {count} filled from args.
	print(TextLocalizationServer.translate(&"enemy.count", &"", 3, { "count": 3 }))  # 3 Gegner

	# Global values such as {player_name} come from TextInsertionServer.
	print(TextInsertionServer.insert(TextLocalizationServer.translate(&"npc.greeting")))  # Sei gegrüßt, Traveler!

	# Another locale without switching.
	print(TextLocalizationServer.translate_for_locale("en", &"menu.play"))  # Play

	# Hot code: one array read, no hashing.
	var quit_id := TextLocalizationServer.get_key_id(&"menu.quit")
	print(TextLocalizationServer.translate_id(quit_id))  # Beenden
```
**C#**
```csharp
using Godot;
using Godot.Collections;

public partial class LocalizationDemo : Node
{
    public override void _Ready()
    {
        TranslationServer.SetLocale("de");
        GD.Print(string.Join(", ", TextLocalizationServer.Singleton.GetLocaleChain("de_AT"))); // de_AT, de, en

        GD.Print(TextLocalizationServer.Translate("menu.play")); // Spielen
        GD.Print(Tr("menu.quit")); // Beenden, through the adapter
        GD.Print(TextLocalizationServer.Translate("unknown.key")); // unknown.key

        // A plural form, with {count} filled from args.
        GD.Print(TextLocalizationServer.Translate("enemy.count", "", 3, new Dictionary { { "count", 3 } })); // 3 Gegner

        // Global values such as {player_name} come from TextInsertionServer.
        GD.Print(TextInsertionServer.Insert(TextLocalizationServer.Translate("npc.greeting"))); // Sei gegrüßt, Traveler!

        // Another locale without switching.
        GD.Print(TextLocalizationServer.TranslateForLocale("en", "menu.play")); // Play

        // Hot code: one array read, no hashing.
        int quitId = TextLocalizationServer.GetKeyId("menu.quit");
        GD.Print(TextLocalizationServer.TranslateId(quitId)); // Beenden
    }
}
```
**C++ (GDExtension)**

godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it, so the C++ examples use `call()`. The static locale methods are reached through the singleton as well.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class LocalizationDemo : public Node {
	GDCLASS(LocalizationDemo, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Variant texts = Engine::get_singleton()->call("get_singleton", "TextLocalizationServer");
		Variant translation = Engine::get_singleton()->call("get_singleton", "TranslationServer");
		Variant insertion = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");

		translation.call("set_locale", "de");
		UtilityFunctions::print(texts.call("get_locale_chain", "de_AT")); // ["de_AT", "de", "en"]

		UtilityFunctions::print(texts.call("translate", StringName("menu.play"))); // Spielen
		UtilityFunctions::print(tr("menu.quit")); // Beenden, through the adapter

		// A plural form, with {count} filled from args.
		Dictionary args;
		args["count"] = 3;
		UtilityFunctions::print(texts.call("translate", StringName("enemy.count"), StringName(), 3, args)); // 3 Gegner

		// Global values such as {player_name} come from TextInsertionServer.
		String greeting = texts.call("translate", StringName("npc.greeting"));
		UtilityFunctions::print(insertion.call("insert", greeting)); // Sei gegrüßt, Traveler!

		// Hot code: one array read, no hashing.
		int quit_id = texts.call("get_key_id", StringName("menu.quit"));
		UtilityFunctions::print(texts.call("translate_id", quit_id)); // Beenden
	}
};
```

`Traveler` comes from the values resource of [Text Insertion](Text-Insertion#the-values-resource) until the game registers a provider for `player_name`.

## The greeting in the player's language

An NPC greets the player by name, and a language menu switches between the locales of all catalogs. The label builds its text itself, so it turns auto-translation off and refreshes when the locale or a value changes.

1. Add a `Label` with the `GreetingLabel` script; **Key** is `npc.greeting`.
2. Add an `OptionButton` with the `LanguageMenu` script.
3. Register the `player_name` provider as in [Text Insertion](Text-Insertion#a-greeting-with-the-players-name).

**GDScript**
```gdscript
# greeting_label.gd
class_name GreetingLabel
extends Label

## Key of the text in the catalogs.
@export var key: StringName = &"npc.greeting"

func _ready() -> void:
	auto_translate_mode = AUTO_TRANSLATE_MODE_DISABLED  # the text is built here
	TranslationServer.locale_changed.connect(_on_locale_changed)
	TextInsertionServer.value_changed.connect(_on_value_changed)
	_refresh()

func _on_locale_changed(_channel: StringName, _locale: String, _previous_locale: String) -> void:
	_refresh()

func _on_value_changed(_value_name: StringName) -> void:
	_refresh()

func _refresh() -> void:
	# "Greetings, {player_name}!" in the current locale, then the player's name.
	text = TextInsertionServer.insert(TextLocalizationServer.translate(key))
```
```gdscript
# language_menu.gd
extends OptionButton

func _ready() -> void:
	for locale in TextLocalizationServer.get_available_locales():  # ["en", "de", "fr"] with the French mod
		add_item(TranslationServer.get_locale_name(locale))
		set_item_metadata(item_count - 1, locale)
	item_selected.connect(_on_item_selected)

func _on_item_selected(index: int) -> void:
	TranslationServer.set_locale(get_item_metadata(index))
```
**C#**
```csharp
using Godot;

// GreetingLabel.cs
[GlobalClass]
public partial class GreetingLabel : Label
{
    /// <summary>Key of the text in the catalogs.</summary>
    [Export] public StringName Key { get; set; } = "npc.greeting";

    public override void _Ready()
    {
        AutoTranslateMode = AutoTranslateModeEnum.Disabled; // the text is built here
        TranslationServer.Singleton.LocaleChanged += OnLocaleChanged;
        TextInsertionServer.ValueChanged += OnValueChanged;
        Refresh();
    }

    public override void _ExitTree()
    {
        TranslationServer.Singleton.LocaleChanged -= OnLocaleChanged;
        TextInsertionServer.ValueChanged -= OnValueChanged;
    }

    private void OnLocaleChanged(StringName channel, string locale, string previousLocale) => Refresh();

    private void OnValueChanged(StringName valueName) => Refresh();

    // "Greetings, {player_name}!" in the current locale, then the player's name.
    private void Refresh() => Text = TextInsertionServer.Insert(TextLocalizationServer.Translate(Key));
}
```
```csharp
using Godot;

// LanguageMenu.cs
public partial class LanguageMenu : OptionButton
{
    public override void _Ready()
    {
        foreach (string locale in TextLocalizationServer.Singleton.GetAvailableLocales()) // en, de, fr with the French mod
        {
            AddItem(TranslationServer.GetLocaleName(locale));
            SetItemMetadata(ItemCount - 1, locale);
        }
        ItemSelected += index => TranslationServer.SetLocale(GetItemMetadata((int)index).AsString());
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(GreetingLabel);`.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/label.hpp>
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class GreetingLabel : public Label {
	GDCLASS(GreetingLabel, Label)

	StringName key = "npc.greeting"; // Key of the text in the catalogs.
	Variant texts;
	Variant translation;
	Variant insertion;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_key", "key"), &GreetingLabel::set_key);
		ClassDB::bind_method(D_METHOD("get_key"), &GreetingLabel::get_key);
		ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "key"), "set_key", "get_key");
	}

public:
	void set_key(const StringName &p_key) { key = p_key; }
	StringName get_key() const { return key; }

	void _ready() override {
		texts = Engine::get_singleton()->call("get_singleton", "TextLocalizationServer");
		translation = Engine::get_singleton()->call("get_singleton", "TranslationServer");
		insertion = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
		set_auto_translate_mode(AUTO_TRANSLATE_MODE_DISABLED); // the text is built here
		translation.call("connect", "locale_changed", callable_mp(this, &GreetingLabel::on_locale_changed));
		insertion.call("connect", "value_changed", callable_mp(this, &GreetingLabel::on_value_changed));
		refresh();
	}

	void on_locale_changed(const StringName &p_channel, const String &p_locale, const String &p_previous_locale) { refresh(); }
	void on_value_changed(const StringName &p_name) { refresh(); }

	void refresh() {
		// "Greetings, {player_name}!" in the current locale, then the player's name.
		String text = texts.call("translate", key);
		set_text(insertion.call("insert", text));
	}
};
```

The label shows `Greetings, Mara!` in English, `Sei gegrüßt, Mara!` in German and, with the mod below, `Salutations, Mara !` in French.

## A French mod

A mod adds French by dropping a catalog into its folder, for example `user://mods/french/translations/ui.csv`. It only needs the keys it translates; missing keys fall back to the fallback locale.

```text
keys,?plural,fr
menu.play,,Jouer
menu.quit,,Quitter
npc.greeting,,"Salutations, {player_name} !"
enemy.count,enemy.count.plural,{count} ennemi
,,{count} ennemis
```

A manifest with the folder `user://mods/*/translations`, listed after the game's, loads it at startup with a higher priority. To turn a mod on or off while the game runs, add or remove its catalog from code:

**GDScript**
```gdscript
var french := TextLocalizationCatalog.new()
french.load_from_file("user://mods/french/translations/ui.csv")
TextLocalizationServer.add_catalog(french, 100)
TranslationServer.set_locale("fr")
print(TextLocalizationServer.translate(&"enemy.count", &"", 3, { "count": 3 }))  # 3 ennemis
# The mod is turned off:
TextLocalizationServer.remove_catalog(french)
```
**C#**
```csharp
var french = new TextLocalizationCatalog();
french.LoadFromFile("user://mods/french/translations/ui.csv");
TextLocalizationServer.Singleton.AddCatalog(french, 100);
TranslationServer.SetLocale("fr");
GD.Print(TextLocalizationServer.Translate("enemy.count", "", 3, new Godot.Collections.Dictionary { { "count", 3 } })); // 3 ennemis
// The mod is turned off:
TextLocalizationServer.Singleton.RemoveCatalog(french);
```
**C++ (GDExtension)**
```cpp
Variant texts = Engine::get_singleton()->call("get_singleton", "TextLocalizationServer");
Variant translation = Engine::get_singleton()->call("get_singleton", "TranslationServer");
Ref<RefCounted> french = ClassDBSingleton::get_singleton()->instantiate("TextLocalizationCatalog");
french->call("load_from_file", "user://mods/french/translations/ui.csv");
texts.call("add_catalog", french, 100);
translation.call("set_locale", "fr");
// The mod is turned off:
texts.call("remove_catalog", french);
```

A whole `FilesManifest` goes in at once with `add_catalog_manifest(manifest, priority)`; `load_project_catalogs()` adds the project's catalog manifests again.

## Migrate from TranslationServer

`TranslationServer` stays functional (editor, `tr()`, remaps), but game code moves to the localization servers:

- Texts: `TranslationServer.translate(k, ctx)` becomes `TextLocalizationServer.translate(k, ctx)`; for plurals, `translate_plural()` and `tr_n()` become the same call with the count as third argument, `translate(k, ctx, n)`.
- The locale stays in `TranslationServer`: `set_locale()`, `get_locale()` and `get_fallback_locale()` are unchanged.
- Loading: instead of `TranslationServer.add_translation(t)`, wrap it with `TextLocalizationCatalog.add_translation(t)` and add the catalog with `TextLocalizationServer.add_catalog(catalog)`; `remove_catalog()` takes it out again. `get_loaded_locales()` becomes `TextLocalizationServer.get_available_locales()`.
- `tr("KEY")`, `atr()` and controls that show a key (`Label.text = "KEY"`) keep working through the adapter.

Moving the files themselves: [Localization](Localization#migrate-from-csv-and-translation-files).

## Further

### Signals

To refresh your own UI, connect to `TranslationServer.locale_changed`: it fires after any locale change, when the texts are already resolved. The server itself tells you when a locale's texts were read (`locale_loaded`), when catalogs were added, removed or changed (`catalogs_changed`) and, in debug builds, once per key and locale that `translate()` found no text for (`key_missing`). Details: [TextLocalizationServer](Class-TextLocalizationServer).

### Missing texts and reverse lookup

`get_missing_keys(locale)` lists the keys without a text in a locale or its parents (they show the fallback text or the key), `has_translation(key)` checks one key. `get_translation_keys("Spielen")` returns the keys whose text in the active locale chain is `Spielen`, here `["menu.play"]`.

### Memory and on-demand locales

`.lcat` catalogs read the column of a locale only when it is needed. The server reads the columns of the active chain and unloads the others on a locale change; `translate_for_locale()` reads a column on demand until the next change. Catalogs in other formats are fully in memory.

### Threads

`translate()`, `translate_id()`, the reverse lookup and `has_translation()` are lock-free and safe on any thread: they read an immutable snapshot. Catalog and locale changes run on the main thread (calls from other threads are deferred), and signals are emitted on the main thread. `add_catalog_list()` and `load_project_catalogs()` must be called on the main thread.

### Performance

Before = `TranslationServer` with `Translation` files, after = the same data as `.lcat` catalogs in `TextLocalizationServer` (the #340 data sets; editor build, Windows, headless, median of 5). Times per call in GDScript, including about 137 ns of call overhead:

| Measurement | Before | After |
|---|---|---|
| `tr()`, 1 000 keys, 2 locales, 1 file | 310 ns | 215 ns |
| `tr()`, 20 000 keys, 12 locales, 8 files | 4 320 ns | 327 ns |
| `tr()` falling back `de_DE` → `de` (20 000 keys, 8 files) | 13 823 ns | 252 ns |
| `tr()` of a missing key (20 000 keys, 8 files) | 26 568 ns | 300 ns |
| `translate()` / `translate_id()` (20 000 keys, 8 files) | – | 250 / 183 ns |
| Loading at startup (20 000 keys, 12 locales, 8 files) | 2 637 ms | 28.6 ms |
| Memory (same set) | 76.5 MB | 10.3 MB |
| Bytes per message (same set) | 368 | 50 |
| `Translation` objects (same set) | 96 | 1 (the adapter) |

The lookup no longer grows with the number of files and locales. In C#, `Tr()` drops from 4 824 to 438 ns on the large set; every call into a singleton costs about 400 ns of interop there, so `Translate()` is not faster than `Tr()`. Switching the locale with 1 000 controls costs the same as before (about 120 ms, spent in text shaping); `set_locale()` alone takes 1 to 8 ms instead of 0.2 ms, because the new locale is read on demand instead of loading every locale at startup. Every key, locale, context and plural returns the same text on both paths. Not measured yet: release export templates and the Web.

### Platforms

Windows, Linux, macOS, Android, iOS and Web. The server has no threads of its own and reads files only when it loads catalogs. On the Web, external catalogs are read from `user://` or the PCK.

### Limitations

- `LanguageSettingsServer` checks a locale against the translations loaded in `TranslationServer`. With catalogs only, it sees just the active locale and keeps it, so a language menu calls `TranslationServer.set_locale()` for now.
- Placeholders are filled only when `args` is given; values that are the same everywhere go through `TextInsertionServer.insert()`.
- A removed catalog leaves its key ids empty; ids are never reused.
- Catalogs are edited as a table in the editor: [Localization Editor](Localization-Editor).

### Reference

- Test project: [`text-localization`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/text-localization), with the example data of this page and runnable Example scenes in GDScript and C#.
- Class reference: [TextLocalizationServer](Class-TextLocalizationServer), [LocalizationServer](Class-LocalizationServer), [TextLocalizationCatalog](Class-TextLocalizationCatalog), [FilesManifest](Class-FilesManifest).
- Project settings under `internationalization/localization/`: `catalog_manifests`.
- [Localization Catalogs](Localization-Catalogs), [Text Insertion](Text-Insertion), [Language Settings](Language-Settings), [Locale Channels](Locale-Channels) (one locale per interface, audio and subtitles), [Localized Text](Localized-Text) (labels that follow locale and values).

Issues: #339 (decision), #341, #342, #343

## Measurements

Editor build (optimized, debug checks on), Ryzen 9 9900X, Windows, headless; median of 5 after warm-up. BEFORE = Godot `TranslationServer` with `Translation` files, AFTER = `.lcat` catalogs in `TextLocalizationServer` (adapter in the main domain). Raw data: `results_gd.csv` and `results_cs.csv` (7 696 rows) in the test project folder `text-localization/`; baseline in issue #340.

### Lookup, GDScript (ns per call incl. ~137 ns call overhead)

| set | `tr()` hit | `tr()` de_DE→de | `tr()` → fallback locale | `tr()` miss | `translate()` hit | `translate_id()` |
|---|---|---|---|---|---|---|
| 1k keys, 2 locales, 1 file | 310 → **215** | 404 → **217** | 390 → **216** | 429 → **292** | 150 | 119 |
| 5k keys, 12 locales, 1 file | 330 → **224** | 1 405 → **229** | 1 316 → **215** | 3 215 → **293** | 162 | 119 |
| 20k keys, 12 locales, 8 files | 4 320 → **327** | 13 823 → **252** | 18 716 → **333** | 26 568 → **300** | 250 | 183 |
| 5k, 12 locales, 8 files, context + plural | `tr(ctx)` 4 406 → **247**, `tr_n` 4 243 → **310** | 9 875 → **234** | 13 010 → **216** | 18 157 → **293** | 223 | 124 |

`translate()` with an args dictionary (TextInsertionServer): 233–393 ns. A mod layer overriding 10 % of the keys: `tr()` 227 ns, `translate()` 185 ns, `translate_id()` 124 ns, 0 wrong values.

### Lookup, C# (ns per call)

| set | `Tr()` hit | `Tr("literal")` | `Translate()` | `TranslateId()` | `Tr()` miss |
|---|---|---|---|---|---|
| 1k, 2 locales, 1 file | 567 → **405** | 782 → **598** | 555 | 458 | 727 → **267** |
| 20k, 12 locales, 8 files | 4 824 → **438** | 4 766 → **638** | 528 | 438 | 18 180 → **266** |

In C# every call to a singleton costs ~400 ns of interop, so `Translate()`/`TranslateId()` are not faster than `Tr()` through the adapter; the gain is the independence from the number of files and locales.

### Load, memory, references (GDScript)

| set | load ms | static MB | bytes per message | Translation objects | StringNames (est.) | locales in memory |
|---|---|---|---|---|---|---|
| 1k, 2 locales, 1 file | 22.8 → **2.5** | 0.66 → **0.47** | 365 → **260** | 2 → 1 (adapter) | 2 900 → **1 000** | 2 → 2 |
| 5k, 12 locales, 1 file | 665 → **4.4** | 19.0 → **2.4** | 365 → **47** | 12 → 1 | 59 500 → **5 000** | 12 → **2** |
| 20k, 12 locales, 8 files | 2 637 → **28.6** | 76.5 → **10.3** | 368 → **50** | 96 → 1 | 238 000 → **20 000** | 96 → **16** (8 catalogs × de/en) |
| 5k, 12 locales, 8 files, ctx + plural | 1 581 → **26.4** | 45.0 → **8.3** | 381 → **70** | 96 → 1 | 129 000 → **26 250** | 96 → **16** |

Objects in total: 96 → 15 (8 catalogs + server objects). After a switch to `fr`: memory 60.8 → 6.1 MB (20k/12/8).

### Locale switch and UI (5k keys, 12 locales, 1 file, 1 000 controls each)

| | before | after |
|---|---|---|
| all control kinds, initial translation | 891 ms | 872 ms |
| switch, synchronous (`TranslationServer.set_locale`) | 122 ms | 127 ms |
| switch incl. 2 frames (shaping) | 266 ms | 264 ms |
| `set_locale` alone without controls | 0.1–0.2 ms | 1.0–8.0 ms |

Controls cost the same: their time is spent in text shaping and layout, not in the lookup. `set_locale` alone is slower after the change because the new locale's columns are loaded on demand and the resolved column is built (1 ms for 5k keys, 6–8 ms for 8 catalogs × 20k keys); this replaces loading every locale at startup (seconds) and is far below one frame. Optional later: preload the next locales in the background.

### Parity

Every key/locale/context/plural combination of all 36 sets returns the same text on both paths (0 mismatches), except the documented cases: plural lookups of keys that have no plural form in the active locale fall back per chain (36 per ctx_plural set), and the override order is deterministic now (later layer wins).

### Verdict
- Lookup independent of the number of files and locales: up to **88× faster** (miss, 20k/12/8), 1.4× on the smallest set.
- Startup load **20–150× faster**, memory **≈7× smaller**, StringNames **≈10× fewer**, 96 → 1 Translation object.
- UI unchanged (no regression); locale switch costs a few ms more for on-demand loading.
- Not measured yet: release export template and Web (memory counters are 0 in release builds).

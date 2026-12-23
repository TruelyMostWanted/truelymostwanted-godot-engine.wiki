# Localized Text

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342) [#345](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/345) [!358](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/358) [!359](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/359) [!349](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/349) and 1 more

A label that says "Hello Ada!" in English and "Hallo Ada!" in German, or "3 enemies left" with the right plural, needs a translation, a value and a refresh whenever either changes. `LocalizedText` is a resource that does all three and keeps a property of a node (`Label.text`, `Button.text`, `tooltip_text`, ...) up to date. It reads the [catalogs](Localization-Catalogs) of [Text Localization](Text-Localization), fills `{placeholders}` through [Text Insertion](Text-Insertion) and follows the language of a [locale channel](Locale-Channels).

<!-- toc -->
**Contents**

1\. [The texts](#the-texts)<br>
2\. [Bind a Label in the editor](#bind-a-label-in-the-editor)<br>
3\. [The resource](#the-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
&emsp;5.1\. [Bind and set values](#bind-and-set-values)<br>
&emsp;5.2\. [Plurals](#plurals)<br>
&emsp;5.3\. [Values that change on their own](#values-that-change-on-their-own)<br>
&emsp;5.4\. [Other properties and channels](#other-properties-and-channels)<br>
6\. [A complete example: a HUD](#a-complete-example-a-hud)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [What triggers a refresh](#what-triggers-a-refresh)<br>
&emsp;7.2\. [Limits](#limits)<br>
&emsp;7.3\. [Platforms](#platforms)<br>
&emsp;7.4\. [Reference](#reference)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## The texts

The page uses four texts from one catalog, `res://localization/hud.csv`: a greeting with a `casual` context and the enemies left with a plural form. The catalog is listed in a `FilesManifest` under **Project Settings > Localization > Catalogs** (see [Localization Catalogs](Localization-Catalogs)).

```text
keys,?context,?plural,en,de,ja
NPC_GREETING,casual,,Hey {player_name}!,Hallo {player_name}!,
ENEMIES_LEFT,,ENEMIES_LEFT.plural,{enemy.count} enemy left,{enemy.count} Gegner übrig,
,,,{enemy.count} enemies left,{enemy.count} Gegner übrig,
NPC_GREETING_TIP,,,Say hello,Grüß ihn,
CUTSCENE_01,,,The gate opens.,Das Tor öffnet sich.,門が開く。
```

`NPC_GREETING_TIP` and `CUTSCENE_01` are used in the section on other properties and channels.

![Project Settings, Localization with the setting Catalog Manifests](images/Localized-Text/ps-localization.png)

`LocalizedText` is not tied to a node type. Where `auto_translate` only translates a plain key, it adds context, plurals and values:

| | Godot `auto_translate` | `LocalizedText` |
|---|---|---|
| Text is | a plain key | key + context |
| Plural | no | yes (`count_argument`) |
| Inserted values (`{name}`) | no | yes, refreshed when a value changes |
| Locale per text | one for the node | channels (`interface`, `subtitles`, ...) |
| Setup | none | metadata in the Inspector or `bind()` |

For plain keys without values, `auto_translate` stays the cheapest choice; both work side by side.

## Bind a Label in the editor

1. Select the `Label` in the scene dock.
2. In the Inspector, scroll to **Metadata** and press **Add Metadata**.
3. Name it `localized_text`, choose the type `Object`, then **Add**.
4. Open the new value and choose **New LocalizedText**.

The Label now has the metadata `localized_text` with a `LocalizedText` in it. The binding starts when the node enters the scene tree at run time; in the editor the label keeps its own `text`, so a scene never saves a translated text.

![Inspector of a Label filtered by "localized": the Metadata section has localized_text with a LocalizedText](images/Localized-Text/insp-label-localized-text.png)

## The resource

Click the `LocalizedText` to edit it. Set **Key** to the catalog key and, if the catalog has several texts for it, **Context**. **Args** holds values for this text only; they win over the values of [Text Insertion](Text-Insertion).

![Inspector of a LocalizedText: Key NPC_GREETING, Context casual, Args with one entry](images/Localized-Text/insp-localized-text.png)

For a plural, set **Count Argument** to the name of the value that picks the form. **Channel** stays empty to follow the node, and **Refresh Mode** is explained [below](#values-that-change-on-their-own).

![Inspector of a LocalizedText for ENEMIES_LEFT with Count Argument enemy.count](images/Localized-Text/insp-localized-text-plural.png)

Right-click the resource and **Save As** a `.tres` to share one `LocalizedText` between several nodes.

## The file

In the scene file the binding is the node metadata, so you can edit it as text too:

```ini
[sub_resource type="LocalizedText" id="LocalizedText_1"]
key = &"NPC_GREETING"
context = &"casual"
args = {
&"player_name": "Ada"
}

[node name="GreetingLabel" type="Label"]
text = "NPC_GREETING"
metadata/localized_text = SubResource("LocalizedText_1")
```

## Using the API

The C++ examples use `ClassDBSingleton` and `set()` / `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

### Bind and set values

`bind()` does what the Inspector steps do and sets the metadata for you. A value set with `TextInsertionServer.set_value()` updates the label at the end of the frame.

**GDScript**
```gdscript
var greeting := LocalizedText.new()
greeting.key = &"NPC_GREETING"
greeting.context = &"casual"
greeting.bind($GreetingLabel)

TextInsertionServer.set_value(&"player_name", "Ada")  # "Hey Ada!", "Hallo Ada!" in German.

# Values for this text only win over the server:
greeting.args = { &"player_name": "Lin" }  # Assign again after changing the dictionary.
print(greeting.get_text())  # Hey Lin!

greeting.unbind($GreetingLabel)  # The label keeps its last text.
```
**C#**
```csharp
var greeting = new LocalizedText();
greeting.Key = "NPC_GREETING";
greeting.Context = "casual";
greeting.Bind(GetNode<Label>("GreetingLabel"));

TextInsertionServer.SetValue("player_name", "Ada"); // "Hey Ada!", "Hallo Ada!" in German.

greeting.Args = new Godot.Collections.Dictionary { { "player_name", "Lin" } };
GD.Print(greeting.GetText()); // Hey Lin!

greeting.Unbind(GetNode<Label>("GreetingLabel"));
```
**C++ (GDExtension)**
```cpp
Ref<RefCounted> greeting = ClassDBSingleton::get_singleton()->instantiate("LocalizedText");
greeting->set("key", StringName("NPC_GREETING"));
greeting->set("context", StringName("casual"));
greeting->call("bind", label);

Variant insertion = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
insertion.call("set_value", StringName("player_name"), "Ada");

Dictionary args;
args["player_name"] = "Lin";
greeting->set("args", args);
UtilityFunctions::print(greeting->call("get_text")); // Hey Lin!

greeting->call("unbind", label);
```
Output:

```text
Hey Lin!
```

### Plurals

`count_argument` names the value that selects the plural form; a change of that value refreshes only the texts that use it.

**GDScript**
```gdscript
var enemies := LocalizedText.new()
enemies.key = &"ENEMIES_LEFT"
enemies.count_argument = &"enemy.count"
enemies.bind($EnemiesLabel)

TextInsertionServer.set_value(&"enemy.count", 3)  # "3 enemies left"
TextInsertionServer.set_value(&"enemy.count", 1)  # "1 enemy left"
```
**C#**
```csharp
var enemies = new LocalizedText();
enemies.Key = "ENEMIES_LEFT";
enemies.CountArgument = "enemy.count";
enemies.Bind(GetNode<Label>("EnemiesLabel"));

TextInsertionServer.SetValue("enemy.count", 3); // "3 enemies left"
TextInsertionServer.SetValue("enemy.count", 1); // "1 enemy left"
```
**C++ (GDExtension)**
```cpp
Ref<RefCounted> enemies = ClassDBSingleton::get_singleton()->instantiate("LocalizedText");
enemies->set("key", StringName("ENEMIES_LEFT"));
enemies->set("count_argument", StringName("enemy.count"));
enemies->call("bind", enemies_label);

Variant insertion = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
insertion.call("set_value", StringName("enemy.count"), 3); // "3 enemies left"
insertion.call("set_value", StringName("enemy.count"), 1); // "1 enemy left"
```

### Values that change on their own

A value from `register_provider()` is read on every insertion, but nobody tells the text that it changed. Either call `TextInsertionServer.notify_changed()` when it changes, or set `refresh_mode` to `REFRESH_EVERY_FRAME`: the text is then checked every frame, and the property is still only set when the text is different.

**GDScript**
```gdscript
TextInsertionServer.register_provider(&"enemy.count", func(): return enemies_alive.size())
enemies.refresh_mode = LocalizedText.REFRESH_EVERY_FRAME
```
**C#**
```csharp
TextInsertionServer.RegisterProvider("enemy.count", Callable.From(() => _enemiesAlive.Count));
enemies.RefreshMode = LocalizedText.RefreshModeEnum.EveryFrame;
```
**C++ (GDExtension)**
```cpp
insertion.call("register_provider", StringName("enemy.count"), callable_mp(this, &Level::get_enemy_count));
enemies->set("refresh_mode", 1); // REFRESH_EVERY_FRAME
```

### Other properties and channels

A bound node gets `auto_translate_mode = AUTO_TRANSLATE_MODE_DISABLED`, so its text is not translated twice; `unbind()` of the last binding restores the previous mode. Its other text properties, such as `tooltip_text`, are then not translated automatically either: bind them with their own `LocalizedText`. With two or more bound properties, the metadata becomes a dictionary from property name to `LocalizedText` (type `Dictionary` in **Add Metadata**).

`channel` picks the language of a text. Empty, each binding follows the translation domain of its node (the main domain is the channel `interface`); set it to use a [locale channel](Locale-Channels) such as `subtitles` explicitly.

**GDScript**
```gdscript
var tip := LocalizedText.new()
tip.key = &"NPC_GREETING_TIP"
tip.bind($GreetingLabel, &"tooltip_text")  # metadata: { "text": greeting, "tooltip_text": tip }

var line := LocalizedText.new()
line.key = &"CUTSCENE_01"
line.channel = &"subtitles"
line.bind($SubtitleLabel)
TranslationServer.set_locale_for(&"subtitles", "ja")  # Only subtitle texts change.
```
**C#**
```csharp
var tip = new LocalizedText();
tip.Key = "NPC_GREETING_TIP";
tip.Bind(GetNode<Label>("GreetingLabel"), "tooltip_text"); // metadata: { "text": greeting, "tooltip_text": tip }

var line = new LocalizedText();
line.Key = "CUTSCENE_01";
line.Channel = "subtitles";
line.Bind(GetNode<Label>("SubtitleLabel"));
TranslationServer.SetLocaleFor("subtitles", "ja"); // Only subtitle texts change.
```
**C++ (GDExtension)**
```cpp
Ref<RefCounted> tip = ClassDBSingleton::get_singleton()->instantiate("LocalizedText");
tip->set("key", StringName("NPC_GREETING_TIP"));
tip->call("bind", label, StringName("tooltip_text"));

Ref<RefCounted> line = ClassDBSingleton::get_singleton()->instantiate("LocalizedText");
line->set("key", StringName("CUTSCENE_01"));
line->set("channel", StringName("subtitles"));
line->call("bind", subtitle_label);
TranslationServer::get_singleton()->call("set_locale_for", StringName("subtitles"), "ja");
```

A binding keeps the channel of its node from the moment it is bound; after changing `translation_domain`, bind again.

## A complete example: a HUD

A HUD shows the greeting and the enemies left. The player's name and the enemy count come from the game, and a language button only calls `TranslationServer.set_locale()`. Nothing in the script refreshes a label: the bindings do.

1. Add a `Label` named `GreetingLabel` and one named `EnemiesLabel` to a `Control`.
2. Attach the script below to the `Control`.
3. Run the scene and call `kill_enemy()` or `set_locale("de")` from your buttons.

**GDScript**
```gdscript
class_name Hud
extends Control

var enemies_alive := 3

func _ready() -> void:
	var greeting := LocalizedText.new()
	greeting.key = &"NPC_GREETING"
	greeting.context = &"casual"
	greeting.bind($GreetingLabel)

	var enemies := LocalizedText.new()
	enemies.key = &"ENEMIES_LEFT"
	enemies.count_argument = &"enemy.count"
	enemies.bind($EnemiesLabel)

	TextInsertionServer.set_value(&"player_name", "Ada")
	TextInsertionServer.set_value(&"enemy.count", enemies_alive)

func kill_enemy() -> void:
	enemies_alive -= 1
	TextInsertionServer.set_value(&"enemy.count", enemies_alive)  # Only EnemiesLabel is refreshed.

func set_locale(locale: String) -> void:
	TranslationServer.set_locale(locale)  # Both labels follow, at the end of the frame.
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class Hud : Control
{
    private int _enemiesAlive = 3;

    public override void _Ready()
    {
        var greeting = new LocalizedText { Key = "NPC_GREETING", Context = "casual" };
        greeting.Bind(GetNode<Label>("GreetingLabel"));

        var enemies = new LocalizedText { Key = "ENEMIES_LEFT", CountArgument = "enemy.count" };
        enemies.Bind(GetNode<Label>("EnemiesLabel"));

        TextInsertionServer.SetValue("player_name", "Ada");
        TextInsertionServer.SetValue("enemy.count", _enemiesAlive);
    }

    public void KillEnemy()
    {
        _enemiesAlive--;
        TextInsertionServer.SetValue("enemy.count", _enemiesAlive); // Only EnemiesLabel is refreshed.
    }

    public void SetLocale(string locale)
    {
        TranslationServer.SetLocale(locale); // Both labels follow, at the end of the frame.
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(Hud);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/class_db_singleton.hpp>
#include <godot_cpp/classes/control.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/translation_server.hpp>

using namespace godot;

class Hud : public Control {
	GDCLASS(Hud, Control)

	int enemies_alive = 3;
	Variant insertion;

	Ref<RefCounted> make_text(const StringName &key, const StringName &count_argument, const NodePath &label) {
		Ref<RefCounted> text = ClassDBSingleton::get_singleton()->instantiate("LocalizedText");
		text->set("key", key);
		if (count_argument != StringName()) {
			text->set("count_argument", count_argument);
		}
		text->call("bind", get_node_or_null(label));
		return text;
	}

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("kill_enemy"), &Hud::kill_enemy);
		ClassDB::bind_method(D_METHOD("set_locale", "locale"), &Hud::set_locale);
	}

public:
	void _ready() override {
		insertion = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
		Ref<RefCounted> greeting = make_text("NPC_GREETING", StringName(), "GreetingLabel");
		greeting->set("context", StringName("casual"));
		make_text("ENEMIES_LEFT", "enemy.count", "EnemiesLabel");
		insertion.call("set_value", StringName("player_name"), "Ada");
		insertion.call("set_value", StringName("enemy.count"), enemies_alive);
	}

	void kill_enemy() {
		enemies_alive--;
		insertion.call("set_value", StringName("enemy.count"), enemies_alive); // Only EnemiesLabel is refreshed.
	}

	void set_locale(const String &locale) {
		TranslationServer::get_singleton()->set_locale(locale); // Both labels follow, at the end of the frame.
	}
};
```

## Further

### What triggers a refresh

A bound property is set again when:

- the locale of its channel changes (`TranslationServer.locale_changed`; the general locale refreshes all texts, a channel only the texts using it),
- a value used by its placeholders or its `count_argument` changes (`TextInsertionServer.value_changed`; `values_changed` refreshes all),
- catalogs change (`LocalizationServer.catalogs_changed`),
- one of its own properties (`key`, `context`, `args`, `count_argument`, `channel`) changes,
- every frame, with `REFRESH_EVERY_FRAME`.

Refreshes are collected and run once at the end of the frame. A property is only set when its text is different, so unchanged labels are not shaped again.

### Limits

- Bindings stored as node metadata are applied at run time only: in the editor the translated text would be saved into the scene. A `bind()` call of your own works everywhere, also from `@tool` code in the editor; unbind before the scene is saved, or the bound text is saved with it.
- `bind()`, refreshes and `text_changed` run on the main thread; `get_text()` can be called on any thread (without caching and without `text_changed`).
- Keys that no `TextLocalizationCatalog` has are looked up in the `TranslationDomain` of the channel, so existing `Translation` resources keep working. A key without any translation is shown as it is, with its placeholders filled.

### Platforms

Windows, Linux, macOS, Android, iOS and Web. Pure engine code: no threads, no files. Refreshes are batched per frame, which suits the single-threaded Web export.

### Reference

- Test project: [`localized-text`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/localized-text), with the example data of this page and runnable Example scenes in GDScript and C#.
- Class reference: [LocalizedText](Class-LocalizedText), [TextInsertionServer](Class-TextInsertionServer), [TextLocalizationServer](Class-TextLocalizationServer), [TranslationServer](Class-TranslationServer).
- Guides: [Locale Channels](Locale-Channels), [Text Localization](Text-Localization), [Text Insertion](Text-Insertion), [Localization Catalogs](Localization-Catalogs), [Localization Editor](Localization-Editor).

Issue: #345

## Measurements

Editor build (optimized, debug checks on), Ryzen 9 9900X, Windows, headless unit tests (no text shaping; the dummy text server keeps no fonts).

| Case | Time |
|---|---|
| `node_added` hook, 10 000 nodes without bindings | 123 ns per node (one `has_meta`), `add_child` itself 566 ns per node |
| Bind 1 000 labels | 8.7 ms |
| Locale switch, 1 000 bound labels | 39.7 ms |
| Placeholder value change used by 1 label | 0.12 ms |
| Placeholder value change used by 999 labels | 17.6 ms |
| `EVERY_FRAME` binding, value unchanged | 0.26 ms per frame for 1 000 bindings |

A value change touches only the texts that use that placeholder; refreshes are batched into one flush per frame.

# LocalizedText

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#345](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/345)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

A translated text with inserted values that keeps bound control properties up to date.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [text_changed(text: `String`)](#text_changedtext-string)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum RefreshMode](#enum-refreshmode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [args](#args)<br>
&emsp;6.2\. [channel](#channel)<br>
&emsp;6.3\. [context](#context)<br>
&emsp;6.4\. [count_argument](#count_argument)<br>
&emsp;6.5\. [key](#key)<br>
&emsp;6.6\. [refresh_mode](#refresh_mode)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [bind](#bind)<br>
&emsp;7.2\. [get_text](#get_text)<br>
&emsp;7.3\. [is_bound](#is_bound)<br>
&emsp;7.4\. [unbind](#unbind)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

`LocalizedText` describes a text by its translation `key` and `context`, fills its `{name}` placeholders from `args` and [TextInsertionServer](https://docs.godotengine.org/en/stable/classes/class_textinsertionserver.html), and picks the plural form from `count_argument`. `get_text()` returns the current text.

Bound to a property of a node (for example `Label.text`, `Button.text`, `RichTextLabel.text`, `Control.tooltip_text`), it sets that property again only when its text can have changed: when the locale of its channel changes (`TranslationServer.locale_changed`), when a value used by its placeholders changes (`TextInsertionServer.value_changed`), when catalogs change (`LocalizationServer.catalogs_changed`) or when one of its own properties changes. Refreshes are collected and run once at the end of the frame; a property is only set when its text is different.

A binding is the node metadata `localized_text`: a `LocalizedText` binds `text`, a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) binds each property name to its `LocalizedText` (for example `{ "text": ..., "tooltip_text": ... }`). Add it in the inspector with **Add Metadata** (name `localized_text`, type [Object](https://docs.godotengine.org/en/stable/classes/class_object.html) to create or pick a `LocalizedText`, or type [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)), or call `bind()`. Metadata bindings are applied when the node enters the scene tree at run time (not in the editor) and removed when it leaves; nodes without this one key cost a single lookup.

A bound node gets `Node.AUTO_TRANSLATE_MODE_DISABLED` so its text is not translated twice; the previous `Node.auto_translate_mode` comes back when its last binding is removed. Other text properties of that node are then not translated automatically either: bind them with their own `LocalizedText`.

Keys that no [TextLocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_textlocalizationcatalog.html) has are looked up in the [TranslationDomain](https://docs.godotengine.org/en/stable/classes/class_translationdomain.html) of the channel, so [Translation](https://docs.godotengine.org/en/stable/classes/class_translation.html) resources keep working.

**Note:** Bindings and refreshes run on the main thread. `get_text()` can be called on any thread.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.2.0 | `Dictionary` | [args](#args) | `{}` |
| 0.2.0 | `StringName` | [channel](#channel) | `&""` |
| 0.2.0 | `StringName` | [context](#context) | `&""` |
| 0.2.0 | `StringName` | [count_argument](#count_argument) | `&""` |
| 0.2.0 | `StringName` | [key](#key) | `&""` |
| 0.2.0 | `RefreshMode` | [refresh_mode](#refresh_mode) | `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [bind](#bind)(target: `Object`, property: `StringName` = `&"text"`) |
| 0.2.0 | `String` | [get_text](#get_text)() |
| 0.2.0 | `bool` | [is_bound](#is_bound)(target: `Object`, property: `StringName` = `&"text"`) const |
| 0.2.0 | `void` | [unbind](#unbind)(target: `Object`, property: `StringName` = `&"text"`) |

## Signals

### text_changed(text: `String`)

Emitted when the text of the resource's own channel (see `get_text()`) changed after a refresh. Only checked while the signal has connections and the text is bound or was read with `get_text()`.

## Enumerations

### enum RefreshMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.2.0 | `REFRESH_ON_CHANGE` | 0 | Refreshes when the locale of the channel, a used placeholder value, a catalog or the resource changes. The default. |
| 0.2.0 | `REFRESH_EVERY_FRAME` | 1 | Also refreshes every frame (`SceneTree.process_frame`); a property is still only set when its text changed. |

## Property Descriptions

### args
`Dictionary` **args** = `{}`
- `void set_args(value: Dictionary)`
- `Dictionary get_args()`

Values for the placeholders of the text, by name. They win over the values of [TextInsertionServer](https://docs.godotengine.org/en/stable/classes/class_textinsertionserver.html). Assign a new dictionary (or the same one again) after changing it, so bound properties refresh.

### channel
`StringName` **channel** = `&""`
- `void set_channel(value: StringName)`
- `StringName get_channel()`

The locale channel of the text (`interface`, `audio`, `subtitles` or a custom one, see `TranslationServer.set_locale_for()`). Empty: each binding follows the translation domain (`Object.get_translation_domain()`) of its node (the main domain is `interface`), and `get_text()` uses `interface`.

### context
`StringName` **context** = `&""`
- `void set_context(value: StringName)`
- `StringName get_context()`

The translation context of `key`.

### count_argument
`StringName` **count_argument** = `&""`
- `void set_count_argument(value: StringName)`
- `StringName get_count_argument()`

The name of the value that selects the plural form, for example `enemy.count`. It is read from `args`, then from `TextInsertionServer.get_value()`; a change of that value refreshes the text. Empty: no plural.

### key
`StringName` **key** = `&""`
- `void set_key(value: StringName)`
- `StringName get_key()`

The translation key, looked up with `TextLocalizationServer.translate()`. A key without a translation is used as the text (its placeholders are filled too).

### refresh_mode
`RefreshMode` **refresh_mode** = `0`
- `void set_refresh_mode(value: RefreshMode)`
- `RefreshMode get_refresh_mode()`

When bound properties are refreshed. Use `REFRESH_EVERY_FRAME` for HUD texts whose values come from `TextInsertionServer.register_provider()` providers without `TextInsertionServer.notify_changed()`.

## Method Descriptions

### bind
`void` **bind**(target: `Object`, property: `StringName` = `&"text"`)

Binds `property` of `target` to this text: stores this resource in the metadata `localized_text` of `target` (as the value for `text`, otherwise in a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) by property name) and sets the property to `get_text()` now and whenever the text changes. A `LocalizedText` bound before to the same property is unbound. The channel of the binding is the translation domain (`Object.get_translation_domain()`) of `target` at this moment, unless `channel` is set.

### get_text
`String` **get_text**()

Returns the translated text with its placeholders filled, in the locale of `channel` (or of `interface` when `channel` is empty). Called on the main thread, it also makes `text_changed` fire when the text changes later.

### is_bound
`bool` **is_bound**(target: `Object`, property: `StringName` = `&"text"`) const

Returns `true` if `property` of `target` is bound to this text.

### unbind
`void` **unbind**(target: `Object`, property: `StringName` = `&"text"`)

Removes the binding of `property` of `target` and its entry in the metadata `localized_text`. The property keeps its last text. When it was the last binding of the node, the node's `Node.auto_translate_mode` is restored.

## Example

**GDScript**
```gdscript
# An NPC greeting: "Hello {player_name}!" in the catalog.
var greeting = LocalizedText.new()
greeting.key = &"NPC_GREETING"
greeting.bind($GreetingLabel)
TextInsertionServer.set_value(&"player_name", "Ada") # The label shows "Hello Ada!".

# A HUD line with a plural: "{enemy.count} enemy left" / "{enemy.count} enemies left".
var enemies = LocalizedText.new()
enemies.key = &"ENEMIES_LEFT"
enemies.count_argument = &"enemy.count"
enemies.bind($EnemiesLabel)
TextInsertionServer.set_value(&"enemy.count", 3) # "3 enemies left"
```

**C#**
```csharp
// An NPC greeting: "Hello {player_name}!" in the catalog.
var greeting = new LocalizedText();
greeting.Key = "NPC_GREETING";
greeting.Bind(GetNode<Label>("GreetingLabel"));
TextInsertionServer.SetValue("player_name", "Ada"); // The label shows "Hello Ada!".

// A HUD line with a plural: "{enemy.count} enemy left" / "{enemy.count} enemies left".
var enemies = new LocalizedText();
enemies.Key = "ENEMIES_LEFT";
enemies.CountArgument = "enemy.count";
enemies.Bind(GetNode<Label>("EnemiesLabel"));
TextInsertionServer.SetValue("enemy.count", 3); // "3 enemies left"
```

## Guides

- [Locale Channels](Locale-Channels)
- [Localized Text](Localized-Text)

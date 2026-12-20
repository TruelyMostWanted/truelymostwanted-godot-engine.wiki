# TextInsertionServer

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Fills `{name}` placeholders in texts from call arguments, providers, values and [TextInsertionValues](Class-TextInsertionValues) resources.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [value_changed(name: `StringName`)](#value_changedname-stringname)<br>
&emsp;3.2\. [values_changed()](#values_changed)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Escape](#enum-escape)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [add_values](#add_values)<br>
&emsp;5.2\. [get_value](#get_value)<br>
&emsp;5.3\. [has_modifier](#has_modifier)<br>
&emsp;5.4\. [has_provider](#has_provider)<br>
&emsp;5.5\. [has_value](#has_value)<br>
&emsp;5.6\. [insert](#insert)<br>
&emsp;5.7\. [insert_template](#insert_template)<br>
&emsp;5.8\. [notify_changed](#notify_changed)<br>
&emsp;5.9\. [parse](#parse)<br>
&emsp;5.10\. [register_modifier](#register_modifier)<br>
&emsp;5.11\. [register_provider](#register_provider)<br>
&emsp;5.12\. [remove_value](#remove_value)<br>
&emsp;5.13\. [remove_values](#remove_values)<br>
&emsp;5.14\. [set_value](#set_value)<br>
&emsp;5.15\. [unregister_modifier](#unregister_modifier)<br>
&emsp;5.16\. [unregister_provider](#unregister_provider)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`TextInsertionServer` replaces placeholders such as `{player}` or `{gold:number}` in any text, for example in translated texts, dialogue lines and UI labels. A value for a placeholder comes from the first of these sources that has it:

1. The `args` dictionary of the call (`String` or `StringName` keys).
2. A provider registered with `register_provider()`: a `Callable` that is called on every insertion and reads the current state of the game.
3. A value set with `set_value()`.
4. The [TextInsertionValues](Class-TextInsertionValues) resources added with `add_values()`, the higher `TextInsertionValues.priority` first. With equal priority, the resource added later wins. The resources listed in `ProjectSettings.internationalization/text_insertion/default_values` are added on the first use of the server.

**Syntax:** `{name}` inserts a value. `{name:modifier}` passes the value through a modifier, and modifiers can be chained from left to right: `{item:t:upper}`. `{{` and `}}` insert a literal brace. A brace that does not form a placeholder stays as written. If no source has a value, the placeholder stays in the text as written and a warning is printed once per name in debug builds (see `ProjectSettings.internationalization/text_insertion/warn_missing_values`).

**Built-in modifiers:**
- `t`: translates the value as a key with `TranslationServer.translate()`.
- `upper`, `lower`: upper and lower case.
- `capitalize`: like `String.capitalize()`.
- `number`: groups the digits of a number by thousands with the separators of the current locale (`1,234,567.5` in English, `1.234.567,5` in German) and uses native digits where `TranslationServer.format_number()` knows them. Text that is not a plain decimal number stays as it is.
- `f`: inserts placeholders in the value itself, with the same arguments. Values are never expanded without `f`, and `f` stops after 4 levels.

Own modifiers are added with `register_modifier()`.

**GDScript**
```gdscript
# A provider: called on every insertion, so the text always shows the current gold.
TextInsertionServer.register_provider(&"gold", func(): return inventory.gold)
TextInsertionServer.set_value(&"player", "Mara")

var line = TextInsertionServer.insert("Welcome back, {player}! You have {gold:number} gold.")
var item = TextInsertionServer.insert("You found {item:t}.", { "item": "ITEM_SWORD" })

# Parse once, insert often.
var greeting = TextInsertionServer.parse("Hello {player}, the {npc} greets you.")
label.text = TextInsertionServer.insert_template(greeting, { "npc": "smith" })
```

**C#**
```csharp
// A provider: called on every insertion, so the text always shows the current gold.
TextInsertionServer.RegisterProvider("gold", Callable.From(() => Inventory.Gold));
TextInsertionServer.SetValue("player", "Mara");

string line = TextInsertionServer.Insert("Welcome back, {player}! You have {gold:number} gold.");
string item = TextInsertionServer.Insert("You found {item:t}.", new Godot.Collections.Dictionary { { "item", "ITEM_SWORD" } });

// Parse once, insert often.
TextInsertionTemplate greeting = TextInsertionServer.Parse("Hello {player}, the {npc} greets you.");
label.Text = TextInsertionServer.InsertTemplate(greeting, new Godot.Collections.Dictionary { { "npc", "smith" } });
```

**C++ (GDExtension)**
```cpp
TextInsertionServer *texts = TextInsertionServer::get_singleton();
texts->register_provider("gold", callable_mp(inventory, &Inventory::get_gold));
texts->set_value("player", "Mara");

String line = texts->insert("Welcome back, {player}! You have {gold:number} gold.");
Dictionary args;
args["item"] = "ITEM_SWORD";
String item = texts->insert("You found {item:t}.", args);

Ref<TextInsertionTemplate> greeting = texts->parse("Hello {player}, the {npc} greets you.");
```

**Note:** The methods are thread-safe. Providers read the state of the game and are only called on the main thread; an insertion on another thread skips them and uses the other sources. Signals are always emitted on the main thread.

**Note:** `insert()` parses a text once and keeps up to 256 parsed texts in a cache. For texts that are inserted very often, keep the [TextInsertionTemplate](Class-TextInsertionTemplate) from `parse()` and use `insert_template()`.


## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `void` | [add_values](#add_values)(values: `TextInsertionValues`) |
| 0.2.0 | `Variant` | [get_value](#get_value)(name: `StringName`, default: `Variant` = null) const |
| 0.2.0 | `bool` | [has_modifier](#has_modifier)(name: `StringName`) const |
| 0.2.0 | `bool` | [has_provider](#has_provider)(name: `StringName`) const |
| 0.2.0 | `bool` | [has_value](#has_value)(name: `StringName`) const |
| 0.2.0 | `String` | [insert](#insert)(text: `String`, args: `Dictionary` = {}, escape: `Escape` = 0) |
| 0.2.0 | `String` | [insert_template](#insert_template)(template: `TextInsertionTemplate`, args: `Dictionary` = {}, escape: `Escape` = 0) |
| 0.2.0 | `void` | [notify_changed](#notify_changed)(name: `StringName`) |
| 0.2.0 | `TextInsertionTemplate` | [parse](#parse)(text: `String`) const |
| 0.2.0 | `void` | [register_modifier](#register_modifier)(name: `StringName`, modifier: `Callable`) |
| 0.2.0 | `void` | [register_provider](#register_provider)(name: `StringName`, provider: `Callable`) |
| 0.2.0 | `void` | [remove_value](#remove_value)(name: `StringName`) |
| 0.2.0 | `void` | [remove_values](#remove_values)(values: `TextInsertionValues`) |
| 0.2.0 | `void` | [set_value](#set_value)(name: `StringName`, value: `Variant`) |
| 0.2.0 | `void` | [unregister_modifier](#unregister_modifier)(name: `StringName`) |
| 0.2.0 | `void` | [unregister_provider](#unregister_provider)(name: `StringName`) |


## Signals

### value_changed(name: `StringName`)

Emitted when the value for `name` is set or removed with `set_value()` or `remove_value()`, and by `notify_changed()`. A text bound to a [TextInsertionTemplate](Class-TextInsertionTemplate) only needs to be inserted again if `TextInsertionTemplate.has_name()` returns `true` for `name`. Always emitted on the main thread.

### values_changed()

Emitted when any number of values may have changed: a [TextInsertionValues](Class-TextInsertionValues) resource is added, removed or changed, or a provider or modifier is registered or removed. Always emitted on the main thread.


## Enumerations

### enum Escape

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.2.0 | `ESCAPE_DEFAULT` | 0 | Uses `ProjectSettings.internationalization/text_insertion/escape_bbcode`. |
| 0.2.0 | `ESCAPE_NONE` | 1 | Inserts the values as they are. |
| 0.2.0 | `ESCAPE_BBCODE` | 2 | Escapes the opening brackets of the inserted values for `RichTextLabel`, so that BBCode tags in values (for example in a player name) are shown as text. The text around the placeholders is not escaped. |


## Method Descriptions

### add_values
`void` **add_values**(values: `TextInsertionValues`)

Adds a [TextInsertionValues](Class-TextInsertionValues) resource as a source of values, ordered by its `priority`. Changes to the resource, including its priority, take effect immediately and emit `values_changed`.

### get_value
`Variant` **get_value**(name: `StringName`, default: `Variant` = null) const

Returns the value set with `set_value()` for `name`, or `default` if there is none. Providers and resources are not considered.

### has_modifier
`bool` **has_modifier**(name: `StringName`) const

Returns `true` if a custom modifier is registered under `name`. Built-in modifiers are not included.

### has_provider
`bool` **has_provider**(name: `StringName`) const

Returns `true` if a provider is registered for `name`.

### has_value
`bool` **has_value**(name: `StringName`) const

Returns `true` if a value is set with `set_value()` for `name`. Providers and resources are not considered.

### insert
`String` **insert**(text: `String`, args: `Dictionary` = {}, escape: `Escape` = 0)

Returns `text` with its placeholders replaced. `args` has the values with the highest priority. `escape` decides if the inserted values are escaped for `RichTextLabel`, see `Escape`.

A text without braces is returned unchanged without parsing. Other texts are parsed once and kept in a cache of 256 parsed texts.

### insert_template
`String` **insert_template**(template: `TextInsertionTemplate`, args: `Dictionary` = {}, escape: `Escape` = 0)

Like `insert()`, for a text parsed with `parse()`. This is the fastest way to insert the same text many times.

### notify_changed
`void` **notify_changed**(name: `StringName`)

Emits `value_changed` for `name`. Call it when the value a provider returns has changed, so that texts using `name` are inserted again.

### parse
`TextInsertionTemplate` **parse**(text: `String`) const

Parses `text` into a [TextInsertionTemplate](Class-TextInsertionTemplate). The template can be inserted many times with `insert_template()` and tells which names it uses.

### register_modifier
`void` **register_modifier**(name: `StringName`, modifier: `Callable`)

Registers a custom modifier, used as `{value:name}`. `modifier` receives the value and returns the new value: `func(value: Variant) -> Variant`. The built-in modifiers `t`, `upper`, `lower`, `capitalize`, `number` and `f` cannot be replaced. Emits `values_changed`.

An unknown modifier leaves the value unchanged and prints a warning once in debug builds.

### register_provider
`void` **register_provider**(name: `StringName`, provider: `Callable`)

Registers a provider for `name`: a `Callable` without arguments that returns the value, called on every insertion that uses `name`. A provider replaces an earlier one for the same name. Emits `values_changed`.

Providers are only called on the main thread. Call `notify_changed()` when the returned value changes.

### remove_value
`void` **remove_value**(name: `StringName`)

Removes the value set with `set_value()` for `name` and emits `value_changed`.

### remove_values
`void` **remove_values**(values: `TextInsertionValues`)

Removes a [TextInsertionValues](Class-TextInsertionValues) resource added with `add_values()` and emits `values_changed`.

### set_value
`void` **set_value**(name: `StringName`, value: `Variant`)

Sets a value for `name` and emits `value_changed`. It is used when no argument or provider has `name` and takes priority over all [TextInsertionValues](Class-TextInsertionValues) resources.

### unregister_modifier
`void` **unregister_modifier**(name: `StringName`)

Removes the custom modifier `name` and emits `values_changed`.

### unregister_provider
`void` **unregister_provider**(name: `StringName`)

Removes the provider for `name` and emits `values_changed`.


## Guides

- [Guide: Text Insertion](Text-Insertion)
- [Localization](Localization)
- [Localized Text](Localized-Text)


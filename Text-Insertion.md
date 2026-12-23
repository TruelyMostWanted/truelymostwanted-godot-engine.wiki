# Text Insertion

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#342](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/342) [#345](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/345) [!358](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/358) [!359](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/359) [!349](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/349) and 1 more

Texts in a game contain values that change: the player's name, the gold in the inventory, a translated item name. `TextInsertionServer` fills placeholders like `{player_name}` or `{gold:number}` in any text, from call arguments, providers, values and resources you edit in the Inspector, and tells your labels when a value changed. It works with or without [Text Localization](Text-Localization); how the pieces fit: [Localization](Localization).

<!-- toc -->
**Contents**

1\. [Project settings](#project-settings)<br>
2\. [The values resource](#the-values-resource)<br>
&emsp;2.1\. [As a table](#as-a-table)<br>
3\. [The file](#the-file)<br>
4\. [Placeholders](#placeholders)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A greeting with the player's name](#a-greeting-with-the-players-name)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Modifiers of your own](#modifiers-of-your-own)<br>
&emsp;7.2\. [RichTextLabel](#richtextlabel)<br>
&emsp;7.3\. [Performance](#performance)<br>
&emsp;7.4\. [Platforms](#platforms)<br>
&emsp;7.5\. [Limitations](#limitations)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Project settings

Open **Project Settings > Localization > Insertions** with **Advanced Settings** on. **Default Values** lists `TextInsertionValues` resources that the server adds on its first use; here the game's `res://localization/text_values.tres`. **Warn Missing Values** prints a warning once per placeholder without a value (debug builds). **Escape BBCode** makes escaping for `RichTextLabel` the default.

![Project Settings, Localization tab, Insertions section: Default Values (empty), Warn Missing Values on, Escape BBCode off](images/Text-Insertion/ps-text-insertion.png)

## The values resource

A `TextInsertionValues` resource holds values by name. Create one with **New Resource** in the FileSystem dock and edit **Values** as a table. This one names the game, the level cap, and `player_name` = `Traveler` for as long as the player has not typed a name yet.

![Inspector of text_values.tres: Values game_name = Ashfall, max_level = 50, player_name = Traveler; Priority 0](images/Text-Insertion/insp-text-values.png)

**Priority** decides between several resources with the same name: a DLC or mod adds its own resource with a higher priority to override names. With equal priority, the resource added later wins.

### As a table

`TextInsertionValues.to_data_table()` returns the values as a [DataTable](Data-Tables) with two `String` columns, `insertion` (the name) and `text`, and `set_from_data_table()` reads an edited table back. The Data Tables dock edits the resource through these two methods.

- Numbers are written as text. A text that reads as an integer or a float becomes a number again, any other text stays a `String`. A `String` value such as `"42"` comes back as the number `42`.
- Other types (`bool`, `Vector2`, `Color`, ...) are written with `str()` and come back as a `String`: only `String`, `int` and `float` values round trip.
- The same insertion twice in the table is an error (`ERR_INVALID_DATA`) and nothing changes.
- A row without an `insertion` is skipped.

**GDScript**
```gdscript
var table := values.to_data_table()
table.set_cell(0, table.find_column(&"text"), "12")
values.set_from_data_table(table)
```
**C#**
```csharp
DataTable table = values.ToDataTable();
table.SetCell(0, table.FindColumn("text"), "12");
values.SetFromDataTable(table);
```
**C++ (GDExtension)**
```cpp
Ref<RefCounted> table = values->call("to_data_table");
table->call("set_cell", 0, table->call("find_column", "text"), "12");
values->call("set_from_data_table", table);
```

## The file

`text_values.tres` is a normal text resource:

```ini
[gd_resource type="TextInsertionValues" format=3]

[resource]
values = Dictionary[StringName, Variant]({
&"game_name": "Ashfall",
&"max_level": 50,
&"player_name": "Traveler"
})
```

## Placeholders

`TextInsertionServer.insert(text, args)` replaces each `{name}` with the first value it finds:

1. `args`, the dictionary of the call.
2. A provider: a `Callable` registered with `register_provider()`, called on every insertion (main thread only).
3. A value set with `set_value()`.
4. The `TextInsertionValues` resources, higher priority first.

`{player_name}` inserts the value, `{player_name:upper}` passes it through a modifier, and `{item:t:upper}` chains modifiers from left to right. Write `{{` and `}}` for a literal brace. A placeholder without a value, such as `{nobody}`, stays as written; debug builds warn once per name.

Built-in modifiers: `t` (translate the value as a key, with the [Text Localization](Text-Localization) catalogs if they have it), `upper`, `lower`, `capitalize`, `number` (thousands separators of the current locale) and `f` (insert placeholders inside the value, at most 4 levels). Values are never expanded without `f`.

## Using the API

Insert with the values above, then register a provider for `player_name`: from then on the provider wins over the resource. A text is parsed once into a `TextInsertionTemplate`; `insert()` caches up to 256 parsed texts, and `parse()` gives you a template to keep.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	# The values come from text_values.tres (Project Settings > Default Values).
	print(TextInsertionServer.insert("Welcome to {game_name}, {player_name}!"))  # Welcome to Ashfall, Traveler!

	# Values of one call.
	print(TextInsertionServer.insert("{count} enemies left", { "count": 3 }))  # 3 enemies left

	# A provider is asked on every insertion and wins over the resource.
	TextInsertionServer.register_provider(&"player_name", func(): return "Mara")
	print(TextInsertionServer.insert("Greetings, {player_name:upper}!"))  # Greetings, MARA!

	# Parse once, insert often.
	var template := TextInsertionServer.parse("Level cap: {max_level:number}")
	print(TextInsertionServer.insert_template(template))  # Level cap: 50
	print(template.has_name(&"max_level"))  # true
```
**C#**
```csharp
using Godot;
using Godot.Collections;

public partial class InsertionDemo : Node
{
    public override void _Ready()
    {
        // The values come from text_values.tres (Project Settings > Default Values).
        GD.Print(TextInsertionServer.Insert("Welcome to {game_name}, {player_name}!")); // Welcome to Ashfall, Traveler!

        // Values of one call.
        GD.Print(TextInsertionServer.Insert("{count} enemies left", new Dictionary { { "count", 3 } })); // 3 enemies left

        // A provider is asked on every insertion and wins over the resource.
        TextInsertionServer.RegisterProvider("player_name", Callable.From(() => "Mara"));
        GD.Print(TextInsertionServer.Insert("Greetings, {player_name:upper}!")); // Greetings, MARA!

        // Parse once, insert often.
        TextInsertionTemplate template = TextInsertionServer.Parse("Level cap: {max_level:number}");
        GD.Print(TextInsertionServer.InsertTemplate(template)); // Level cap: 50
        GD.Print(template.HasName("max_level")); // True
    }
}
```
**C++ (GDExtension)**

godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it, so the C++ examples use `call()`.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/ref_counted.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class InsertionDemo : public Node {
	GDCLASS(InsertionDemo, Node)

protected:
	static void _bind_methods() {}

public:
	String get_player_name() const { return "Mara"; }

	void _ready() override {
		Variant texts = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
		// The values come from text_values.tres (Project Settings > Default Values).
		UtilityFunctions::print(texts.call("insert", "Welcome to {game_name}, {player_name}!")); // Welcome to Ashfall, Traveler!

		// Values of one call.
		Dictionary args;
		args["count"] = 3;
		UtilityFunctions::print(texts.call("insert", "{count} enemies left", args)); // 3 enemies left

		// A provider is asked on every insertion and wins over the resource.
		texts.call("register_provider", StringName("player_name"), callable_mp(this, &InsertionDemo::get_player_name));
		UtilityFunctions::print(texts.call("insert", "Greetings, {player_name:upper}!")); // Greetings, MARA!

		// Parse once, insert often.
		Ref<RefCounted> tmpl = texts.call("parse", "Level cap: {max_level:number}");
		UtilityFunctions::print(texts.call("insert_template", tmpl)); // Level cap: 50
	}
};
```

`set_value(name, value)` and `add_values(resource)` add values from code; `remove_value()`, `remove_values()` and `unregister_provider()` take them away again.

## A greeting with the player's name

The player types a name in a `LineEdit`, and a label greets them at once. The name lives in an autoload that registers itself as the provider for `player_name`; before that, `text_values.tres` gives `Traveler`.

1. Add the `PlayerProfile` script below as an autoload named `PlayerProfile`.
2. Add a `Label` with the `NameGreeting` script.
3. Connect the `text_submitted` signal of your `LineEdit` to a method that sets `PlayerProfile.player_name = new_text`.

**GDScript**
```gdscript
# player_profile.gd, autoload "PlayerProfile"
extends Node

var player_name := "":
	set(value):
		player_name = value
		if not TextInsertionServer.has_provider(&"player_name"):
			# From now on {player_name} comes from here.
			TextInsertionServer.register_provider(&"player_name", func(): return player_name)
		TextInsertionServer.notify_changed(&"player_name")
```
```gdscript
# name_greeting.gd
class_name NameGreeting
extends Label

var _template := TextInsertionServer.parse("Greetings, {player_name}!")

func _ready() -> void:
	TextInsertionServer.value_changed.connect(_on_value_changed)
	TextInsertionServer.values_changed.connect(_refresh)
	_refresh()  # "Greetings, Traveler!"

func _on_value_changed(value_name: StringName) -> void:
	# Only names this text uses.
	if _template.has_name(value_name):
		_refresh()

func _refresh() -> void:
	text = TextInsertionServer.insert_template(_template)  # "Greetings, Mara!" after the name was entered
```
**C#**
```csharp
using Godot;

// PlayerProfile.cs, autoload "PlayerProfile"
public partial class PlayerProfile : Node
{
    private string _playerName = "";

    public string PlayerName
    {
        get => _playerName;
        set
        {
            _playerName = value;
            if (!TextInsertionServer.HasProvider("player_name"))
            {
                // From now on {player_name} comes from here.
                TextInsertionServer.RegisterProvider("player_name", Callable.From(() => _playerName));
            }
            TextInsertionServer.NotifyChanged("player_name");
        }
    }
}
```
```csharp
using Godot;

// NameGreeting.cs
[GlobalClass]
public partial class NameGreeting : Label
{
    private readonly TextInsertionTemplate _template = TextInsertionServer.Parse("Greetings, {player_name}!");

    public override void _Ready()
    {
        TextInsertionServer.ValueChanged += OnValueChanged;
        TextInsertionServer.ValuesChanged += Refresh;
        Refresh(); // "Greetings, Traveler!"
    }

    public override void _ExitTree()
    {
        TextInsertionServer.ValueChanged -= OnValueChanged;
        TextInsertionServer.ValuesChanged -= Refresh;
    }

    private void OnValueChanged(StringName valueName)
    {
        // Only names this text uses.
        if (_template.HasName(valueName))
        {
            Refresh();
        }
    }

    private void Refresh() => Text = TextInsertionServer.InsertTemplate(_template);
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(NameGreeting);`. The provider works the same way with `callable_mp()` to a getter of your profile class.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/label.hpp>
#include <godot_cpp/classes/ref_counted.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class NameGreeting : public Label {
	GDCLASS(NameGreeting, Label)

	Variant texts;
	Ref<RefCounted> tmpl;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		texts = Engine::get_singleton()->call("get_singleton", "TextInsertionServer");
		tmpl = texts.call("parse", "Greetings, {player_name}!");
		texts.call("connect", "value_changed", callable_mp(this, &NameGreeting::on_value_changed));
		texts.call("connect", "values_changed", callable_mp(this, &NameGreeting::refresh));
		refresh(); // "Greetings, Traveler!"
	}

	void on_value_changed(const StringName &p_name) {
		// Only names this text uses.
		if (bool(tmpl->call("has_name", p_name))) {
			refresh();
		}
	}

	void refresh() {
		set_text(texts.call("insert_template", tmpl));
	}
};
```

In a translated game the text `Greetings, {player_name}!` comes from a catalog instead: [Text Localization](Text-Localization#the-greeting-in-the-players-language).

## Further

### Modifiers of your own

`register_modifier(name, callable)` adds a modifier: it gets the value and returns the new one. The built-in names can't be replaced.

```gdscript
func to_roman(number: int) -> String:
	var numerals: Array[String] = ["", "I", "II", "III", "IV", "V"]
	return numerals[number]

TextInsertionServer.register_modifier(&"roman", func(value): return to_roman(int(value)))
print(TextInsertionServer.insert("Chapter {chapter:roman}", { "chapter": 4 }))  # Chapter IV
```

### RichTextLabel

A player name like `[b]Mara` would turn bold in a `RichTextLabel`. Pass `TextInsertionServer.ESCAPE_BBCODE` as the third argument of `insert()` to escape the brackets of inserted values; the tags of the text itself stay. **Escape BBCode** in the project settings makes it the default (`ESCAPE_DEFAULT`).

### Performance

`insert_template()` looks each name up in hash maps (args, providers, values, resources) and joins the parts into one string sized up front; `insert()` adds one cache lookup of the text. Per call in an editor build:

| Call | Time |
|---|---|
| `insert_template()` (GDScript) | 335 ns |
| `String.format()` (GDScript) | 875 ns |
| `insert_template()` (C#) | 616 ns |

### Platforms

All platforms, including the Web export: string code only, no threads or files of its own. Values resources load from `res://`, the PCK or `user://`.

### Limitations

- Providers are only called on the main thread; an insertion on another thread uses the other sources.
- `number` groups by thousands with a small table of separators per language; other grouping styles (for example Indian 2-2-3) are not supported.
- The project settings are read on the first use of the server.
- No preview of a sample text in the Inspector yet (#346).

Class reference: [TextInsertionServer](Class-TextInsertionServer), [TextInsertionValues](Class-TextInsertionValues), [TextInsertionTemplate](Class-TextInsertionTemplate).

Test project: [`text-insertion`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/text-insertion), with the example data of this page and runnable Example scenes in GDScript and C#.

Issues: #339 (decision), #342

## Measurements

Editor build (optimized, debug checks on), Ryzen 9 9900X, Windows; text with three placeholders (`"Hello {name}, you have {gold} gold and {items} items."`).

| Call | ns per call |
|---|---|
| GDScript `TextInsertionServer.insert_template()` (parsed once) | **335** |
| GDScript `String.format()` with the same dictionary | 875 |
| C# `TextInsertionServer.InsertTemplate()` | 616 |
| `TextLocalizationServer.translate()` with an args dictionary (text without placeholders, argument handling only) | 233–393 |

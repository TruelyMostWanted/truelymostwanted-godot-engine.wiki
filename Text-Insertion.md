# Text Insertion

Texts in a game contain values that change: the player's name, the gold in the inventory, a translated item name. `TextInsertionServer` fills placeholders like `{player}` or `{gold:number}` in any text, from call arguments, providers, values and inspector-edited resources, and tells bound texts when a value changed.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Greet the player from an NPC](#greet-the-player-from-an-npc)<br>
3\. [Show the gold of the inventory with a provider](#show-the-gold-of-the-inventory-with-a-provider)<br>
4\. [Translate an item name](#translate-an-item-name)<br>
5\. [Keep values in a resource](#keep-values-in-a-resource)<br>
6\. [Refresh a label only when its values change](#refresh-a-label-only-when-its-values-change)<br>
7\. [Add a modifier](#add-a-modifier)<br>
8\. [Escape values for RichTextLabel](#escape-values-for-richtextlabel)<br>
9\. [Further](#further)<br>
&emsp;9.1\. [Reference](#reference)<br>
&emsp;9.2\. [Performance](#performance)<br>
&emsp;9.3\. [Platforms](#platforms)<br>
&emsp;9.4\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`TextInsertionServer.insert(text, args)` replaces each `{name}` with the first value it finds, in this order:

1. `args`, the dictionary of the call.
2. A provider: a `Callable` registered with `register_provider(name, callable)`, called on every insertion (main thread only).
3. A value set with `set_value(name, value)`.
4. `TextInsertionValues` resources added with `add_values()`, higher `priority` first; with equal priority, the resource added later wins.

A text is parsed once into a `TextInsertionTemplate` (literal parts and placeholders). `insert()` keeps up to 256 parsed texts in a cache; `parse()` returns a template to keep, and `insert_template()` then only looks up values and joins the parts. A text without braces is returned as it is.

Syntax:

| Text | Result |
|---|---|
| `{name}` | the value |
| `{name:upper}` | the value through a modifier |
| `{item:t:upper}` | modifiers chained from left to right |
| `{{` and `}}` | a literal `{` and `}` |
| `{nobody}` without a value | stays as written, warning once per name (debug builds) |

Built-in modifiers: `t` (translate the value as a key), `upper`, `lower`, `capitalize`, `number` (thousands separators of the current locale), `f` (insert placeholders inside the value, at most 4 levels). Values are never expanded without `f`.

Full API: [TextInsertionServer](Class-TextInsertionServer), [TextInsertionValues](Class-TextInsertionValues), [TextInsertionTemplate](Class-TextInsertionTemplate).

## Greet the player from an NPC

Pass the values of one call as `args`. Keys can be `String` or `StringName`.

**GDScript**
```gdscript
var line := TextInsertionServer.insert("Welcome to {town}, {player}!", { "town": "Ashford", "player": player_name })
```

**C#**
```csharp
string line = TextInsertionServer.Insert("Welcome to {town}, {player}!",
    new Godot.Collections.Dictionary { { "town", "Ashford" }, { "player", playerName } });
```

**C++ (GDExtension)**
```cpp
Dictionary args;
args["town"] = "Ashford";
args["player"] = player_name;
String line = TextInsertionServer::get_singleton()->insert("Welcome to {town}, {player}!", args);
```

For a value that is the same in every text, set it once: `TextInsertionServer.set_value(&"player", "Mara")`.

## Show the gold of the inventory with a provider

A provider returns the current value on every insertion, so the text never shows an old number. Call `notify_changed()` when the value changes, so bound texts refresh.

**GDScript**
```gdscript
func _ready() -> void:
	TextInsertionServer.register_provider(&"gold", func(): return inventory.gold)
	inventory.gold_changed.connect(func(): TextInsertionServer.notify_changed(&"gold"))

func get_status() -> String:
	return TextInsertionServer.insert("You have {gold:number} gold.") # "You have 1,250 gold."
```

**C#**
```csharp
public override void _Ready()
{
    TextInsertionServer.RegisterProvider("gold", Callable.From(() => _inventory.Gold));
    _inventory.GoldChanged += () => TextInsertionServer.NotifyChanged("gold");
}

public string GetStatus() => TextInsertionServer.Insert("You have {gold:number} gold.");
```

**C++ (GDExtension)**
```cpp
TextInsertionServer *texts = TextInsertionServer::get_singleton();
texts->register_provider("gold", callable_mp(inventory, &Inventory::get_gold));
String status = texts->insert("You have {gold:number} gold.");
```

Remove a provider with `unregister_provider()` when its object goes away.

## Translate an item name

`{item:t}` translates the value as a key with the translations of the project. The template itself can be a translated text.

**GDScript**
```gdscript
var text := TextInsertionServer.insert(tr("FOUND_ITEM"), { "item": "ITEM_SWORD" })
# FOUND_ITEM = "You found a {item:t}!" -> "You found a Sword!"
```

**C#**
```csharp
string text = TextInsertionServer.Insert(Tr("FOUND_ITEM"), new Godot.Collections.Dictionary { { "item", "ITEM_SWORD" } });
```

**C++ (GDExtension)**
```cpp
Dictionary args;
args["item"] = "ITEM_SWORD";
String text = TextInsertionServer::get_singleton()->insert(TranslationServer::get_singleton()->translate("FOUND_ITEM"), args);
```

## Keep values in a resource

Create a `TextInsertionValues` resource in the FileSystem dock (New Resource), edit `values` in the inspector as a table of names and values, set `priority` and save it as `.tres`. List it in **Project Settings > Internationalization > Text Insertion > Default Values** to add it on the first use of the server, or add it in code. A DLC or mod adds its own resource with a higher priority to override names.

**GDScript**
```gdscript
var dlc_values := load("res://dlc/text_values.tres") as TextInsertionValues
TextInsertionServer.add_values(dlc_values)

# Values from a JSON file.
var from_json := TextInsertionValues.new()
from_json.values = JSON.parse_string(FileAccess.get_file_as_string("res://data/names.json"))
TextInsertionServer.add_values(from_json)
```

**C#**
```csharp
var dlcValues = GD.Load<TextInsertionValues>("res://dlc/text_values.tres");
TextInsertionServer.AddValues(dlcValues);
```

**C++ (GDExtension)**
```cpp
Ref<TextInsertionValues> dlc_values = ResourceLoader::get_singleton()->load("res://dlc/text_values.tres");
TextInsertionServer::get_singleton()->add_values(dlc_values);
```

Changes to an added resource (values or priority) apply at once and emit `values_changed`.

## Refresh a label only when its values change

A template knows its names. Insert again only when one of them changed.

**GDScript**
```gdscript
extends Label

var _template := TextInsertionServer.parse("{player}: {gold:number} gold")

func _ready() -> void:
	TextInsertionServer.value_changed.connect(_on_value_changed)
	TextInsertionServer.values_changed.connect(_refresh)
	_refresh()

func _on_value_changed(value_name: StringName) -> void:
	if _template.has_name(value_name):
		_refresh()

func _refresh() -> void:
	text = TextInsertionServer.insert_template(_template)
```

**C#**
```csharp
public partial class GoldLabel : Label
{
    private readonly TextInsertionTemplate _template = TextInsertionServer.Parse("{player}: {gold:number} gold");

    public override void _Ready()
    {
        TextInsertionServer.ValueChanged += valueName =>
        {
            if (_template.HasName(valueName))
            {
                Refresh();
            }
        };
        TextInsertionServer.ValuesChanged += Refresh;
        Refresh();
    }

    private void Refresh() => Text = TextInsertionServer.InsertTemplate(_template);
}
```

**C++ (GDExtension)**
```cpp
Ref<TextInsertionTemplate> tmpl = TextInsertionServer::get_singleton()->parse("{player}: {gold:number} gold");
label->set_text(TextInsertionServer::get_singleton()->insert_template(tmpl));
```

## Add a modifier

A modifier gets the value and returns the new value. The built-in names cannot be replaced.

**GDScript**
```gdscript
TextInsertionServer.register_modifier(&"roman", func(value): return to_roman(int(value)))
TextInsertionServer.insert("Chapter {chapter:roman}", { "chapter": 4 }) # "Chapter IV"
```

**C#**
```csharp
TextInsertionServer.RegisterModifier("roman", Callable.From((Variant value) => ToRoman(value.AsInt32())));
```

**C++ (GDExtension)**
```cpp
TextInsertionServer::get_singleton()->register_modifier("roman", callable_mp_static(&to_roman));
```

## Escape values for RichTextLabel

A player name like `[b]Mara` would become bold text in a `RichTextLabel`. With `ESCAPE_BBCODE`, the brackets of inserted values are escaped; the tags of the template stay.

**GDScript**
```gdscript
rich_label.text = TextInsertionServer.insert("[b]{player}[/b] joined", { "player": name }, TextInsertionServer.ESCAPE_BBCODE)
```

**C#**
```csharp
richLabel.Text = TextInsertionServer.Insert("[b]{player}[/b] joined",
    new Godot.Collections.Dictionary { { "player", name } }, TextInsertionServer.Escape.Bbcode);
```

**C++ (GDExtension)**
```cpp
rich_label->set_text(TextInsertionServer::get_singleton()->insert("[b]{player}[/b] joined", args, TextInsertionServer::ESCAPE_BBCODE));
```

**Project Settings > Internationalization > Text Insertion > Escape BBCode** makes it the default (`ESCAPE_DEFAULT`).

## Further

### Reference

| Call | Does |
|---|---|
| `insert(text, args, escape)` | Text with placeholders replaced; parsed texts are cached (256). |
| `parse(text)` | `TextInsertionTemplate` to insert many times with `insert_template()`. |
| `register_provider(name, callable)` | Value from a `Callable` on every insertion (main thread). |
| `set_value(name, value)` | Value for all texts; `get_value()`, `has_value()`, `remove_value()`. |
| `add_values(resource)` | `TextInsertionValues` by priority; `remove_values()`. |
| `register_modifier(name, callable)` | Own modifier; built-in `t`, `upper`, `lower`, `capitalize`, `number`, `f`. |
| `notify_changed(name)` | Emits `value_changed(name)`. |
| `value_changed(name)`, `values_changed()` | Signals for bound texts, always on the main thread. |

Project settings under `internationalization/text_insertion/`:

| Setting | Default | Does |
|---|---|---|
| `default_values` | `[]` | `TextInsertionValues` paths added on first use. |
| `warn_missing_values` | `true` | Warning once per missing name or unknown modifier (debug builds). |
| `escape_bbcode` | `false` | Default of `ESCAPE_DEFAULT`. |

### Performance

`insert_template()` looks up each name in hash maps (args, providers, values, resources) and appends the parts to one result string sized up front. `insert()` adds one hash lookup of the text in the cache. Measured per call in an editor build:

| Call | Time |
|---|---|
| `insert_template()` (GDScript) | 335 ns |
| `String.format()` (GDScript) | 875 ns |
| `insert_template()` (C#) | 616 ns |

### Platforms

All platforms, including the Web export: string code only, no threads or files of its own. Resources load from `res://`, the PCK or `user://`.

### Limitations

- Providers are only called on the main thread; an insertion on another thread uses the other sources.
- `number` groups by thousands with a small table of separators per language (`,`/`.`, `.`/`,`, no-break space/`,`); other grouping styles (for example Indian 2-2-3) are not supported. Native digits come from `TranslationServer.format_number()`.
- `t` uses `TranslationServer.translate()`; plural and context selection come with the text localization server (#343).
- The project settings are read on the first use of the server.
- No preview of a sample text in the inspector yet (#346).

Issues: #339 (decision), #342

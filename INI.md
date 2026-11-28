# INI

INI is the format for flat settings that people edit by hand: `[section]` headers, `key=value` lines and `;` or `#` comments. A `.ini` file in your project loads as an `INI` resource, with the `ConfigFile` API on top. For the other text formats, see [Text Serialization](Text-Serialization); to check a file against a list of fields, see [Data Schemas](Data-Schemas).

To follow along, open the folder [`ini`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/ini) of the test project: `resources/settings.ini` is the file of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [The data](#the-data)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Settings a launcher can edit](#settings-a-launcher-can-edit)<br>
6\. [Save your own resource as INI](#save-your-own-resource-as-ini)<br>
7\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click `settings.ini` in the FileSystem dock: it opens in the script editor with INI highlighting. Parse errors are checked while you type; the line is marked and the status line shows the message.

![settings.ini in the script editor: a comment, the sections video and audio with highlighted keys and values](images/INI/text-ini.png)

Select the file once instead, and the Inspector shows the summary `INI: 2 sections, 6 keys`, the parse status and a tree with one `Dictionary` per section. The Type column shows that `width` is an `int`, `vsync` a `bool`, `music` a `float` and `device` a `String`. More in [Data File Inspector](Data-File-Inspector).

![Inspector of settings.ini: summary INI: 2 sections, 6 keys, and a tree with the sections video and audio opened to their typed values](images/INI/insp-ini.png)

The Inspector only shows the data; edit the file as text, which keeps its comments. **Raw Properties** shows the default `data` editor again, and an edit there drops the comment on the next save.

## The data

`INI` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is a `Dictionary` of sections, each a `Dictionary` of keys; keys before the first header are in the section `""`. A section that appears twice is merged. On top of `data`, `INI` has the `ConfigFile` methods (`get_value()`, `set_value()`, `get_sections()`, `has_section_key()`, `erase_section()`, `load_encrypted()`, `save_encrypted()`, ...), so code written for `ConfigFile` works with few changes. In C#, the class is called `Ini`.

`.cfg` files load as `INI` too, and a new `INI` resource can be saved as `.ini` or `.cfg`. Godot's own `export_presets.cfg` and `override.cfg` are not listed as `INI` resources in the editor; `project.godot` and `.import` files are not `.cfg` files and stay with `ConfigFile`. Convert between the two classes with `to_config_file()` and `from_config_file()`.

## The file

The `settings.ini` of this page:

```ini
; Game settings, edited by hand or by a launcher
[video]
width=1280
height=720
vsync=true

[audio]
music=0.8
sfx=0.6
device="Speakers"
```

Values come in two styles. **Godot Variant** is the `ConfigFile` syntax: strings are quoted, other types use their constructor (`size=Vector2i(1280, 720)`). **Plain** values are what other tools expect (`device=Speakers`, `size=1280, 720`). Reading understands both: text that is not a number, a boolean, `null` or Godot syntax is a `String`.

The style that is written is set per file with `options.ini_value_style`, or for the project in **Project Settings > Filesystem > Resources > Text Formats > Ini Value Style** (`filesystem/resources/text_formats/ini_value_style`, default **Godot Variant**). The old bool `ini_plain_values` is still read from an old `project.godot` while the new setting is at its default.

## Using the API

Read values with a default, change them and save. The instance methods `load(path)` and `save(path)` work like `ConfigFile`, without the resource cache: use them for `user://`. `load()` of a `res://` file returns the cached, shared resource, so change a copy.

**GDScript**
```gdscript
var settings := load("res://ini/resources/settings.ini") as INI
print(settings.get_value("video", "width", 1280)) # Prints 1280
print(settings.get_sections()) # Prints ["video", "audio"]

var mine := INI.new()
mine.from_config_file(settings.to_config_file()) # A copy, not the cached resource.
mine.set_value("audio", "music", 0.5)
mine.save("user://settings.ini")
```

**C#**
```csharp
var settings = GD.Load<Ini>("res://ini/resources/settings.ini");
GD.Print(settings.GetValue("video", "width", 1280)); // Prints 1280
GD.Print(settings.GetSections()); // Prints ["video", "audio"]

var mine = new Ini();
mine.FromConfigFile(settings.ToConfigFile()); // A copy, not the cached resource.
mine.SetValue("audio", "music", 0.5);
mine.Save("user://settings.ini");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/ini.hpp>
#include <godot_cpp/classes/resource_loader.hpp>

Ref<INI> settings = ResourceLoader::get_singleton()->load("res://ini/resources/settings.ini");
UtilityFunctions::print(settings->get_value("video", "width", 1280)); // Prints 1280
UtilityFunctions::print(settings->get_sections()); // Prints ["video", "audio"]

Ref<INI> mine;
mine.instantiate();
mine->from_config_file(settings->to_config_file()); // A copy, not the cached resource.
mine->set_value("audio", "music", 0.5);
mine->save("user://settings.ini");
```

`set_value()` with `null` erases the key, and an emptied section with it, as in `ConfigFile`. For text you already have, `INI.parse_string(text)` returns the sections; `parse(text)` on an instance returns an error code, and `get_error_line()` and `get_error_message()` say what is wrong (`[video` gives `Line 1: ']' expected.`).

## Settings a launcher can edit

The game reads `user://settings.ini` at start, falls back to the shipped file, applies the video section and writes plain values back, so a launcher or a player with a text editor can change them.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var settings := INI.new()
	if settings.load("user://settings.ini") != OK:
		settings.parse(FileAccess.get_file_as_string("res://ini/resources/settings.ini"))

	get_window().size = Vector2i(settings.get_value("video", "width", 1280), settings.get_value("video", "height", 720))
	var vsync: bool = settings.get_value("video", "vsync", true)
	DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_ENABLED if vsync else DisplayServer.VSYNC_DISABLED)

	var plain := SerializerOptions.new()
	plain.ini_value_style = SerializerOptions.INI_VALUE_STYLE_PLAIN
	settings.options = plain
	settings.save("user://settings.ini") # device=Speakers, without quotes
```

**C#**
```csharp
using Godot;

public partial class SettingsLoader : Node
{
    public override void _Ready()
    {
        var settings = new Ini();
        if (settings.Load("user://settings.ini") != Error.Ok)
            settings.Parse(FileAccess.GetFileAsString("res://ini/resources/settings.ini"));

        GetWindow().Size = new Vector2I((int)settings.GetValue("video", "width", 1280), (int)settings.GetValue("video", "height", 720));
        bool vsync = (bool)settings.GetValue("video", "vsync", true);
        DisplayServer.WindowSetVsyncMode(vsync ? DisplayServer.VSyncMode.Enabled : DisplayServer.VSyncMode.Disabled);

        settings.Options = new SerializerOptions { IniValueStyle = SerializerOptions.IniValueStyleEnum.Plain };
        settings.Save("user://settings.ini"); // device=Speakers, without quotes
    }
}
```

**C++ (GDExtension)**
```cpp
void SettingsLoader::_ready() {
	Ref<INI> settings;
	settings.instantiate();
	if (settings->load("user://settings.ini") != OK) {
		settings->parse(FileAccess::get_file_as_string("res://ini/resources/settings.ini"));
	}

	get_window()->set_size(Vector2i(settings->get_value("video", "width", 1280), settings->get_value("video", "height", 720)));
	bool vsync = settings->get_value("video", "vsync", true);
	DisplayServer::get_singleton()->window_set_vsync_mode(vsync ? DisplayServer::VSYNC_ENABLED : DisplayServer::VSYNC_DISABLED);

	Ref<SerializerOptions> plain;
	plain.instantiate();
	plain->set_ini_value_style(SerializerOptions::INI_VALUE_STYLE_PLAIN);
	settings->set_options(plain);
	settings->save("user://settings.ini"); // device=Speakers, without quotes
}
```

For the engine's own player settings (window, audio, input), the [settings servers](Settings-Servers) already do this; use `INI` for files of your own.

## Save your own resource as INI

Any `Resource` can be saved as INI: one section per resource (`[root]`, `[root/audio]` for a nested resource, `[root/entries/0]` for an array element) and a `$type` marker, so the file loads back as your class, not as `INI`.

**GDScript**
```gdscript
ResourceSaver.save(sword, "user://sword.ini") # sword is an Item (class_name Item extends Resource)
var loaded := load("user://sword.ini") as Item

var text := INI.serialize(sword)
var copy := INI.deserialize(text) as Item
```

**C#**
```csharp
ResourceSaver.Save(sword, "user://sword.ini");
var loaded = GD.Load<Item>("user://sword.ini");

string text = Ini.Serialize(sword);
var copy = (Item)Ini.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(sword, "user://sword.ini");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.ini");

String text = INI::serialize(sword);
Ref<Item> copy = INI::deserialize(text);
```

`user://sword.ini` (the `Item` class is in [Text Serialization](Text-Serialization#compare-the-formats)):

```ini
[root]
$type="Item"
$format_version=1
name="Sword"
count=1
weight=0.5
rarity="Epic"
offset=Vector2(0.5, -2)
code="007"
```

A hand-written file needs only the keys that differ, under `[root]`. Without `$type` it loads as `INI`; pass the class name as type hint to get your resource: `ResourceLoader.load(path, "Item")`. With plain values, `INI.serialize(sword, options)` writes `name=Sword` and `offset=0.5, -2.0`, but keeps `code="007"` quoted, because without quotes it would be read back as a number.

## Further

- **Limits:** two levels only (section and key); deeper data becomes many sections. Comments and layout survive a save only while `data` is unchanged and the text was kept: the editor keeps it, exported games don't (less memory).
- **Platforms:** all, including the Web export: pure parsing code, no threads. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web).
- **Related:** [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html), [Settings Servers](Settings-Servers), [Data Schemas](Data-Schemas) (check every section of a file), [Text Serialization](Text-Serialization).
- Edit an INI file as a table: [INI Dock](INI-Dock)
- Class reference: [INI](Class-INI), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer).
- Test project: [`ini`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/ini)

Issues: #5, #73, #268, #424

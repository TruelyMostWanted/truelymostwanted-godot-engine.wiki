# TOML

TOML is a configuration format with typed values, tables and comments: server settings, mod descriptions, build configuration. A `.toml` file in your project loads as a `TOML` resource. The format comes from the `toml` module, which is part of every build unless it is turned off. For the other text formats, see [Text Serialization](Text-Serialization).

To follow along, open the folder [`toml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/toml) of the test project: `resources/server.toml` is the file of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [The data](#the-data)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Start a server from its file](#start-a-server-from-its-file)<br>
6\. [Save your own resource as TOML](#save-your-own-resource-as-toml)<br>
7\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click `server.toml` in the FileSystem dock: it opens in the script editor with TOML highlighting for tables, keys, strings and comments. Parse errors are checked while you type; the line is marked and the status line shows the message.

![server.toml in the script editor: a title, the tables server and server.limits and two maps array-of-tables entries](images/TOML/text-toml.png)

Select the file once instead, and the Inspector shows the summary `TOML: Dictionary, 3 keys`, the parse status and a tree with the columns Key, Type and Value: tables are nested dictionaries, `[[maps]]` is an `Array` of dictionaries, and every value keeps its TOML type. More in [Data File Inspector](Data-File-Inspector).

![Inspector of server.toml: summary TOML: Dictionary, 3 keys, and a tree with title, server opened to port, public and limits, and maps (Array, 2 items)](images/TOML/insp-toml.png)

## The data

`TOML` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is a `Dictionary` whose keys keep the order of the file; tables become nested dictionaries, arrays and arrays of tables become arrays. All of TOML 1.0 is read. Dates and times have no `Variant` type and stay `String`s, as written.

On top of `data`, `TOML` addresses tables by a dotted path: `get_value("server.limits", "players")`, `set_value()`, `has_table()`, `get_tables()`, `get_table_keys()`, `erase_table()`. The empty path `""` is the root table. In C#, the class is called `Toml`.

## The file

The `server.toml` of this page:

```toml
# Server configuration
title = "Arena"

[server]
port = 8080
public = true

[server.limits]
players = 16
tick_rate = 30.0

[[maps]]
name = "Forest"
rounds = 3

[[maps]]
name = "Desert"
rounds = 5
```

When `TOML` writes data, the plain keys of a table come first, then its sub-tables and arrays of tables, because TOML allows no key of a table after the header of one of its sub-tables. TOML has no `null`; it is written as `""`.

## Using the API

**GDScript**
```gdscript
var config := load("res://toml/resources/server.toml") as TOML
print(config.get_value("server", "port")) # Prints 8080
print(config.get_value("server.limits", "players")) # Prints 16
for map in config.data["maps"]:
	print(map["name"], ": ", map["rounds"], " rounds")

var mine := TOML.new()
mine.parse(config.encode_to_text()) # A copy, not the cached resource.
mine.set_value("server.limits", "players", 32)
mine.save("user://server.toml")
```

**C#**
```csharp
var config = GD.Load<Toml>("res://toml/resources/server.toml");
GD.Print(config.GetValue("server", "port")); // Prints 8080
GD.Print(config.GetValue("server.limits", "players")); // Prints 16
foreach (var map in config.Data.AsGodotDictionary()["maps"].AsGodotArray())
    GD.Print(map.AsGodotDictionary()["name"], ": ", map.AsGodotDictionary()["rounds"], " rounds");

var mine = new Toml();
mine.Parse(config.EncodeToText()); // A copy, not the cached resource.
mine.SetValue("server.limits", "players", 32);
mine.Save("user://server.toml");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/toml.hpp>

Ref<TOML> config = ResourceLoader::get_singleton()->load("res://toml/resources/server.toml");
UtilityFunctions::print(config->get_value("server", "port")); // Prints 8080
UtilityFunctions::print(config->get_value("server.limits", "players")); // Prints 16

Ref<TOML> mine;
mine.instantiate();
mine->parse(config->encode_to_text()); // A copy, not the cached resource.
mine->set_value("server.limits", "players", 32);
mine->save("user://server.toml");
```

A table name that contains `.` or `\` is escaped with `\` in the path (`"a\.b"` is the one table `a.b`). `get_error_line()`, `get_error_column()` and `get_error_message()` say what is wrong after a failed `parse()`.

## Start a server from its file

A dedicated server reads its port and limits, and lets an admin override them with a file next to the executable.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var config := TOML.new()
	if config.load(OS.get_executable_path().get_base_dir().path_join("server.toml")) != OK:
		config.parse(FileAccess.get_file_as_string("res://toml/resources/server.toml"))

	var peer := ENetMultiplayerPeer.new()
	var port: int = config.get_value("server", "port", 8080)
	var players: int = config.get_value("server.limits", "players", 16)
	peer.create_server(port, players)
	multiplayer.multiplayer_peer = peer
	Engine.physics_ticks_per_second = int(config.get_value("server.limits", "tick_rate", 30.0))
```

**C#**
```csharp
using Godot;

public partial class Server : Node
{
    public override void _Ready()
    {
        var config = new Toml();
        if (config.Load(OS.GetExecutablePath().GetBaseDir().PathJoin("server.toml")) != Error.Ok)
            config.Parse(FileAccess.GetFileAsString("res://toml/resources/server.toml"));

        var peer = new ENetMultiplayerPeer();
        peer.CreateServer((int)config.GetValue("server", "port", 8080), (int)config.GetValue("server.limits", "players", 16));
        Multiplayer.MultiplayerPeer = peer;
        Engine.PhysicsTicksPerSecond = (int)(double)config.GetValue("server.limits", "tick_rate", 30.0);
    }
}
```

**C++ (GDExtension)**
```cpp
void Server::_ready() {
	Ref<TOML> config;
	config.instantiate();
	if (config->load(OS::get_singleton()->get_executable_path().get_base_dir().path_join("server.toml")) != OK) {
		config->parse(FileAccess::get_file_as_string("res://toml/resources/server.toml"));
	}

	Ref<ENetMultiplayerPeer> peer;
	peer.instantiate();
	peer->create_server(config->get_value("server", "port", 8080), config->get_value("server.limits", "players", 16));
	get_multiplayer()->set_multiplayer_peer(peer);
	Engine::get_singleton()->set_physics_ticks_per_second(int(double(config->get_value("server.limits", "tick_rate", 30.0))));
}
```

## Save your own resource as TOML

Any `Resource` can be saved as TOML, with `"$type"` and `"$format_version"` keys first. Nested resources are sub-tables (`[audio]`), arrays of resources are arrays of tables (`[[profiles]]`). Such a file loads back as your class, not as `TOML`.

**GDScript**
```gdscript
ResourceSaver.save(settings, "user://settings.toml") # settings is a GameSettings (class_name GameSettings extends Resource)
var loaded := load("user://settings.toml") as GameSettings
var text := TOML.serialize(settings)
```

**C#**
```csharp
ResourceSaver.Save(settings, "user://settings.toml");
var loaded = GD.Load<GameSettings>("user://settings.toml");
string text = Toml.Serialize(settings);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(settings, "user://settings.toml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.toml");
String text = TOML::serialize(settings);
```

`user://settings.toml` for a `GameSettings` with an enum `quality`, a `Vector2i` `resolution`, a nested `audio` resource and an `Array[PlayerProfile]` named `profiles`:

```toml
"$type" = "GameSettings"
"$format_version" = 1
title = "Space Trader"
quality = "High"
resolution = [1920, 1080]
fullscreen = true

[audio]
master_volume = 1.0
music_volume = 0.5
muted = false

[[profiles]]
name = "Ann"
level = 12
```

A hand-written file needs only what differs from the defaults. Without `"$type"`, it loads as `TOML`; name the class to get yours: `ResourceLoader.load("res://config/low.toml", "GameSettings")`. When a resource is loaded, an empty string sets an object property to `null` and keeps the default of a number or `bool` property.

## Further

- **Limits:** dates and times are strings. No `null` (written as `""`). Comments survive a save only while `data` is unchanged and the text was kept (the editor keeps it, exported games don't).
- **Platforms:** all, including the Web export: pure parsing code, no threads. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web). A build with `module_toml_enabled=no` has no `TOML` class, no `.toml` loader and no TOML highlighter; check `ClassDB.class_exists("TOML")` in code that must run without it.
- **Related:** [YAML](YAML) (nested data without table headers), [INI](INI), [Data Schemas](Data-Schemas), [Text Serialization](Text-Serialization).
- Class reference: [TOML](Class-TOML), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions).
- Test project: [`toml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/toml)

Issues: #36, #93, #268, #278

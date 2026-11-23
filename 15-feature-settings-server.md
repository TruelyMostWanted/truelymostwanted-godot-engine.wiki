# Player settings with SettingsServer

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Concepts](#concepts)<br>
5\. [Writing a domain](#writing-a-domain)<br>
&emsp;5.1\. [GDScript](#gdscript)<br>
&emsp;5.2\. [C#](#c)<br>
&emsp;5.3\. [C++ (GDExtension)](#c-gdextension)<br>
6\. [Connecting settings to the engine](#connecting-settings-to-the-engine)<br>
7\. [Reading and changing values](#reading-and-changing-values)<br>
8\. [Apply modes and the options menu](#apply-modes-and-the-options-menu)<br>
9\. [Confirmation with a timeout](#confirmation-with-a-timeout)<br>
10\. [Startup phases](#startup-phases)<br>
11\. [Storage](#storage)<br>
12\. [Defaults](#defaults)<br>
13\. [Session overrides](#session-overrides)<br>
14\. [List domains](#list-domains)<br>
15\. [Project settings](#project-settings)<br>
16\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Every game needs the same code for the options menu: read a value, show it, change it, push it to the engine (volume, window mode, language), save it to a file and apply it again at the next start. In plain Godot this code is spread over `ProjectSettings`, `ConfigFile`, `AudioServer`, `DisplayServer` and the scenes, and it runs too late: the window is already created when the first script can set the window mode.

`SettingsServer` is the base class of one **domain** of settings (`audio`, `video`, `language`, `game`, ...). A domain is a `Resource` with the values as properties. The server keeps the values, pushes changes to the engine, reads the engine state back, loads and saves the file of the player, and is started by `SettingsServerManager` at the right moment while the game starts.

- **Three copies**: defaults, applied (what the engine uses) and pending (what the menu edits).
- **Immediate or manual apply**: change a slider and hear it at once, or edit first and press "Apply".
- **Confirmation with a timeout**: a new video mode is reverted automatically if the player does not confirm it.
- **File per domain**: `user://settings/<domain>.ini` (plain INI), or JSON; only values that differ from the defaults are written.
- **Startup in three phases**: values the window needs are applied before the display exists.
- **Autosave**: works on the Web and on Android, where there is no reliable exit.
- **Same API in GDScript, C# and GDExtension**; a game domain can be written in any of them.

## References

- [Class-SettingsServer](Class-SettingsServer)
- [Class-ListSettingsServer](Class-ListSettingsServer)
- [Class-SettingsServerManager](Class-SettingsServerManager)
- Text formats used for the files: [05-feature-resource-text-formats](05-feature-resource-text-formats), [Class-ResourceTextSerializer](Class-ResourceTextSerializer)
- Issue: [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15)
- Checks: [`15-feature-settings-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/15-feature-settings-server) in godot-custom-build-project

## What is not covered

- No ready-made domains here: audio, video, language and the others come with their own issues and use this base class.
- No options menu scene. The server has the signals and methods a menu needs.
- No cloud sync of the files and no per-user profiles.
- No Nodes: a settings server is an `Object` and works from the main thread only.

## Concepts

**Domain.** One settings server per topic. The name (`_get_domain()`) is the key in `SettingsServerManager` and the name of the file.

**Settings resource.** `_create_settings()` returns a `Resource`. Its stored properties (for example `@export` variables) are the settings. Hints are used: `@export_range` clamps values, `@export_enum` rejects values that are not in the list.

**Three copies.**

| Copy | Method | Meaning |
|---|---|---|
| defaults | `get_default_settings()` | what a player gets without a file: class defaults, then the engine state at startup, then an optional `res://` resource |
| applied | `get_applied_settings()` | what the engine uses now |
| pending | `get_settings()` | what `set_value()` changes; `get_dirty_values()` lists the differences to applied |

**Flow of a change.** `set_value()` changes the pending copy and emits `value_changed`. `apply()` pushes the changed values to the engine, copies pending to applied, emits `applied` and queues an autosave. In the immediate mode `set_value()` calls `apply()` itself.

## Writing a domain

A domain implements `_get_domain()` and `_create_settings()`. Optional: `_apply()` for values without a binding, `_retrieve()` to read the engine state, `_validate_value()`, `_migrate()`, `_get_format_version()`, `_get_apply_phase()` and `_is_value_supported()`.

Script domains are listed in the project setting `settings/startup/custom_servers` (**Settings > Startup > Custom Servers**). `SettingsServerManager` creates them in the scene phase, registers them and frees them when the game exits.

### GDScript

**GDScript**
```gdscript
# game_settings_resource.gd
class_name GameSettingsResource
extends Resource

@export_range(0.0, 1.0, 0.01) var music_volume := 0.8
@export_enum("Easy", "Normal", "Hard") var difficulty := 1
@export var show_hints := true
```

**GDScript**
```gdscript
# game_settings.gd, listed in settings/startup/custom_servers
extends SettingsServer

func _get_domain() -> StringName:
	return &"game"

func _get_format_version() -> int:
	return 2

func _create_settings() -> Resource:
	return GameSettingsResource.new()

func _apply(settings: Resource, names: PackedStringArray) -> void:
	if "music_volume" in names:
		var bus := AudioServer.get_bus_index("Music")
		AudioServer.set_bus_volume_db(bus, linear_to_db(settings.music_volume))

func _migrate(from_version: int, data: Dictionary) -> Dictionary:
	if from_version < 2 and data.has("volume"):  # Renamed in version 2.
		data["music_volume"] = data["volume"]
		data.erase("volume")
	return data
```

Use it anywhere in the game:

**GDScript**
```gdscript
func _on_difficulty_selected(index: int) -> void:
	var game := SettingsServerManager.get_server(&"game")
	game.set_value("difficulty", index)  # Applied and saved to user://settings/game.ini.
```

### C#

**C#**
```csharp
// GameSettingsResource.cs
[GlobalClass]
public partial class GameSettingsResource : Resource
{
    [Export(PropertyHint.Range, "0,1,0.01")] public float MusicVolume { get; set; } = 0.8f;
    [Export(PropertyHint.Enum, "Easy,Normal,Hard")] public int Difficulty { get; set; } = 1;
    [Export] public bool ShowHints { get; set; } = true;
}

// GameSettings.cs, listed in settings/startup/custom_servers
public partial class GameSettings : SettingsServer
{
    public override StringName _GetDomain() => "game";

    public override long _GetFormatVersion() => 2;

    public override Resource _CreateSettings() => new GameSettingsResource();

    public override void _Apply(Resource settings, string[] names)
    {
        if (Array.IndexOf(names, "music_volume") >= 0)
        {
            int bus = AudioServer.GetBusIndex("Music");
            AudioServer.SetBusVolumeDb(bus, Mathf.LinearToDb(((GameSettingsResource)settings).MusicVolume));
        }
    }
}

// Anywhere in the game:
var game = SettingsServerManager.GetServer("game");
game.SetValue("difficulty", 2);
```

The names of the settings are the property names as Godot stores them, in `snake_case` (`music_volume`), also in C#.

**Engine domains in C#.** A domain that is implemented in C++ and registered as an engine singleton (for example an audio domain) is used through the `Singleton` property of its static class: `AudioSettingsServer.Singleton.Apply()`. The C# generator only puts the methods of the class itself into the static class, so the methods of `SettingsServer` are reached through `Singleton`.

### C++ (GDExtension)

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/resource.hpp>
#include <godot_cpp/classes/settings_server.hpp>
#include <godot_cpp/classes/settings_server_manager.hpp>

using namespace godot;

class GameSettings : public SettingsServer {
	GDCLASS(GameSettings, SettingsServer)

protected:
	static void _bind_methods() {}

public:
	StringName _get_domain() const override { return "game"; }
	int64_t _get_format_version() const override { return 2; }

	Ref<Resource> _create_settings() const override {
		Ref<GameSettingsResource> settings; // A Resource class of your extension.
		settings.instantiate();
		return settings;
	}

	void _apply(const Ref<Resource> &p_settings, const PackedStringArray &p_names) override {
		if (p_names.has("music_volume")) {
			// Push the value to the engine.
		}
	}
};
```

The virtual methods are overridden as in the generated `settings_server.hpp`. Register the class and the instance in the initialization callback of level `MODULE_INITIALIZATION_LEVEL_SCENE`, and free the instance in the termination callback:

**C++ (GDExtension)**
```cpp
GDREGISTER_CLASS(GameSettings);
GameSettings *game = memnew(GameSettings);
SettingsServerManager::get_singleton()->register_server(game);
// A server that is registered after its startup phase is started at once.

// In the termination callback:
memdelete(game);  // It removes itself from the manager.
```

## Connecting settings to the engine

A **binding** connects a setting to a place in the engine. The server pushes the value there in `apply()` and reads it there in `retrieve()` and when it captures the defaults. Three kinds:

| Method | Target |
|---|---|
| `bind_setting_property(name, target, property)` | a property of an object (the server keeps only its instance ID) |
| `bind_setting_singleton_property(name, singleton, property)` | a property of an engine singleton, looked up when needed |
| `bind_setting_callbacks(name, setter, getter)` | two callables; the getter can be invalid |

Settings without a binding are passed to `_apply(settings, names)`. Bind in the constructor (`_init()` in GDScript).

**GDScript**
```gdscript
extends SettingsServer

func _init() -> void:
	bind_setting_singleton_property("max_fps", "Engine", "max_fps")
	bind_setting_callbacks("music_volume", _set_music_volume, _get_music_volume,
		SETTING_FLAG_NONE)
	bind_setting_singleton_property("window_mode", "DisplayServer", "window_mode",
		SETTING_FLAG_CONFIRM)

func _set_music_volume(value: float) -> void:
	AudioServer.set_bus_volume_db(AudioServer.get_bus_index("Music"), linear_to_db(value))

func _get_music_volume() -> float:
	return db_to_linear(AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Music")))
```

**C#**
```csharp
public GameSettings()
{
    BindSettingSingletonProperty("max_fps", "Engine", "max_fps");
    BindSettingCallbacks("music_volume",
        Callable.From<float>(SetMusicVolume), Callable.From(GetMusicVolume));
    BindSettingSingletonProperty("window_mode", "DisplayServer", "window_mode",
        SettingFlags.Confirm);
}
```

**C++ (GDExtension)**
```cpp
GameSettings() {
	bind_setting_singleton_property("max_fps", "Engine", "max_fps");
	bind_setting_callbacks("music_volume",
			callable_mp(this, &GameSettings::set_music_volume),
			callable_mp(this, &GameSettings::get_music_volume));
	bind_setting_singleton_property("window_mode", "DisplayServer", "window_mode",
			SETTING_FLAG_CONFIRM);
}
```

**Flags** (`SettingFlags`, combine with `|`):

| Flag | Meaning |
|---|---|
| `SETTING_FLAG_RESTART_REQUIRED` | the engine reads the value only at startup; after `apply()` it is listed in `get_restart_values()` and `restart_required` is emitted |
| `SETTING_FLAG_CONFIRM` | changes go through `apply_with_confirmation()`, also in the immediate mode |
| `SETTING_FLAG_NO_ENGINE_TARGET` | stored for the game only, never pushed to the engine |

`set_setting_flags(name, flags)` sets flags without a binding. `is_value_supported(name)` asks `_is_value_supported()`, so a menu can hide a setting that does not exist on the current platform.

## Reading and changing values

**GDScript**
```gdscript
var game := SettingsServerManager.get_server(&"game")

print(game.get_setting_names())      # ["music_volume", "difficulty", "show_hints"]
print(game.get_value("difficulty"))  # pending value
print(game.get_applied_value("difficulty"))
print(game.get_default_value("difficulty"))

game.set_value("music_volume", 2.0)  # clamped to 1.0 by the range hint
game.reset_value("difficulty")
game.reset_to_defaults()
game.value_changed.connect(func(name, value): print(name, " = ", value))
```

**C#**
```csharp
var game = SettingsServerManager.GetServer("game");

GD.Print(string.Join(", ", game.GetSettingNames()));
GD.Print(game.GetValue("difficulty"));

game.SetValue("music_volume", 2.0f);  // clamped to 1.0 by the range hint
game.ResetValue("difficulty");
game.ResetToDefaults();
game.ValueChanged += (name, value) => GD.Print($"{name} = {value}");
```

**C++ (GDExtension)**
```cpp
SettingsServer *game = SettingsServerManager::get_singleton()->get_server("game");

UtilityFunctions::print(game->get_value("difficulty"));
game->set_value("music_volume", 2.0);
game->reset_value("difficulty");
game->connect("value_changed", callable_mp(this, &Menu::_on_value_changed));
```

`set_value()` validates first: range hints are clamped, enum hints that do not match are rejected with an error and the old value is kept; then `_validate_value(name, value)` can correct the value. An unknown name is an error.

## Apply modes and the options menu

`apply_mode` is `APPLY_MODE_IMMEDIATE` by default. For a menu with an "Apply" button use `APPLY_MODE_MANUAL`:

**GDScript**
```gdscript
func _ready() -> void:
	game = SettingsServerManager.get_server(&"game")
	game.apply_mode = SettingsServer.APPLY_MODE_MANUAL

func _on_apply_pressed() -> void:
	game.apply()               # pushes the changes to the engine, saves at the end of the frame

func _on_cancel_pressed() -> void:
	game.revert()              # drops the pending changes

func _on_reset_all_pressed() -> void:
	SettingsServerManager.reset_all_to_defaults()
	SettingsServerManager.apply_all()

func _exit_tree() -> void:
	if SettingsServerManager.is_any_dirty():
		print("Unapplied changes: ", game.get_dirty_values())
```

**C#**
```csharp
public override void _Ready()
{
    game = SettingsServerManager.GetServer("game");
    game.ApplyMode = SettingsServer.ApplyModeEnum.Manual;
}

private void OnApplyPressed() => game.Apply();
private void OnCancelPressed() => game.Revert();
private void OnResetAllPressed()
{
    SettingsServerManager.ResetAllToDefaults();
    SettingsServerManager.ApplyAll();
}
```

**C++ (GDExtension)**
```cpp
game->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
game->apply();
game->revert();
SettingsServerManager::get_singleton()->apply_all();
```

`is_dirty()` and `get_dirty_values()` tell what is pending, `has_unsaved_changes()` tells if the file is older than the applied state. `retrieve()` reads the engine state back into pending and applied, for example after the player resized the window.

## Confirmation with a timeout

Some values can make the game unusable, for example a video mode that shows a black screen. `apply_with_confirmation(timeout_sec)` applies the changes, keeps a backup and starts a timer. If `confirm_pending()` is not called in time, the backup is restored. A negative timeout uses the project setting `settings/apply/confirmation_timeout` (15 s). Values with `SETTING_FLAG_CONFIRM` use this path automatically in the immediate mode, and `apply()` calls it when one of the changed values has the flag.

The timeout is checked every frame through `SceneTree.process_frame`. Without a `SceneTree` call `confirm_pending()` or `cancel_pending()` yourself. The changes are not saved until they are confirmed; `save()` writes the confirmed state while a confirmation is pending.

**GDScript**
```gdscript
func _on_apply_video_pressed() -> void:
	video.confirmation_requested.connect(_show_dialog, CONNECT_ONE_SHOT)
	video.confirmation_finished.connect(func(kept): print("Kept: ", kept), CONNECT_ONE_SHOT)
	video.apply_with_confirmation(10.0)

func _show_dialog(timeout: float) -> void:
	$ConfirmDialog.popup_centered()   # shows "Keep these settings? (video.get_confirmation_time_left())"

func _on_keep_pressed() -> void:
	video.confirm_pending()

func _on_revert_pressed() -> void:
	video.cancel_pending()
```

**C#**
```csharp
private void OnApplyVideoPressed()
{
    video.ConfirmationRequested += timeout => GetNode<ConfirmationDialog>("ConfirmDialog").PopupCentered();
    video.ApplyWithConfirmation(10.0);
}

private void OnKeepPressed() => video.ConfirmPending();
private void OnRevertPressed() => video.CancelPending();
```

**C++ (GDExtension)**
```cpp
video->apply_with_confirmation(10.0);
// Later, from the dialog:
video->confirm_pending();   // or video->cancel_pending();
```

`is_confirmation_pending()` and `get_confirmation_time_left()` drive a countdown label. A second `apply_with_confirmation()` while one is pending returns `ERR_BUSY`.

## Startup phases

`SettingsServerManager` starts each server: it captures the defaults (the engine state after the project settings), loads the file of the player and applies the values. The phase of a server is `_get_apply_phase()`; the default is `APPLY_PHASE_SERVERS`.

| Phase | When | Typical values |
|---|---|---|
| `APPLY_PHASE_PRE_DISPLAY` | right after the servers and modules are registered, before `DisplayServer` is created | window mode, rendering driver, anything the window needs at creation |
| `APPLY_PHASE_SERVERS` | after the script languages are initialized and the default bus layout is loaded | audio, input, language |
| `APPLY_PHASE_SCENE` | in `Main::start`, after the root window is set up, before the main scene is loaded and before the autoloads are ready | settings that need the `SceneTree`; script domains from `custom_servers` |

After each phase the signal `SettingsServerManager.startup_applied(phase)` is emitted. Startup runs only in games, not in the editor and the project manager, and only if `settings/startup/apply_on_startup` is `true`. A server that is registered after its phase has passed (a GDExtension, for example) is started at once. When the game exits, queued autosaves are written (`SettingsServerManager.finish()` in `Main::cleanup`) and the servers that were created from `custom_servers` are freed.

Script domains from `custom_servers` can only be created when the script languages and classes are loaded, so they are created in the scene phase. A script domain whose `_get_apply_phase()` is earlier is started at once when it is registered, which is after the display exists. For values the window needs before it exists, use a C++ domain or a GDExtension that registers its server early.

## Storage

Each domain has one file in `settings/storage/folder` (`user://settings`): `<domain>.<format>` with the format from `settings/storage/format`.

| Format | Use |
|---|---|
| `ini` (default) | plain INI that players can read and edit |
| `json` | JSON, for tools |
| `csv` | only `ListSettingsServer` domains whose list fits CSV; other domains use INI and print a warning once |

`SettingsServer.file_path` overrides the path; the extension (`ini`, `json`, `csv`) picks the format.

**Only changed values.** With `settings/storage/only_changed_values` (default `true`), INI and JSON contain only the values that differ from the defaults (`ResourceTextSerializer` option `defaults`, see [Class-ResourceTextSerializer](Class-ResourceTextSerializer)). If a game update changes a default, players who never changed it get the new one.

Example `user://settings/game.ini` (simplified):

```ini
[root]
$type=GameSettingsResource
difficulty=Hard
metadata/settings_version=2
```

**Versions.** The file contains `metadata/settings_version` with `_get_format_version()`. If the file is older than the game, `_migrate(from_version, data)` gets the data of the file and returns it converted. If the file is newer, a warning is printed and the data is read as it is.

**Load.**

| Case | Result |
|---|---|
| no file | `ERR_FILE_NOT_FOUND`, the defaults stay, no message (first start) |
| file broken | warning, the defaults are used, an error code is returned; the file is not overwritten until the next `save()` |
| file valid | the values from the file are put on top of the defaults, validated, and pending; `apply()` pushes them |

`load()` fills the pending copy; the startup calls `apply()` afterwards. `save()` writes the applied state (the confirmed state while a confirmation is pending), creating the folder if needed.

**Autosave.** With `settings/storage/autosave` (default `true`) `apply()` queues a save that runs at the end of the frame, at most once per frame. It is needed on the Web (`user://` is synchronized to IndexedDB asynchronously and there is no exit notification) and on Android (the process can be killed after the game is paused). `confirm_pending()` queues a save too. Turn it off and call `save()` yourself if you want to control the moment.

**GDScript**
```gdscript
var err := game.load()           # OK, ERR_FILE_NOT_FOUND or an error
if err == OK:
	game.apply()
game.save()                       # write now
print(game.get_file_path())       # user://settings/game.ini
print(SettingsServerManager.get_storage_folder())
```

**C#**
```csharp
Error err = game.Load();
if (err == Error.Ok) game.Apply();
game.Save();
GD.Print(game.FilePath);
```

**C++ (GDExtension)**
```cpp
Error err = game->load();
if (err == OK) {
	game->apply();
}
game->save();
```

## Defaults

The defaults of a domain are built in three steps:

1. the default values of the properties in `_create_settings()`;
2. the engine state captured at startup (bindings and `_retrieve()`), so the defaults match the project settings (for example `application/run/max_fps`);
3. an optional resource in `res://`, named in the project setting `settings/defaults/<domain>` (add the setting by hand, for example `settings/defaults/game = "res://game_defaults.tres"`). Only the properties that exist in both resources are taken from it; this lets a project change defaults without code.

`reset_to_defaults()` and `reset_value()` use these defaults.

## Session overrides

A value from the command line or a test should win for this run but must not be saved. `set_session_override(name, value)` pushes the value to the engine without changing the stored value. `clear_session_override(name)` goes back to the applied value. A later `set_value()` of the same setting removes the override.

**GDScript**
```gdscript
for arg in OS.get_cmdline_user_args():
	if arg == "--hard":
		game.set_session_override("difficulty", 2)   # not saved, get_value() is unchanged
print(game.has_session_override("difficulty"))
```

**C#**
```csharp
if (OS.GetCmdlineUserArgs().Contains("--hard"))
{
    game.SetSessionOverride("difficulty", 2);
}
```

**C++ (GDExtension)**
```cpp
game->set_session_override("difficulty", 2);
game->clear_session_override("difficulty");
```

## List domains

A domain whose settings are a list of entries (audio buses, key bindings, voices, ...) derives from `ListSettingsServer`. The settings resource has one typed `Array` property with the entries (the first `Array` property, or the one named by `_get_list_property()`). Entries are found by index or by the value of the property named by `_get_entry_key()`.

**GDScript**
```gdscript
# voices_settings.gd, listed in settings/startup/custom_servers
extends ListSettingsServer

func _get_domain() -> StringName:
	return &"voices"

func _get_entry_key() -> StringName:
	return &"voice_name"

func _create_settings() -> Resource:
	return VoiceList.new()   # a Resource with "@export var entries: Array[VoiceEntry]"
```

**GDScript**
```gdscript
var voices := SettingsServerManager.get_server(&"voices") as ListSettingsServer
var entry := VoiceEntry.new()
entry.voice_name = "guard"
voices.add_entry(entry)                      # at the end; add_entry(entry, 0) at the start
var index := voices.find_entry("guard")      # -1 if missing
voices.set_entry_value(index, "pitch", 0.8)  # notifies the server
voices.move_entry(index, 0)
voices.remove_entry(0)
print(voices.get_entry_count())
```

**C#**
```csharp
var voices = (ListSettingsServer)SettingsServerManager.GetServer("voices");
var entry = new VoiceEntry { VoiceName = "guard" };
voices.AddEntry(entry);
int index = voices.FindEntry("guard");
voices.SetEntryValue(index, "pitch", 0.8f);
voices.MoveEntry(index, 0);
voices.RemoveEntry(0);
```

**C++ (GDExtension)**
```cpp
ListSettingsServer *voices = Object::cast_to<ListSettingsServer>(
		SettingsServerManager::get_singleton()->get_server("voices"));
voices->add_entry(entry);
int index = voices->find_entry("guard");
voices->set_entry_value(index, "pitch", 0.8);
```

Changes go through the server (`add_entry`, `set_entry_value`, ...), because they emit `value_changed` for the list property and apply in the immediate mode. A change made directly to an entry resource is not noticed.

With `settings/storage/format = csv`, a list domain whose list fits the CSV format (simple properties only, see `ResourceTextSerializer.can_save_as_csv()`) is stored as `<domain>.csv`, one row per entry. CSV holds only the list; the other values of the resource keep their defaults.

## Project settings

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `settings/apply/confirmation_timeout` | `float` | `15.0` | seconds that `apply_with_confirmation()` waits by default |
| `settings/startup/apply_on_startup` | `bool` | `true` | load and apply the files while the game starts |
| `settings/startup/custom_servers` | `PackedStringArray` | `[]` | scripts (`.gd`, `.cs`) of the domains of your game |
| `settings/storage/autosave` | `bool` | `true` | save at the end of the frame after `apply()` |
| `settings/storage/folder` | `String` | `"user://settings"` | folder of the files |
| `settings/storage/format` | `String` | `"ini"` | `ini`, `json` or `csv` (csv only for list domains) |
| `settings/storage/only_changed_values` | `bool` | `true` | write only values that differ from the defaults (INI and JSON) |
| `settings/defaults/<domain>` | `String` | not set | optional `res://` resource with the defaults of a domain (added by hand) |

## Limitations

| Platform | Storage | Notes |
|---|---|---|
| Windows | `user://` in `%APPDATA%` | all features |
| Linux | `user://` in `~/.local/share` | all features |
| macOS | `user://` in `~/Library/Application Support` | all features |
| Android | `user://` in the app storage | autosave is needed: the process may be killed after the game is paused |
| iOS | `user://` in the app container | all features |
| Web | `user://` in IndexedDB | single-threaded, works as is; IndexedDB is synchronized asynchronously and there is no exit notification, so keep `autosave` on or save explicitly after important changes |

- Main thread only. Signals are emitted on the main thread.
- The exit flush (`finish()`) runs only where `Main::cleanup` runs: a killed process (Android, a closed browser tab, a crash) does not run it. Autosave is the reliable way.
- Startup happens in games only. In the editor and the project manager the servers are not started, but the manager and registered servers can be used.
- A value can only be pushed to the engine if its binding target exists; a missing singleton or a freed object gives a warning.
- With only-changed-values, a list stored in INI or JSON is written completely as soon as one entry differs (and also when equal, because lists of resources are compared by identity).
- `get_restart_values()` is not cleared while the game runs.

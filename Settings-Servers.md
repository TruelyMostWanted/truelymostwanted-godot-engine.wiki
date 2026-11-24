# Settings servers

`SettingsServer` is the base class of one **domain** of player settings (`audio`, `video`, `language`, `game`, …). A domain is a `Resource` with the values as properties. The server keeps the values, pushes changes to the engine, reads the engine state back, loads and saves the player's file, and is started by `SettingsServerManager` at the right moment while the game starts (before the window exists, if needed). Ready-made domains: [Audio-Settings](Audio-Settings).

- **Three copies:** defaults, applied (what the engine uses) and pending (what the menu edits).
- **Immediate or manual apply**, and **confirmation with a timeout** (a new video mode is reverted if the player does not confirm).
- **File per domain:** `user://settings/<domain>.ini` (or JSON); only values that differ from the defaults are written. **Autosave** works on the Web and on Android.
- Same API in GDScript, C# and GDExtension; a game domain can be written in any of them.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Reading and changing values](#reading-and-changing-values)<br>
&emsp;2.2\. [Connecting settings to the engine](#connecting-settings-to-the-engine)<br>
&emsp;2.3\. [Apply modes and the options menu](#apply-modes-and-the-options-menu)<br>
&emsp;2.4\. [Confirmation with a timeout](#confirmation-with-a-timeout)<br>
&emsp;2.5\. [Startup phases](#startup-phases)<br>
&emsp;2.6\. [Storage](#storage)<br>
&emsp;2.7\. [Defaults](#defaults)<br>
&emsp;2.8\. [Session overrides](#session-overrides)<br>
&emsp;2.9\. [List domains](#list-domains)<br>
&emsp;2.10\. [Project settings](#project-settings)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

A domain implements `_get_domain()` and `_create_settings()` (the stored properties of the returned `Resource` are the settings; `@export_range` clamps, `@export_enum` rejects values not in the list). Optional: `_apply()` for values without a binding, `_read_from_engine()`, `_validate_value()`, `_migrate()`, `_get_format_version()`, `_get_apply_phase()`, `_is_value_supported()`. List script domains in the project setting `settings/startup/custom_servers`; `SettingsServerManager` creates them in the scene phase, starts them at once (whatever `_get_apply_phase()` returns) and frees them at exit.

**GDScript**
```gdscript
# game_settings_resource.gd
class_name GameSettingsResource
extends Resource

@export_range(0.0, 1.0, 0.01) var music_volume := 0.8
@export_enum("Easy", "Normal", "Hard") var difficulty := 1
@export var show_hints := true
```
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
```gdscript
# Anywhere in the game:
func _on_difficulty_selected(index: int) -> void:
	var game := SettingsServerManager.get_server(&"game")
	game.set_value("difficulty", index)  # Applied and saved to user://settings/game.ini.
```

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

Setting names are the property names as Godot stores them, in `snake_case` (`music_volume`), also in C#. For an engine domain implemented in C++ (for example an audio domain), methods of `SettingsServer` itself are reached through the `Singleton` property of its static class: `AudioDeviceSettingsServer.Singleton.Apply()`.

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

Register the class and instance in the initialization callback of level `MODULE_INITIALIZATION_LEVEL_SCENE`, and free it in the termination callback:

```cpp
GDREGISTER_CLASS(GameSettings);
GameSettings *game = memnew(GameSettings);
SettingsServerManager::get_singleton()->register_server(game);
// A server that is registered after its startup phase is started at once.

// In the termination callback:
memdelete(game);  // It removes itself from the manager.
```

## Reference

| Copy | Method | Meaning |
|---|---|---|
| defaults | `get_default_settings()` | what a player gets without a file: class defaults, then the engine state at startup, then an optional `res://` resource |
| applied | `get_applied_settings()` | what the engine uses now |
| pending | `get_settings()` | what `set_value()` changes; `get_dirty_setting_names()` lists the differences to applied |

`set_value()` changes the pending copy and emits `value_changed`. `apply()` pushes changed values to the engine, copies pending to applied, emits `applied` and queues an autosave (in the immediate mode `set_value()` calls `apply()`). `set_value()` validates first: range hints are clamped, non-matching enum values are rejected with an error (old value kept), then `_validate_value(name, value)` can correct it. An unknown name is an error.

### Reading and changing values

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

### Connecting settings to the engine

A **binding** connects a setting to a place in the engine: the server pushes the value there in `apply()` and reads it in `read_from_engine()` and when capturing defaults. Bind in the constructor (`_init()` in GDScript). Settings without a binding go to `_apply(settings, names)`.

| Method | Target |
|---|---|
| `bind_setting_property(name, target, property)` | a property of an object (only its instance ID is kept) |
| `bind_setting_singleton_property(name, singleton, property)` | a property of an engine singleton, looked up when needed |
| `bind_setting_callbacks(name, setter, getter)` | two callables; the getter can be invalid |

| Flag (`SettingFlags`, combine with `\|`) | Meaning |
|---|---|
| `SETTING_FLAG_RESTART_REQUIRED` | the engine reads the value only at startup; after `apply()` it is in `get_restart_required_names()` and `restart_required` is emitted with the whole list; applied back to the start value, it leaves the list again (an empty list: no restart needed) |
| `SETTING_FLAG_CONFIRM` | changes go through `apply_with_confirmation()`, also in the immediate mode |
| `SETTING_FLAG_NO_ENGINE_TARGET` | stored for the game only, never pushed to the engine |

`set_setting_flags(name, flags)` sets flags without a binding. `is_value_supported(name)` asks `_is_value_supported()`, so a menu can hide a setting missing on the current platform.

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

### Apply modes and the options menu

`apply_mode` is `APPLY_MODE_IMMEDIATE` by default. For a menu with an "Apply" button use `APPLY_MODE_MANUAL`. `is_dirty()` and `get_dirty_setting_names()` tell what is pending, `has_unsaved_changes()` whether the file is older than the applied state, and `read_from_engine()` reads the engine state back (for example after the player resized the window).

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
	if SettingsServerManager.has_dirty_servers():
		print("Unapplied changes: ", game.get_dirty_setting_names())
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

### Confirmation with a timeout

`apply_with_confirmation(timeout_sec)` applies the changes, keeps a backup and starts a timer; if `confirm_changes()` is not called in time, the backup is restored. A negative timeout uses `settings/apply/confirmation_timeout` (15 s). Values with `SETTING_FLAG_CONFIRM` use this path automatically (also from `apply()`). The timeout runs on `SceneTree.process_frame`; without a `SceneTree` call `confirm_changes()` or `cancel_confirmation()` yourself. Changes are not saved until confirmed. An `apply()` or `apply_with_confirmation()` while one is pending keeps the pending one first (`confirmation_finished(true)`), then applies its own values; a later cancel reverts only those. `is_confirmation_pending()` and `get_confirmation_time_left()` drive a countdown label.

**GDScript**
```gdscript
func _on_apply_video_pressed() -> void:
	video.confirmation_requested.connect(_show_dialog, CONNECT_ONE_SHOT)
	video.confirmation_finished.connect(func(kept): print("Kept: ", kept), CONNECT_ONE_SHOT)
	video.apply_with_confirmation(10.0)

func _show_dialog(timeout: float) -> void:
	$ConfirmDialog.popup_centered()   # shows "Keep these settings? (video.get_confirmation_time_left())"

func _on_keep_pressed() -> void:
	video.confirm_changes()

func _on_revert_pressed() -> void:
	video.cancel_confirmation()
```

**C#**
```csharp
private void OnApplyVideoPressed()
{
    video.ConfirmationRequested += timeout => GetNode<ConfirmationDialog>("ConfirmDialog").PopupCentered();
    video.ApplyWithConfirmation(10.0);
}

private void OnKeepPressed() => video.ConfirmChanges();
private void OnRevertPressed() => video.CancelConfirmation();
```

**C++ (GDExtension)**
```cpp
video->apply_with_confirmation(10.0);
// Later, from the dialog:
video->confirm_changes();   // or video->cancel_confirmation();
```

### Startup phases

`SettingsServerManager` starts each server: it captures the defaults (engine state after the project settings), loads the player's file and applies the values. The phase is `_get_apply_phase()` (default `APPLY_PHASE_SERVERS`); after each phase `SettingsServerManager.startup_applied(phase: SettingsServer.ApplyPhase)` is emitted.

| Phase | When | Typical values |
|---|---|---|
| `APPLY_PHASE_PRE_DISPLAY` | after servers and modules are registered, before `DisplayServer` is created | window mode, rendering driver |
| `APPLY_PHASE_SERVERS` | after the script languages are initialized and the default bus layout is loaded | audio, input, language |
| `APPLY_PHASE_SCENE` | in `Main::start`, before the main scene is loaded and before the autoloads are ready | settings that need the `SceneTree`; script domains from `custom_servers` |

Startup runs only in games (not in the editor or project manager) and only if `settings/startup/apply_on_startup` is `true`. A server registered after its phase (a GDExtension) is started at once. Script domains can only be created when the script languages are loaded, so they start in the scene phase, the latest one, even if `_get_apply_phase()` returns an earlier phase; for values the window needs before it exists, use a C++ domain or a GDExtension that registers early. At exit, queued autosaves are written and `custom_servers` instances are freed.

### Storage

One file per domain in `settings/storage/folder` (`user://settings`): `<domain>.<format>`, format from `settings/storage/format`, a `ResourceTextSerializer.Format` (read it with `SettingsServerManager.get_storage_format()`): `FORMAT_INI` (default, players can edit), `FORMAT_JSON` (tools), `FORMAT_XML`, `FORMAT_TOML` (needs the TOML module), `FORMAT_YAML` (needs the YAML module), `FORMAT_CSV` (only `ListSettingsServer` domains whose list fits CSV). An unavailable format (TOML or YAML module off) or CSV for another domain uses INI with a one-time warning. XML, TOML and YAML files always hold all values. `SettingsServer.file_path` overrides the path (the extension picks the format).

With `settings/storage/only_changed_values` (default `true`), INI and JSON contain only values that differ from the defaults (`SerializerOptions.defaults`, see [Text-Serialization](Text-Serialization)), so a changed default reaches players who never changed it. Values are compared by their stored properties: the list of a `ListSettingsServer` is not written while its entries equal the default entries. Example `user://settings/game.ini` (simplified):

```ini
[root]
$type=GameSettingsResource
difficulty=Hard
metadata/settings_version=2
```

`metadata/settings_version` holds `_get_format_version()`. If the file is older, `_migrate(from_version, data)` converts the data; if newer, a warning is printed and the data is read as it is.

| Load case | Result |
|---|---|
| no file | `ERR_FILE_NOT_FOUND`, defaults stay, no message (first start) |
| file broken | warning, defaults are used, an error code is returned; the file is not overwritten until the next `save()` |
| file valid | values are put on top of the defaults, validated, and pending; `apply()` pushes them |

`load()` fills the pending copy (startup then calls `apply()`); `save()` writes the applied state (the confirmed one while a confirmation is pending) and creates the folder. **Autosave** (`settings/storage/autosave`, default `true`) saves at the end of the frame after `apply()` or `confirm_changes()`, at most once per frame; it is needed on the Web (IndexedDB syncs asynchronously, no exit notification) and Android (the process can be killed).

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

### Defaults

Built in three steps: the property defaults of `_create_settings()`; the engine state captured at startup (bindings and `_read_from_engine()`), so defaults match the project settings (for example `application/run/max_fps`); an optional `res://` resource named in the project setting `settings/defaults/<domain>` (add it by hand, for example `settings/defaults/game = "res://game_defaults.tres"`; only properties present in both resources are taken). `reset_to_defaults()` and `reset_value()` use them.

### Session overrides

A value from the command line or a test wins for this run but is not saved: `set_session_override(name, value)` pushes it to the engine without changing the stored value; `clear_session_override(name)` goes back to the applied value; a later `set_value()` of the setting removes the override; `has_session_override(name)` asks.

**GDScript**
```gdscript
for arg in OS.get_cmdline_user_args():
	if arg == "--hard":
		game.set_session_override("difficulty", 2)   # not saved, get_value() is unchanged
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

### List domains

A domain whose settings are a list of entries (audio buses, key bindings, voices) derives from `ListSettingsServer`. The settings resource has one typed `Array` property (the first `Array` property, or `_get_list_property()`); entries are found by index or by the property named by `_get_entry_key()`. Change entries through the server, because that emits `value_changed` and applies in the immediate mode; a change made directly to an entry resource is not noticed. `set_entry_value()` validates like `set_value()` (range and enum hints of the entry's property, then `_validate_entry_value(index, name, value)`); hand-edited entries are validated on load. With `settings/storage/format = csv`, a list that fits CSV (simple properties only, `ResourceTextSerializer.can_serialize(resource, ResourceTextSerializer.FORMAT_CSV)`) is stored as `<domain>.csv`, one row per entry; the other values keep their defaults.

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

**Validating entries.** The range and enum hints of the entry resource are checked first (`@export_range(0.5, 2.0) var pitch` clamps `set_entry_value(index, "pitch", 5.0)` to 2.0). For other rules, override `_validate_entry_value()`; it returns the value to store.

**GDScript**
```gdscript
func _validate_entry_value(index: int, name: StringName, value: Variant) -> Variant:
	if name == &"voice_name":
		return String(value).strip_edges()
	return value
```

**C#**
```csharp
public override Variant _ValidateEntryValue(int index, StringName name, Variant value)
{
    return name == "voice_name" ? value.AsString().StripEdges() : value;
}
```

**C++ (GDExtension)**
```cpp
// In a class that extends ListSettingsServer:
Variant _validate_entry_value(int32_t p_index, const StringName &p_name, const Variant &p_value) const override {
	if (p_name == StringName("voice_name")) {
		return String(p_value).strip_edges();
	}
	return p_value;
}
```

### Project settings

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `settings/apply/confirmation_timeout` | `float` | `15.0` | seconds `apply_with_confirmation()` waits by default |
| `settings/startup/apply_on_startup` | `bool` | `true` | load and apply the files while the game starts |
| `settings/startup/custom_servers` | `PackedStringArray` | `[]` | scripts (`.gd`, `.cs`) of your game's domains |
| `settings/storage/autosave` | `bool` | `true` | save at the end of the frame after `apply()` |
| `settings/storage/folder` | `String` | `"user://settings"` | folder of the files |
| `settings/storage/format` | `int` | `FORMAT_INI` | `ResourceTextSerializer.Format`: JSON, INI, CSV (list domains only), XML, TOML; a hand-written name such as `"json"` is still accepted |
| `settings/storage/only_changed_values` | `bool` | `true` | write only values that differ from the defaults (INI and JSON) |
| `settings/defaults/<domain>` | `String` | not set | optional `res://` resource with the domain's defaults (added by hand) |

## Platforms

| Platform | Storage | Notes |
|---|---|---|
| Windows | `user://` in `%APPDATA%` | all features |
| Linux | `user://` in `~/.local/share` | all features |
| macOS | `user://` in `~/Library/Application Support` | all features |
| Android | `user://` in the app storage | keep autosave on: the process may be killed after the game is paused |
| iOS | `user://` in the app container | all features |
| Web | `user://` in IndexedDB | single-threaded; IndexedDB syncs asynchronously and there is no exit notification, so keep `autosave` on or save after important changes |

## Limitations

- Main thread only; signals are emitted on the main thread. No Nodes: a settings server is an `Object`.
- No options menu scene, no cloud sync, no per-user profiles. Ready-made domains come with their own guides ([Audio-Settings](Audio-Settings)).
- The exit flush (`finish()`) runs only where `Main::cleanup` runs: a killed process (Android, a closed tab, a crash) skips it. Autosave is the reliable way.
- Startup happens in games only; in the editor and project manager the servers are not started, but the manager and registered servers can be used.
- A value is only pushed if its binding target exists; a missing singleton or freed object gives a warning.
- With only-changed-values, a list in INI or JSON is written completely as soon as one entry differs from the default entries.

Classes: [SettingsServer](Class-SettingsServer), [ListSettingsServer](Class-ListSettingsServer), [SettingsServerManager](Class-SettingsServerManager).
Issues: #15, #71

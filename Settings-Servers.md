# Settings servers

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15) [#173](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/173) [!72](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/72) [!161](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/161) [!174](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/174) and 3 more

Player settings (volume, language, key bindings, video mode, your game's own options) are loaded when the game starts, pushed to the engine, changed in an options menu and saved to `user://`. A **settings server** does all of this for one **domain** of settings, so a game writes no load, save or apply code of its own. The engine ships ready-made domains ([Audio Bus Settings](Audio-Bus-Settings), [Audio Device Settings](Audio-Device-Settings), [Language Settings](Language-Settings), the video domains, …); this page shows the common base and how to write a domain for your game.

To follow along, open the folder `settings-servers/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/settings-servers): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Write a settings domain for your game](#write-a-settings-domain-for-your-game)<br>
3\. [Change a value from the options menu](#change-a-value-from-the-options-menu)<br>
4\. [React when a value reaches the engine](#react-when-a-value-reaches-the-engine)<br>
5\. [Add Apply and Cancel buttons](#add-apply-and-cancel-buttons)<br>
6\. [Ask the player to keep a risky change](#ask-the-player-to-keep-a-risky-change)<br>
7\. [Push values to the engine with bindings](#push-values-to-the-engine-with-bindings)<br>
8\. [Float values have three decimals](#float-values-have-three-decimals)<br>
9\. [Choose where and in which format settings are stored](#choose-where-and-in-which-format-settings-are-stored)<br>
10\. [React when a file can't be loaded or saved](#react-when-a-file-cant-be-loaded-or-saved)<br>
11\. [Convert an old settings file](#convert-an-old-settings-file)<br>
12\. [Ship different defaults](#ship-different-defaults)<br>
13\. [Override a value for one run](#override-a-value-for-one-run)<br>
14\. [Write a list domain](#write-a-list-domain)<br>
15\. [Viewport target](#viewport-target)<br>
16\. [Further](#further)
<!-- /toc -->

## How it works

A domain is a `SettingsServer` with a resource that extends [`Settings`](Class-Settings) and whose exported properties are the settings. The server keeps three copies of that resource: the **defaults** (class defaults, then the engine state at startup), the **applied** values (what the engine uses) and the **pending** values (what the menu edits). `set_value()` changes the pending copy; `apply()` pushes the changes to the engine and saves them at the end of the frame. `SettingsServerManager` starts every server while the game starts, in one of three phases (`APPLY_PHASE_PRE_DISPLAY` before the window exists, `APPLY_PHASE_SERVERS` before the autoloads, `APPLY_PHASE_SCENE` before the main scene), so the player's values are in place before the first frame. Each domain has one text file, by default `user://settings/<domain>.ini`, holding only the values that differ from the defaults.

## Write a settings domain for your game

1. Write a resource that extends `Settings` with the settings as exported properties. A resource that extends `Resource` directly still works, but the server prints a warning; `Settings` groups your domain with the engine domains in the create dialog. Range and enum hints are checked: `set_value()` clamps a value to the range and rejects a value that is not in the enum.
2. Write a `SettingsServer` that returns the domain name and a new resource.
3. Add the script to **Project Settings > Settings > General > Custom Servers** (enable **Advanced Settings**). `SettingsServerManager` creates the server when the game starts, loads `user://settings/game.ini` and applies it.

![Project Settings, section Settings > General: Apply on Startup and Custom Servers (a list of script paths) above the storage options](images/Settings-Servers/ps-settings-general.png)

**GDScript**
```gdscript
# game_settings_resource.gd
class_name GameSettingsResource
extends Settings

@export_range(0.0, 1.0, 0.01) var music_volume := 0.8
@export_enum("Easy", "Normal", "Hard") var difficulty := 1
@export var show_hints := true
```

```gdscript
# game_settings.gd, listed in settings/general/custom_servers
extends SettingsServer

func _get_domain() -> StringName:
	return &"game"

func _create_settings() -> Resource:
	return GameSettingsResource.new()

func _apply(settings: Resource, names: PackedStringArray) -> void:
	# Values without a binding (see below) arrive here.
	if "music_volume" in names:
		var bus := AudioServer.get_bus_index("Music")
		AudioServer.set_bus_volume_db(bus, linear_to_db(settings.music_volume))
```

**C#**
```csharp
// GameSettingsResource.cs
[GlobalClass]
public partial class GameSettingsResource : Settings
{
    [Export(PropertyHint.Range, "0,1,0.01")] public float MusicVolume { get; set; } = 0.8f;
    [Export(PropertyHint.Enum, "Easy,Normal,Hard")] public int Difficulty { get; set; } = 1;
    [Export] public bool ShowHints { get; set; } = true;
}
```

```csharp
// GameSettings.cs, listed in settings/general/custom_servers
public partial class GameSettings : SettingsServer
{
    public override StringName _GetDomain() => "game";

    public override Resource _CreateSettings() => new GameSettingsResource();

    public override void _Apply(Resource settings, string[] names)
    {
        if (Array.IndexOf(names, "MusicVolume") >= 0)
        {
            int bus = AudioServer.GetBusIndex("Music");
            AudioServer.SetBusVolumeDb(bus, Mathf.LinearToDb(((GameSettingsResource)settings).MusicVolume));
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/settings_server.hpp>
#include <godot_cpp/classes/settings_server_manager.hpp>
using namespace godot;

class GameSettings : public SettingsServer {
	GDCLASS(GameSettings, SettingsServer)

protected:
	static void _bind_methods() {}

public:
	StringName _get_domain() const override { return "game"; }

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

// In the initialization callback (MODULE_INITIALIZATION_LEVEL_SCENE):
GDREGISTER_CLASS(GameSettings);
game = memnew(GameSettings);
SettingsServerManager::get_singleton()->register_server(game); // Started at once.

// In the termination callback:
memdelete(game); // Removes itself from the manager.
```

Setting names are the property names: `snake_case` in GDScript (`music_volume`), PascalCase in C# (`MusicVolume`), because C# properties keep their name. Script domains start in the scene phase; a domain that must apply before the window exists is written in C++.

## Change a value from the options menu

Get the server by its domain and call `set_value()`. By default (`APPLY_MODE_IMMEDIATE`) the value is applied at once and saved at the end of the frame. Connect `settings_changed` to refresh the menu: it is emitted once per change, also after `load()`, `revert()` and `reset_to_defaults()`.

**GDScript**
```gdscript
@onready var game := SettingsServerManager.get_server(&"game")

func _ready() -> void:
	game.settings_changed.connect(_refresh)
	_refresh(game.get_setting_names())

func _on_difficulty_item_selected(index: int) -> void:
	game.set_value("difficulty", index)

func _refresh(_names: PackedStringArray) -> void:
	$Difficulty.selected = game.get_value("difficulty")
	$Hints.button_pressed = game.get_value("show_hints")
```

**C#**
```csharp
private SettingsServer _game;

public override void _Ready()
{
    _game = SettingsServerManager.GetServer("game");
    _game.SettingsChanged += Refresh;
    Refresh(_game.GetSettingNames());
}

private void OnDifficultyItemSelected(long index) => _game.SetValue("Difficulty", index);

private void Refresh(string[] names)
{
    GetNode<OptionButton>("Difficulty").Selected = _game.GetValue("Difficulty").AsInt32();
    GetNode<CheckBox>("Hints").ButtonPressed = _game.GetValue("ShowHints").AsBool();
}
```

**C++ (GDExtension)**
```cpp
void OptionsMenu::_ready() {
	game = SettingsServerManager::get_singleton()->get_server("game");
	game->connect("settings_changed", callable_mp(this, &OptionsMenu::refresh));
	refresh(game->get_setting_names());
}

void OptionsMenu::on_difficulty_item_selected(int64_t p_index) {
	game->set_value("difficulty", p_index);
}
```

For a single control, `value_changed(name, value)` is emitted per value. `reset_value(name)` and `reset_to_defaults()` go back to the defaults.

## React when a value reaches the engine

`settings_changed` is about the menu (pending values). Game code that depends on a value, such as a HUD that scales with the difficulty, wants to know when the value is really in use. The engine domains have one typed signal per value for this (`AudioBusSettingsServer.bus_volume_changed`, `LanguageSettingsServer.locale_changed`, …). Give your domain the same: override `_value_applied(name, value)`, which is called once per value after it reached the engine (by `apply()`, at startup, by a confirmation that was canceled and by session overrides), and emit your own signal.

**GDScript**
```gdscript
# game_settings.gd
extends SettingsServer

signal difficulty_changed(difficulty: int)

func _value_applied(name: StringName, value: Variant) -> void:
	if name == &"difficulty":
		difficulty_changed.emit(value)
```

```gdscript
# Anywhere in the game:
SettingsServerManager.get_server(&"game").difficulty_changed.connect(_on_difficulty_changed)
```

**C#**
```csharp
public partial class GameSettings : SettingsServer
{
    [Signal] public delegate void DifficultyChangedEventHandler(int difficulty);

    public override void _ValueApplied(StringName name, Variant value)
    {
        if (name == "Difficulty")
        {
            EmitSignal(SignalName.DifficultyChanged, value);
        }
    }
}

// Anywhere in the game:
((GameSettings)SettingsServerManager.GetServer("game")).DifficultyChanged += OnDifficultyChanged;
```

**C++ (GDExtension)**
```cpp
// In GameSettings::_bind_methods():
ADD_SIGNAL(MethodInfo("difficulty_changed", PropertyInfo(Variant::INT, "difficulty")));

void _value_applied(const StringName &p_name, const Variant &p_value) override {
	if (p_name == StringName("difficulty")) {
		emit_signal("difficulty_changed", p_value);
	}
}
```

## Add Apply and Cancel buttons

Switch the server to `APPLY_MODE_MANUAL`: changes stay pending until `apply()`, and `revert()` drops them. `is_dirty()` tells whether anything is pending. `SettingsServerManager` has the same calls for all domains (`apply_all()`, `revert_all()`, `reset_all_to_defaults()`, `has_dirty_servers()`).

**GDScript**
```gdscript
func _ready() -> void:
	game.apply_mode = SettingsServer.APPLY_MODE_MANUAL

func _on_apply_pressed() -> void:
	game.apply()

func _on_cancel_pressed() -> void:
	game.revert()
```

**C#**
```csharp
public override void _Ready() => _game.ApplyMode = SettingsServer.ApplyModeEnum.Manual;

private void OnApplyPressed() => _game.Apply();
private void OnCancelPressed() => _game.Revert();
```

**C++ (GDExtension)**
```cpp
game->set_apply_mode(SettingsServer::APPLY_MODE_MANUAL);
game->apply();  // Apply button.
game->revert(); // Cancel button.
```

## Ask the player to keep a risky change

A new window mode can leave the player with a black screen. `apply_with_confirmation(seconds)` applies the change and restores the old values unless `confirm_changes()` is called in time; a negative time uses **Settings > General > Confirmation Timeout** (15 s). The change is saved only when it is confirmed. Settings bound with `SETTING_FLAG_CONFIRM` take this path on every `apply()`.

**GDScript**
```gdscript
func _on_apply_video_pressed() -> void:
	video.confirmation_requested.connect(func(_t): $KeepDialog.popup_centered(), CONNECT_ONE_SHOT)
	video.apply_with_confirmation(10.0)

func _process(_delta: float) -> void:
	if video.is_confirmation_pending():
		$KeepDialog.dialog_text = "Keep these settings? %d" % ceil(video.get_confirmation_time_left())

func _on_keep_pressed() -> void:
	video.confirm_changes()

func _on_revert_pressed() -> void:
	video.cancel_confirmation()
```

**C#**
```csharp
private void OnApplyVideoPressed()
{
    _video.ConfirmationRequested += _ => GetNode<ConfirmationDialog>("KeepDialog").PopupCentered();
    _video.ApplyWithConfirmation(10.0);
}

private void OnKeepPressed() => _video.ConfirmChanges();
private void OnRevertPressed() => _video.CancelConfirmation();
```

**C++ (GDExtension)**
```cpp
video->apply_with_confirmation(10.0);
// From the dialog:
video->confirm_changes(); // or video->cancel_confirmation();
```

The timer runs on `SceneTree.process_frame`. `confirmation_finished(kept)` tells how it ended.

## Push values to the engine with bindings

Instead of writing `_apply()`, bind a setting to a place in the engine. The server pushes the value there on `apply()` and reads it back for the defaults and `read_from_engine()`. Bind in the constructor.

Bind to a property of an object (`bind_setting_property()`), a property of an engine singleton such as `Engine` (`bind_setting_singleton_property()`) or your own setter and getter (`bind_setting_callbacks()`).

**GDScript**
```gdscript
extends SettingsServer

func _init() -> void:
	bind_setting_singleton_property("max_fps", "Engine", "max_fps")
	bind_setting_callbacks("music_volume", _set_music_volume, _get_music_volume)

func _set_music_volume(value: float) -> void:
	AudioServer.set_bus_volume_db(AudioServer.get_bus_index("Music"), linear_to_db(value))

func _get_music_volume() -> float:
	return db_to_linear(AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Music")))
```

**C#**
```csharp
public GameSettings()
{
    BindSettingSingletonProperty("MaxFps", "Engine", "max_fps");
    BindSettingCallbacks("MusicVolume",
        Callable.From<float>(SetMusicVolume), Callable.From(GetMusicVolume));
}
```

**C++ (GDExtension)**
```cpp
GameSettings() {
	bind_setting_singleton_property("max_fps", "Engine", "max_fps");
	bind_setting_callbacks("music_volume",
			callable_mp(this, &GameSettings::set_music_volume),
			callable_mp(this, &GameSettings::get_music_volume));
}
```

The optional last argument sets flags: `SETTING_FLAG_RESTART_REQUIRED` (the engine reads the value only at startup; the server emits `restart_required`), `SETTING_FLAG_CONFIRM` (always confirm, see above) and `SETTING_FLAG_NO_ENGINE_TARGET` (stored only). `is_value_supported(name)` lets a menu hide a setting the platform lacks.

## Float values have three decimals

Every `float` setting is stored with at most three decimals, so files and menus show `0.3` instead of `0.30000000000000004`. A value is snapped to the step of the property's range hint (`"-80,24,0.1"` gives `0.1`), or to `0.001` without a hint or with a smaller step. This applies to `set_value()`, session overrides, loaded files, defaults, values read from the engine and the float fields of list entries. `SettingsServer.snap_float(value, step, offset)` does the same for your own code:

**GDScript**
```gdscript
print(SettingsServer.snap_float(0.30000000000000004)) # 0.3
print(SettingsServer.snap_float(-6.0206, 0.1)) # -6.0
```

**C#**
```csharp
GD.Print(SettingsServer.SnapFloat(0.30000000000000004)); // 0.3
GD.Print(SettingsServer.SnapFloat(-6.0206, 0.1)); // -6
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(SettingsServer::snap_float(0.30000000000000004)); // 0.3
UtilityFunctions::print(SettingsServer::snap_float(-6.0206, 0.1)); // -6.0
```

## Choose where and in which format settings are stored

The storage options are in **Project Settings > Settings > General** (advanced settings): the folder (a text field, `user://settings` by default; type a `user://` path, there is no folder picker), the default format of all domains (INI), whether only changed values are written, autosave and the confirmation timeout.

![Project Settings, section Settings > General](images/Settings-Servers/ps-settings-general.png)

Each domain has its own group `settings/<domain>/` with **File Name** and **Override Format** / **Format**. The file is `<folder>/<file_name>.<extension of the format>`; the file name is the domain name by default, is written without extension and may contain a relative subfolder such as `profiles/audio_device`. To store one domain in another format, turn on its **Override Format** and pick the **Format**, for example `settings/audio_device/format` = JSON for `user://settings/audio_device.json`. The formats are `.json`, `.ini`, `.xml`, `.toml`, `.yaml`, and `.csv` for list domains; the **Format** list offers CSV only for list domains. The built-in domains show their group in the editor. A script domain from **Custom Servers** is registered only when the game runs, so the editor shows no group for it: add its keys (`settings/game/file_name`, `settings/game/override_format`, `settings/game/format`) to `project.godot` by hand. At runtime, `file_path` overrides both; there its extension picks the format.

For example, `settings/audio_bus/override_format` = `true` and `settings/audio_bus/format` = JSON store the audio buses in `user://settings/audio_bus.json`, while `settings/audio_device/file_name` = `profiles/device` moves the device settings to `user://settings/profiles/device.ini`.

![Project Settings, section Settings > Audio Device](images/Settings-Servers/ps-settings-audio-device.png)

| Format | Good for |
|---|---|
| INI (default) | players who edit the file by hand |
| JSON | tools and web services |
| CSV | list domains (one row per entry, e.g. key bindings) |
| XML, TOML, YAML | projects that use these formats elsewhere; always hold all values |

A file holds only values that differ from the defaults (INI and JSON), so a changed default reaches players who never touched it. `user://settings/game.ini` after the player chose "Hard":

```ini
[root]
$type=GameSettingsResource
difficulty=Hard
metadata/settings_version=1
```

**GDScript**
```gdscript
game.file_path = "user://profiles/anna/game.json" # Takes precedence over the project setting.
game.load()
game.apply()
```

**C#**
```csharp
_game.FilePath = "user://profiles/anna/game.json";
_game.Load();
_game.Apply();
```

**C++ (GDExtension)**
```cpp
game->set_file_path("user://profiles/anna/game.json");
game->load();
game->apply();
```

## React when a file can't be loaded or saved

A missing file is the normal first start: `load()` returns `ERR_FILE_NOT_FOUND` and the defaults stay, without a message. A broken file emits `load_failed(error, path)` and the defaults are used; the file is not overwritten until the next save. A file that can't be written (full disk, read-only path) emits `save_failed(error, path)`.

**GDScript**
```gdscript
func _ready() -> void:
	for server in SettingsServerManager.get_servers():
		server.load_failed.connect(func(err, path): _toast("Settings reset: %s is broken" % path))
		server.save_failed.connect(func(err, path): _toast("Could not save %s (%s)" % [path, error_string(err)]))
```

**C#**
```csharp
foreach (SettingsServer server in SettingsServerManager.GetServers())
{
    server.LoadFailed += (err, path) => Toast($"Settings reset: {path} is broken");
    server.SaveFailed += (err, path) => Toast($"Could not save {path} ({err})");
}
```

**C++ (GDExtension)**
```cpp
TypedArray<SettingsServer> servers = SettingsServerManager::get_singleton()->get_servers();
for (int i = 0; i < servers.size(); i++) {
	SettingsServer *server = Object::cast_to<SettingsServer>(servers[i]);
	server->connect("save_failed", callable_mp(this, &Hud::on_save_failed));
}
```

## Convert an old settings file

When you rename or convert a setting, raise `_get_format_version()`. Files store the version as `metadata/settings_version`; an older file goes through `_migrate()` when it is loaded.

**GDScript**
```gdscript
func _get_format_version() -> int:
	return 2

func _migrate(from_version: int, data: Dictionary) -> Dictionary:
	if from_version < 2 and data.has("volume"): # Renamed in version 2.
		data["music_volume"] = data["volume"]
		data.erase("volume")
	return data
```

**C#**
```csharp
public override int _GetFormatVersion() => 2;

public override Godot.Collections.Dictionary _Migrate(int fromVersion, Godot.Collections.Dictionary data)
{
    if (fromVersion < 2 && data.ContainsKey("volume"))
    {
        data["MusicVolume"] = data["volume"];
        data.Remove("volume");
    }
    return data;
}
```

**C++ (GDExtension)**
```cpp
int64_t _get_format_version() const override { return 2; }

Dictionary _migrate(int64_t p_from_version, const Dictionary &p_data) override {
	Dictionary data = p_data;
	if (p_from_version < 2 && data.has("volume")) {
		data["music_volume"] = data["volume"];
		data.erase("volume");
	}
	return data;
}
```

## Ship different defaults

Save a settings resource as `.tres` or `.res` (for example `res://audio_device_defaults.tres`) and pick it in the **Defaults** entry of the domain's group in **Project Settings > Settings** (advanced settings), for example **Settings > Input > Defaults**: every built-in domain has this entry with a file picker. The setting is `settings/<domain>/defaults`. Its values replace the class defaults; `reset_to_defaults()` returns to them.

Here the input domain uses the preset `inverted_mouse_settings.tres` of the [Input Settings](Input-Settings) guide:

![Project Settings, Settings > Input: File Name, Override Format, Format and the Defaults file picker set to res://input-settings/resources/inverted_mouse_settings.tres](images/Settings-Servers/ps-settings-defaults.png)

A script domain from **Custom Servers** has no entry in the editor (see above). Add the key to `project.godot` by hand:

```ini
[settings]

defaults/game="res://game_defaults.tres"
```

- The Defaults file of a domain is read before the project settings are parsed: a `.tres` (window, texture streaming) works at every start with no error. The same holds for `internationalization/localization/catalog_manifests` as a `.tres`.

## Override a value for one run

`set_session_override(name, value)` pushes a value to the engine without storing it, for example from a command line argument. `clear_session_override(name)` goes back; a later `set_value()` of that setting removes the override.

**GDScript**
```gdscript
if "--hard" in OS.get_cmdline_user_args():
	game.set_session_override("difficulty", 2)
```

**C#**
```csharp
if (OS.GetCmdlineUserArgs().Contains("--hard"))
{
    _game.SetSessionOverride("Difficulty", 2);
}
```

**C++ (GDExtension)**
```cpp
if (OS::get_singleton()->get_cmdline_user_args().has("--hard")) {
	game->set_session_override("difficulty", 2);
}
```

## Write a list domain

Settings that are a list of records (audio buses, key bindings, voices) derive from `RecordSettingsServer`. The settings resource has one typed `Array` of record resources; `_get_record_key()` names the property that identifies a record. Change records through the server so the change is noticed, validated and applied. A list of simple records can be stored as CSV.

**GDScript**
```gdscript
# voices_settings.gd, listed in settings/general/custom_servers
extends RecordSettingsServer

func _get_domain() -> StringName:
	return &"voices"

func _get_record_key() -> StringName:
	return &"voice_name"

func _create_settings() -> Resource:
	return VoiceList.new() # A Resource with "@export var records: Array[VoiceRecord]".
```

```gdscript
var voices := SettingsServerManager.get_server(&"voices") as RecordSettingsServer
var index := voices.find_record("guard")
voices.set_record_value(index, "pitch", 0.8)
```

**C#**
```csharp
var voices = (RecordSettingsServer)SettingsServerManager.GetServer("voices");
int index = voices.FindRecord("guard");
voices.SetRecordValue(index, "pitch", 0.8f);
```

**C++ (GDExtension)**
```cpp
RecordSettingsServer *voices = Object::cast_to<RecordSettingsServer>(
		SettingsServerManager::get_singleton()->get_server("voices"));
int index = voices->find_record("guard");
voices->set_record_value(index, "pitch", 0.8);
```

`add_record()`, `remove_record()` and `move_record()` change the list.

## Viewport target

The settings servers for render quality, shadows and textures push per-viewport values (MSAA, 3D scaling, shadow atlas, texture filters) to the root viewport and, by default, to the viewports in their group. The property `viewport_target` (`SettingsServer.ViewportTargetMode`) changes that. It exists only on `RenderQualitySettingsServer`, `ShadowSettingsServer` and `TextureSettingsServer`.

- `VIEWPORT_TARGET_ROOT_ONLY`: nothing else.
- `VIEWPORT_TARGET_GROUP` (default): every viewport in the server's group.
- `VIEWPORT_TARGET_ALL_VIEWPORTS`: every viewport in `ViewportServer`.

It is a choice of the game, not a player setting, and is not saved. See [Viewport Registry](Viewport-Registry#graphics-settings-for-every-viewport).

## Further

**Platforms.** All platforms. Files go to `user://`. On the **Web** (`user://` in IndexedDB, synchronized asynchronously, no exit notification) and on **Android** (the process can be killed in the background), keep **Autosave** on: it saves at the end of the frame after every change. Settings servers run on the main thread and are not Nodes.

**Limits**

- No options menu scene, no cloud sync, no player profiles (switch `file_path` per profile).
- The exit flush runs only on a normal exit; autosave is the reliable way.
- Startup runs in games only, not in the editor.
- With only-changed-values, a list is written completely as soon as one entry differs from the defaults.

Class reference: [SettingsServer](Class-SettingsServer), [RecordSettingsServer](Class-RecordSettingsServer), [SettingsServerManager](Class-SettingsServerManager).

Issues: #15, #71, #251

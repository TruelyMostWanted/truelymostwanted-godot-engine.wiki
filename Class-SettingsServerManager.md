# SettingsServerManager

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Registry of all [SettingsServer](Class-SettingsServer)s and entry point for starting them with the game.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [server_registered(domain: `StringName`)](#server_registereddomain-stringname)<br>
&emsp;3.2\. [server_unregistered(domain: `StringName`)](#server_unregistereddomain-stringname)<br>
&emsp;3.3\. [startup_applied(phase: `SettingsServer.ApplyPhase`)](#startup_appliedphase-settingsserverapplyphase)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [apply_all](#apply_all)<br>
&emsp;4.2\. [get_domains](#get_domains)<br>
&emsp;4.3\. [get_server](#get_server)<br>
&emsp;4.4\. [get_servers](#get_servers)<br>
&emsp;4.5\. [get_startup_phase](#get_startup_phase)<br>
&emsp;4.6\. [get_storage_folder](#get_storage_folder)<br>
&emsp;4.7\. [get_storage_format](#get_storage_format)<br>
&emsp;4.8\. [has_dirty_servers](#has_dirty_servers)<br>
&emsp;4.9\. [has_server](#has_server)<br>
&emsp;4.10\. [load_all](#load_all)<br>
&emsp;4.11\. [register_server](#register_server)<br>
&emsp;4.12\. [reset_all_to_defaults](#reset_all_to_defaults)<br>
&emsp;4.13\. [revert_all](#revert_all)<br>
&emsp;4.14\. [save_all](#save_all)<br>
&emsp;4.15\. [unregister_server](#unregister_server)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`SettingsServerManager` keeps one [SettingsServer](Class-SettingsServer) per domain, finds them by name and has "all" methods (`load_all()`, `save_all()`, `apply_all()`, `revert_all()`, `reset_all_to_defaults()`) for menus such as "Reset all settings". It also starts the servers while the game starts: for each server it captures the defaults, loads the settings file and applies the values, so that the settings of the player are active before the first scene.

**Startup phases.** A server is started in the phase returned by [`SettingsServer.get_apply_phase()`](Class-SettingsServer#get_apply_phase):

- `SettingsServer.APPLY_PHASE_PRE_DISPLAY`: right after the servers and modules are registered, before [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) is created. Values that the window needs at creation belong here.
- `SettingsServer.APPLY_PHASE_SERVERS`: after the script languages are initialized and the default bus layout is loaded. This is the default.
- `SettingsServer.APPLY_PHASE_SCENE`: in the start of the game after the root window is set up, before the main scene is loaded and before the autoloads are ready. The script domains from `ProjectSettings.settings/general/custom_servers` are created in this phase.

After each phase, `startup_applied` is emitted. A server that is registered after its phase has already passed (for example by a GDExtension) is started at once.

Startup only happens in games, not in the editor and the project manager, and only if `ProjectSettings.settings/general/apply_on_startup` is `true`. When the game exits, queued autosaves are written and the servers created from `ProjectSettings.settings/general/custom_servers` are freed.


**Note:** The API is for the main thread. The registry itself can be read from other threads.

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/settings_server.hpp>
#include <godot_cpp/classes/settings_server_manager.hpp>

SettingsServerManager *manager = SettingsServerManager::get_singleton();
UtilityFunctions::print(manager->get_domains());

SettingsServer *game = manager->get_server("game");
if (game) {
	game->set_value("difficulty", 2);
}

manager->reset_all_to_defaults();
manager->apply_all();
```

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [apply_all](#apply_all)() |
| 0.1.0 | `PackedStringArray` | [get_domains](#get_domains)() const |
| 0.1.0 | `SettingsServer` | [get_server](#get_server)(domain: `StringName`) const |
| 0.1.0 | `SettingsServer[]` | [get_servers](#get_servers)() const |
| 0.1.0 | `SettingsServer.ApplyPhase` | [get_startup_phase](#get_startup_phase)() const |
| 0.1.0 | `String` | [get_storage_folder](#get_storage_folder)() const |
| 0.1.0 | `ResourceTextSerializer.Format` | [get_storage_format](#get_storage_format)() const |
| 0.1.0 | `bool` | [has_dirty_servers](#has_dirty_servers)() const |
| 0.1.0 | `bool` | [has_server](#has_server)(domain: `StringName`) const |
| 0.1.0 | `Error` | [load_all](#load_all)() |
| 0.1.0 | `Error` | [register_server](#register_server)(server: `SettingsServer`) |
| 0.1.0 | `void` | [reset_all_to_defaults](#reset_all_to_defaults)() |
| 0.1.0 | `void` | [revert_all](#revert_all)() |
| 0.1.0 | `Error` | [save_all](#save_all)() |
| 0.1.0 | `void` | [unregister_server](#unregister_server)(domain: `StringName`) |

## Signals

### server_registered(domain: `StringName`)

Emitted when a server was registered.

### server_unregistered(domain: `StringName`)

Emitted when a server was removed from the registry, by `unregister_server()` or because it was freed.

### startup_applied(phase: `SettingsServer.ApplyPhase`)

Emitted after the servers of a startup phase were started. `phase` is a value of `SettingsServer.ApplyPhase`. Not emitted if `ProjectSettings.settings/general/apply_on_startup` is `false`.

## Method Descriptions

### apply_all
`Error` **apply_all**()

Calls [`SettingsServer.apply()`](Class-SettingsServer#apply) on every server. Returns the last error of a server, or `OK`.

### get_domains
`PackedStringArray` **get_domains**() const

Returns the domain names of all registered servers, in the order of registration.

### get_server
`SettingsServer` **get_server**(domain: `StringName`) const

Returns the server of `domain`, or `null` if there is none.

### get_servers
`SettingsServer[]` **get_servers**() const

Returns all registered servers, in the order of registration.

### get_startup_phase
`SettingsServer.ApplyPhase` **get_startup_phase**() const

Returns the last `SettingsServer.ApplyPhase` that startup has reached, or `SettingsServer.APPLY_PHASE_NONE` if startup has not begun (for example in the editor).

### get_storage_folder
`String` **get_storage_folder**() const

Returns the folder of the settings files: `ProjectSettings.settings/general/folder`, by default `"user://settings"`.

### get_storage_format
`ResourceTextSerializer.Format` **get_storage_format**() const

Returns the default text format of the settings files: `ProjectSettings.settings/general/default_format`. A domain with `settings/<domain>/override_format` uses its own `settings/<domain>/format` instead. A format name written by hand into `project.godot` (such as `"json"`) is accepted too; unknown values give `ResourceTextSerializer.FORMAT_INI`. A domain uses INI instead if it can't use the format: `ResourceTextSerializer.FORMAT_CSV` is only for a [RecordSettingsServer](Class-RecordSettingsServer) whose list fits into CSV, and a format whose module is missing is not available (see `ResourceTextSerializer.is_format_available()`).

### has_dirty_servers
`bool` **has_dirty_servers**() const

Returns `true` if any server has pending values that are not applied (see [`SettingsServer.is_dirty()`](Class-SettingsServer#is_dirty)).

### has_server
`bool` **has_server**(domain: `StringName`) const

Returns `true` if a server is registered for `domain`.

### load_all
`Error` **load_all**()

Calls [`SettingsServer.load()`](Class-SettingsServer#load) on every server. A missing file (`ERR_FILE_NOT_FOUND`) is not an error here. Returns the last other error, or `OK`. The values are not applied; call `apply_all()`.

### register_server
`Error` **register_server**(server: `SettingsServer`)

Registers `server` under its domain. Returns `ERR_INVALID_PARAMETER` if `server` is `null` or has no domain, and `ERR_ALREADY_EXISTS` if the domain is taken by another server. Registering the same server twice does nothing. If the phase of the server has already passed, the server is started at once. Emits `server_registered`.

**Note:** The manager does not take ownership. Keep the server alive and free it yourself; a freed server is removed automatically.

### reset_all_to_defaults
`void` **reset_all_to_defaults**()

Calls [`SettingsServer.reset_to_defaults()`](Class-SettingsServer#reset_to_defaults) on every server.

### revert_all
`void` **revert_all**()

Calls [`SettingsServer.revert()`](Class-SettingsServer#revert) on every server.

### save_all
`Error` **save_all**()

Calls [`SettingsServer.save()`](Class-SettingsServer#save) on every server. Returns the last error, or `OK`.

### unregister_server
`void` **unregister_server**(domain: `StringName`)

Removes the server of `domain` from the registry and emits `server_unregistered`. The server is not freed. Reports an error if no server is registered for `domain`.

## Example
**GDScript**
```gdscript
func _ready():
	print(SettingsServerManager.get_domains()) # For example ["audio", "game"].

	var game = SettingsServerManager.get_server(&"game")
	if game:
		game.value_changed.connect(func(name, value): print("%s = %s" % [name, value]))

func _on_reset_all_pressed():
	SettingsServerManager.reset_all_to_defaults()

func _on_apply_pressed():
	SettingsServerManager.apply_all()
	if SettingsServerManager.has_dirty_servers():
		print("Some values could not be applied.")
```

**C#**
```csharp
public override void _Ready()
{
    GD.Print(string.Join(", ", SettingsServerManager.GetDomains()));

    var game = SettingsServerManager.GetServer("game");
    if (game != null)
    {
        game.ValueChanged += (name, value) => GD.Print($"{name} = {value}");
    }
}

private void OnResetAllPressed()
{
    SettingsServerManager.ResetAllToDefaults();
}

private void OnApplyPressed()
{
    SettingsServerManager.ApplyAll();
    if (SettingsServerManager.HasDirtyServers())
    {
        GD.Print("Some values could not be applied.");
    }
}
```
## Guides

- [Guide: Settings-Servers](Settings-Servers)

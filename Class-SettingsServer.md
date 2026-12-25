# SettingsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#15](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/15)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Base class of the settings servers: one domain of player settings (audio, video, language, game options, ...) that is loaded, applied and saved.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [applied(names: `PackedStringArray`)](#appliednames-packedstringarray)<br>
&emsp;4.2\. [confirmation_finished(kept: `bool`)](#confirmation_finishedkept-bool)<br>
&emsp;4.3\. [confirmation_requested(timeout_sec: `float`)](#confirmation_requestedtimeout_sec-float)<br>
&emsp;4.4\. [load_failed(error: `Error`, path: `String`)](#load_failederror-error-path-string)<br>
&emsp;4.5\. [loaded()](#loaded)<br>
&emsp;4.6\. [read_from_engine_finished()](#read_from_engine_finished)<br>
&emsp;4.7\. [reset()](#reset)<br>
&emsp;4.8\. [restart_required(names: `PackedStringArray`)](#restart_requirednames-packedstringarray)<br>
&emsp;4.9\. [save_failed(error: `Error`, path: `String`)](#save_failederror-error-path-string)<br>
&emsp;4.10\. [saved()](#saved)<br>
&emsp;4.11\. [settings_changed(names: `PackedStringArray`)](#settings_changednames-packedstringarray)<br>
&emsp;4.12\. [value_changed(name: `StringName`, value: `Variant`)](#value_changedname-stringname-value-variant)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum ApplyMode](#enum-applymode)<br>
&emsp;5.2\. [enum ApplyPhase](#enum-applyphase)<br>
&emsp;5.3\. [enum ViewportTargetMode](#enum-viewporttargetmode)<br>
&emsp;5.4\. [enum SettingFlags (bitfield)](#enum-settingflags-bitfield)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [apply_mode](#apply_mode)<br>
&emsp;7.2\. [file_path](#file_path)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [_apply](#_apply)<br>
&emsp;8.2\. [_create_settings](#_create_settings)<br>
&emsp;8.3\. [_get_apply_phase](#_get_apply_phase)<br>
&emsp;8.4\. [_get_domain](#_get_domain)<br>
&emsp;8.5\. [_get_format_version](#_get_format_version)<br>
&emsp;8.6\. [_is_value_supported](#_is_value_supported)<br>
&emsp;8.7\. [_migrate](#_migrate)<br>
&emsp;8.8\. [_read_from_engine](#_read_from_engine)<br>
&emsp;8.9\. [_validate_value](#_validate_value)<br>
&emsp;8.10\. [_value_applied](#_value_applied)<br>
&emsp;8.11\. [apply](#apply)<br>
&emsp;8.12\. [apply_with_confirmation](#apply_with_confirmation)<br>
&emsp;8.13\. [bind_setting_callbacks](#bind_setting_callbacks)<br>
&emsp;8.14\. [bind_setting_property](#bind_setting_property)<br>
&emsp;8.15\. [bind_setting_singleton_property](#bind_setting_singleton_property)<br>
&emsp;8.16\. [cancel_confirmation](#cancel_confirmation)<br>
&emsp;8.17\. [clear_session_override](#clear_session_override)<br>
&emsp;8.18\. [confirm_changes](#confirm_changes)<br>
&emsp;8.19\. [get_applied_settings](#get_applied_settings)<br>
&emsp;8.20\. [get_applied_value](#get_applied_value)<br>
&emsp;8.21\. [get_apply_phase](#get_apply_phase)<br>
&emsp;8.22\. [get_confirmation_time_left](#get_confirmation_time_left)<br>
&emsp;8.23\. [get_default_settings](#get_default_settings)<br>
&emsp;8.24\. [get_default_value](#get_default_value)<br>
&emsp;8.25\. [get_dirty_setting_names](#get_dirty_setting_names)<br>
&emsp;8.26\. [get_domain](#get_domain)<br>
&emsp;8.27\. [get_format_version](#get_format_version)<br>
&emsp;8.28\. [get_restart_required_names](#get_restart_required_names)<br>
&emsp;8.29\. [get_setting_flags](#get_setting_flags)<br>
&emsp;8.30\. [get_setting_names](#get_setting_names)<br>
&emsp;8.31\. [get_settings](#get_settings)<br>
&emsp;8.32\. [get_value](#get_value)<br>
&emsp;8.33\. [has_session_override](#has_session_override)<br>
&emsp;8.34\. [has_setting](#has_setting)<br>
&emsp;8.35\. [has_unsaved_changes](#has_unsaved_changes)<br>
&emsp;8.36\. [is_confirmation_pending](#is_confirmation_pending)<br>
&emsp;8.37\. [is_dirty](#is_dirty)<br>
&emsp;8.38\. [is_setting_bound](#is_setting_bound)<br>
&emsp;8.39\. [is_started](#is_started)<br>
&emsp;8.40\. [is_value_supported](#is_value_supported)<br>
&emsp;8.41\. [load](#load)<br>
&emsp;8.42\. [read_from_engine](#read_from_engine)<br>
&emsp;8.43\. [reset_to_defaults](#reset_to_defaults)<br>
&emsp;8.44\. [reset_value](#reset_value)<br>
&emsp;8.45\. [revert](#revert)<br>
&emsp;8.46\. [save](#save)<br>
&emsp;8.47\. [set_session_override](#set_session_override)<br>
&emsp;8.48\. [set_setting_flags](#set_setting_flags)<br>
&emsp;8.49\. [set_value](#set_value)<br>
&emsp;8.50\. [snap_float](#snap_float)<br>
&emsp;8.51\. [unbind_setting](#unbind_setting)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description

A `SettingsServer` manages one **domain** of settings, for example `"audio"` or `"game"`: it loads the values from a file of the player, pushes them to the engine, reads the engine state back and saves the changes. [SettingsServerManager](Class-SettingsServerManager) keeps all settings servers and applies them while the game starts.

- **Values:** the stored properties of the [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) the domain creates in [_create_settings](#_create_settings).
- **Three copies:** defaults ([get_default_settings](#get_default_settings)), applied ([get_applied_settings](#get_applied_settings)) and pending ([get_settings](#get_settings)).
- **Apply, confirm, save:** [apply_mode](#apply_mode), [apply_with_confirmation](#apply_with_confirmation), [file_path](#file_path). Cases: [What Applies When](#what-applies-when).
- **Your own domain:** extend `SettingsServer`, implement [_get_domain](#_get_domain) and [_create_settings](#_create_settings), and list the script in `ProjectSettings.settings/general/custom_servers`. `SettingsServerManager` creates and starts it.
- **Threads and platforms:** main thread only, signals too. Settings files are in `user://`, on all platforms, including the Web export.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `ApplyMode` | [apply_mode](#apply_mode) |  |
| 0.1.0 | `String` | [file_path](#file_path) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [_apply](#_apply)(settings: `Resource`, names: `PackedStringArray`) virtual |
| 0.1.0 | `Resource` | [_create_settings](#_create_settings)() virtual const |
| 0.1.0 | `ApplyPhase` | [_get_apply_phase](#_get_apply_phase)() virtual const |
| 0.1.0 | `StringName` | [_get_domain](#_get_domain)() virtual const |
| 0.1.0 | `int` | [_get_format_version](#_get_format_version)() virtual const |
| 0.1.0 | `bool` | [_is_value_supported](#_is_value_supported)(name: `StringName`) virtual const |
| 0.1.0 | `Dictionary` | [_migrate](#_migrate)(from_version: `int`, data: `Dictionary`) virtual |
| 0.1.0 | `void` | [_read_from_engine](#_read_from_engine)(settings: `Resource`) virtual |
| 0.1.0 | `Variant` | [_validate_value](#_validate_value)(name: `StringName`, value: `Variant`) virtual const |
| 0.1.0 | `void` | [_value_applied](#_value_applied)(name: `StringName`, value: `Variant`) virtual |
| 0.1.0 | `Error` | [apply](#apply)() |
| 0.1.0 | `Error` | [apply_with_confirmation](#apply_with_confirmation)(timeout_sec: `float` = `-1.0`) |
| 0.1.0 | `void` | [bind_setting_callbacks](#bind_setting_callbacks)(name: `StringName`, setter: `Callable`, getter: `Callable`, flags: `SettingFlags` = `0`) |
| 0.1.0 | `void` | [bind_setting_property](#bind_setting_property)(name: `StringName`, target: `Object`, property: `StringName`, flags: `SettingFlags` = `0`) |
| 0.1.0 | `void` | [bind_setting_singleton_property](#bind_setting_singleton_property)(name: `StringName`, singleton: `StringName`, property: `StringName`, flags: `SettingFlags` = `0`) |
| 0.1.0 | `void` | [cancel_confirmation](#cancel_confirmation)() |
| 0.1.0 | `void` | [clear_session_override](#clear_session_override)(name: `StringName`) |
| 0.1.0 | `void` | [confirm_changes](#confirm_changes)() |
| 0.1.0 | `Resource` | [get_applied_settings](#get_applied_settings)() const |
| 0.1.0 | `Variant` | [get_applied_value](#get_applied_value)(name: `StringName`) const |
| 0.1.0 | `ApplyPhase` | [get_apply_phase](#get_apply_phase)() const |
| 0.1.0 | `float` | [get_confirmation_time_left](#get_confirmation_time_left)() const |
| 0.1.0 | `Resource` | [get_default_settings](#get_default_settings)() const |
| 0.1.0 | `Variant` | [get_default_value](#get_default_value)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_dirty_setting_names](#get_dirty_setting_names)() const |
| 0.1.0 | `StringName` | [get_domain](#get_domain)() const |
| 0.1.0 | `int` | [get_format_version](#get_format_version)() const |
| 0.1.0 | `PackedStringArray` | [get_restart_required_names](#get_restart_required_names)() const |
| 0.1.0 | `SettingFlags` | [get_setting_flags](#get_setting_flags)(name: `StringName`) const |
| 0.1.0 | `PackedStringArray` | [get_setting_names](#get_setting_names)() const |
| 0.1.0 | `Resource` | [get_settings](#get_settings)() const |
| 0.1.0 | `Variant` | [get_value](#get_value)(name: `StringName`) const |
| 0.1.0 | `bool` | [has_session_override](#has_session_override)(name: `StringName`) const |
| 0.1.0 | `bool` | [has_setting](#has_setting)(name: `StringName`) const |
| 0.1.0 | `bool` | [has_unsaved_changes](#has_unsaved_changes)() const |
| 0.1.0 | `bool` | [is_confirmation_pending](#is_confirmation_pending)() const |
| 0.1.0 | `bool` | [is_dirty](#is_dirty)() const |
| 0.1.0 | `bool` | [is_setting_bound](#is_setting_bound)(name: `StringName`) const |
| 0.1.0 | `bool` | [is_started](#is_started)() const |
| 0.1.0 | `bool` | [is_value_supported](#is_value_supported)(name: `StringName`) const |
| 0.1.0 | `Error` | [load](#load)() |
| 0.1.0 | `void` | [read_from_engine](#read_from_engine)() |
| 0.1.0 | `void` | [reset_to_defaults](#reset_to_defaults)() |
| 0.1.0 | `void` | [reset_value](#reset_value)(name: `StringName`) |
| 0.1.0 | `void` | [revert](#revert)() |
| 0.1.0 | `Error` | [save](#save)() |
| 0.1.0 | `void` | [set_session_override](#set_session_override)(name: `StringName`, value: `Variant`) |
| 0.1.0 | `void` | [set_setting_flags](#set_setting_flags)(name: `StringName`, flags: `SettingFlags`) |
| 0.1.0 | `void` | [set_value](#set_value)(name: `StringName`, value: `Variant`) |
| 0.1.0 | `float` | [snap_float](#snap_float)(value: `float`, step: `float` = `0.001`, offset: `float` = `0.0`) static |
| 0.1.0 | `void` | [unbind_setting](#unbind_setting)(name: `StringName`) |

## Signals

### applied(names: `PackedStringArray`)

Emitted after values were pushed to the engine, with the names of the values. Also emitted when a pending confirmation is canceled and the old values are restored.

### confirmation_finished(kept: `bool`)

Emitted when a confirmation ends. `kept` is `true` after `confirm_changes()` and `false` after `cancel_confirmation()` or when the time is over.

### confirmation_requested(timeout_sec: `float`)

Emitted when `apply_with_confirmation()` starts waiting. Show a dialog with a countdown (`get_confirmation_time_left()`) and call `confirm_changes()` or `cancel_confirmation()`.

### load_failed(error: `Error`, path: `String`)

Emitted by `load()` when the file at `path` exists but can't be read or is not valid, or there is no path; `error` is the error that `load()` returns. The defaults are used; `loaded` follows. Not emitted when there is no file yet (the normal first start).

### loaded()

Emitted when `load()` has finished, also if there was no file or the file was not valid (then after `load_failed`).

### read_from_engine_finished()

Emitted when `read_from_engine()` has finished.

### reset()

Emitted by `reset_to_defaults()`, after `value_changed` for the changed values.

### restart_required(names: `PackedStringArray`)

Emitted when the list of `get_restart_required_names()` changes: a value with `SETTING_FLAG_RESTART_REQUIRED` was applied and differs from the value the engine started with, or was applied back to it. `names` is the whole list after the change; an empty list means that no restart is needed any more. Not emitted while the server starts.

### save_failed(error: `Error`, path: `String`)

Emitted by `save()` (also a save queued by autosave) when the file at `path` can't be written; `error` is the error that `save()` returns. The file keeps its old content and `has_unsaved_changes()` stays `true`. Show a message, or try another path with `file_path`.

### saved()

Emitted when `save()` has written the file.

### settings_changed(names: `PackedStringArray`)

Emitted once after an operation that changed pending values, with the names of all changed values: `set_value()` (and `reset_value()`), `revert()`, `reset_to_defaults()`, `load()`, `read_from_engine()`, and a confirmation that was canceled or timed out. Not emitted when nothing changed. Connect a whole options menu to this signal instead of `value_changed`, which is emitted per value and not by `load()` and `read_from_engine()`. In `APPLY_MODE_IMMEDIATE` it comes before `applied`.

### value_changed(name: `StringName`, value: `Variant`)

Emitted when the pending value of a setting changed, with the new value: by `set_value()`, `reset_value()`, `revert()`, `reset_to_defaults()` and a canceled confirmation. In `APPLY_MODE_MANUAL` this is before the value is applied. `load()` and `read_from_engine()` emit only `settings_changed`.

## Enumerations

### enum ApplyMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `APPLY_MODE_IMMEDIATE` | 0 | `set_value()` and the other changes are applied at once. |
| 0.1.0 | `APPLY_MODE_MANUAL` | 1 | Changes stay pending until `apply()` is called, and can be dropped with `revert()`. |

### enum ApplyPhase

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `APPLY_PHASE_NONE` | -1 | No phase: [SettingsServerManager](Class-SettingsServerManager) has not started any phase yet (see [`SettingsServerManager.get_startup_phase()`](Class-SettingsServerManager#get_startup_phase)). |
| 0.1.0 | `APPLY_PHASE_PRE_DISPLAY` | 0 | Started right after the servers and modules are registered, before the [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) is created. Use it for values that the window needs at creation, such as the window mode or the rendering driver. |
| 0.1.0 | `APPLY_PHASE_SERVERS` | 1 | Started after all servers and the script languages are initialized and the default bus layout is loaded. This is the default phase. |
| 0.1.0 | `APPLY_PHASE_SCENE` | 2 | Started after the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) and the root window exist, before the main scene is loaded and before the `_ready()` of the autoloads. Script domains from `ProjectSettings.settings/general/custom_servers` are started in this phase. |
| 0.1.0 | `APPLY_PHASE_MAX` | 3 | Represents the size of the `ApplyPhase` enum. |

### enum ViewportTargetMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `VIEWPORT_TARGET_ROOT_ONLY` | 0 | The per-viewport values of a graphics settings server ([RenderQualitySettingsServer](Class-RenderQualitySettingsServer), [ShadowSettingsServer](Class-ShadowSettingsServer), [TextureSettingsServer](Class-TextureSettingsServer)) go to the root viewport and to the viewports added with the server's `add_viewport()` only. |
| 0.1.0 | `VIEWPORT_TARGET_GROUP` | 1 | The per-viewport values also go to every [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html) in the server's group (`get_viewport_group()`), also when it enters the tree later. The default. |
| 0.1.0 | `VIEWPORT_TARGET_ALL_VIEWPORTS` | 2 | The per-viewport values also go to every viewport in [ViewportServer](Class-ViewportServer) ([SubViewport](https://docs.godotengine.org/en/stable/classes/class_subviewport.html)s, embedded and native [Window](https://docs.godotengine.org/en/stable/classes/class_window.html)s), also when it enters the tree later. |

### enum SettingFlags (bitfield)

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `SETTING_FLAG_NONE` | 0 | No flags. |
| 0.1.0 | `SETTING_FLAG_RESTART_REQUIRED` | 1 | The engine reads the value only at startup. After it was applied, the setting is listed in `get_restart_required_names()` and `restart_required` is emitted. |
| 0.1.0 | `SETTING_FLAG_CONFIRM` | 2 | Changes of the value go through `apply_with_confirmation()`, also in `APPLY_MODE_IMMEDIATE`. Use it for values that can make the game unusable, such as the video mode. |
| 0.1.0 | `SETTING_FLAG_NO_ENGINE_TARGET` | 4 | The value is only stored for the game and never pushed to the engine, even if a binding exists. |

## What Applies When

A game can follow a server by its signals alone.

| When | What applies or shows |
|---|---|
| [apply_mode](#apply_mode) is `APPLY_MODE_IMMEDIATE` (the default) | Every `set_value()` calls `apply()` at once. Values with `SETTING_FLAG_CONFIRM` go through the confirmation automatically. |
| `apply_mode` is `APPLY_MODE_MANUAL` | The changes stay pending until you call `apply()`. `revert()` drops them. |
| A setting has a binding | The binding pushes it to the engine and reads the engine state. |
| A setting has no binding | It is passed to `_apply()`, and `_read_from_engine()` reads it. |
| An operation changes pending values | `settings_changed`, or `value_changed` per value. |
| Values reach the engine | `applied`. |
| A value that needs a restart is applied | `restart_required`. |
| A confirmation starts or ends | `confirmation_requested` and `confirmation_finished`, for the confirmation dialog. |
| The file is read or written | `loaded` and `saved`, on an error `load_failed` and `save_failed`. |
| The settings are reset | `reset`. |
| There is no settings file | `load()` returns `ERR_FILE_NOT_FOUND` and the defaults stay, without a message: this is the normal first start. |
| The settings file is broken | `load()` prints a warning, emits `load_failed` and the defaults are used. The file is not overwritten until the next `save()`. |
| A confirmation is pending | `save()` writes the confirmed state. |
| `ProjectSettings.settings/general/autosave` is on | A save is queued after every `apply()`, see [save](#save). |

## Property Descriptions

### apply_mode
`ApplyMode` **apply_mode**
- `void set_apply_mode(value: ApplyMode)`
- `ApplyMode get_apply_mode()`

When changed values are applied: at once or when `apply()` is called.

- **`APPLY_MODE_IMMEDIATE` (the default):** every `set_value()` calls `apply()` at once.
- **`APPLY_MODE_MANUAL`:** the changes stay pending until you call `apply()`, for an options menu with an "Apply" button. `revert()` drops them.
- **`apply()`** pushes the changed values to the engine and emits `applied`.

### file_path
`String` **file_path**
- `void set_file_path(value: String)`
- `String get_file_path()`

The path of the settings file. The getter returns the path in use, which is the first of:

- the path set with the setter at runtime;
- `<folder>/<file_name>.<extension of the format>` from the project settings, for example `user://settings/audio.ini` (the default) or `user://settings/profiles/audio.json`. The folder is `ProjectSettings.settings/general/folder` (see [`SettingsServerManager.get_storage_folder()`](Class-SettingsServerManager#get_storage_folder)). The file name is `settings/<domain>/file_name` without extension, by default the domain name; it may contain a relative subfolder, which `save()` creates. An absolute path, a path with `..` or an empty folder name is rejected with an error and the domain name is used. The format is `ProjectSettings.settings/general/default_format` (see [`SettingsServerManager.get_storage_format()`](Class-SettingsServerManager#get_storage_format)), or `settings/<domain>/format` if `settings/<domain>/override_format` is `true`. [SettingsServerManager](Class-SettingsServerManager) defines the three settings of the domain group when the domain registers, so the engine domains show them in **Project Settings > Settings** (advanced settings). Script domains from `ProjectSettings.settings/general/custom_servers` define them when the game runs; add them by hand in the editor with these names.

For a path set at runtime, the format is taken from the extension of the path (`ResourceTextSerializer.get_format_from_extension()`): `.json`, `.ini`, `.csv` (only [RecordSettingsServer](Class-RecordSettingsServer)), `.xml`, `.toml`, `.yaml` or `.yml`. An unknown extension, or a format whose module is not in the build, prints an error once that names the domain and the path; the file is then read and written in the format of `ProjectSettings.settings/general/default_format` (or of its domain group `settings/<domain>/`).

- **One file per domain.** By default it is `user://settings/<domain>.ini`, plain INI that players can edit: the folder `user://settings` and the domain name as the file name. A relative subfolder looks like `profiles/audio`.
- **Other formats:** `.json`, `.xml`, `.toml` and `.yaml` (see `ResourceTextSerializer.Format` and [`SettingsServerManager.get_storage_format()`](Class-SettingsServerManager#get_storage_format)). A [RecordSettingsServer](Class-RecordSettingsServer) can also use `.csv`.
- **A format that is not available** (TOML or YAML with its module disabled) falls back to INI with a warning.
- **In the file:** the entry `metadata/settings_version` with `get_format_version()`. If it is older than the current version, `_migrate()` converts the data when the file is loaded.

**Note:** Use a `user://` path. `res://` is read-only in exported games, and on the Web only `user://` is writable (kept in IndexedDB); absolute paths work on desktop platforms only.

## Method Descriptions

### _apply
`void` **_apply**(settings: `Resource`, names: `PackedStringArray`) virtual

Called by `apply()` to push values that have no binding to the engine. `settings` is the settings resource to apply (including session overrides), `names` are the names of the values that changed and have no binding. Values with a binding are pushed by the binding and are not part of `names`.

### _create_settings
`Resource` **_create_settings**() virtual const

Returns a new [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) whose stored properties (for example `@export` variables) are the settings of this domain, with the default values of the class. Called once, the first time the settings are needed. Required. If it returns `null`, an error is printed and an empty [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) is used.

After this call, the engine state is read into the resource (`_read_from_engine()` and the getters of the bindings), and the optional defaults from `settings/<domain>/defaults` are applied. The result becomes `get_default_settings()`.

Properties named `script` or starting with `resource_`, `metadata/` or `__`, and properties without storage usage, are not settings.

### _get_apply_phase
`ApplyPhase` **_get_apply_phase**() virtual const

Returns the `ApplyPhase` in which [SettingsServerManager](Class-SettingsServerManager) starts this server while the game starts. The default is `APPLY_PHASE_SERVERS`. `APPLY_PHASE_NONE` and values outside the range of `ApplyPhase` are clamped to the first or the last phase.

**Note:** A script domain listed in `ProjectSettings.settings/general/custom_servers` is created in `APPLY_PHASE_SCENE`, the latest phase, and is started at once, whatever this method returns: scripts can't run before the [DisplayServer](https://docs.godotengine.org/en/stable/classes/class_displayserver.html) exists. Only a domain written in C++ (an engine module or a GDExtension registered at the servers level) can start in `APPLY_PHASE_PRE_DISPLAY` or `APPLY_PHASE_SERVERS`. A domain registered after its phase (for example by an autoload) is started when it is registered.

### _get_domain
`StringName` **_get_domain**() virtual const

Returns the name of the domain, for example `&"game"`. Required. It is used as the file name (`user://settings/<domain>.ini`) and as the key in [SettingsServerManager](Class-SettingsServerManager). It must not change while the server is registered.

### _get_format_version
`int` **_get_format_version**() virtual const

Returns the version of the settings format of this domain. The default is `1`. It is written to the file as `metadata/settings_version`. Increase it when you rename or convert values, and convert the old data in `_migrate()`.

### _is_value_supported
`bool` **_is_value_supported**(name: `StringName`) virtual const

Returns `false` if the setting `name` is not supported on the current platform or hardware, so that a menu can hide or disable it. The default is `true`. `is_value_supported()` calls this and returns `false` for names that are not settings of the domain.

### _migrate
`Dictionary` **_migrate**(from_version: `int`, data: `Dictionary`) virtual

Called by `load()` when the file was written with a version lower than `get_format_version()`. `data` is the content of the file in the layout of the JSON format (keys are the setting names). Return the data converted to the current version. Metadata keys (`$type`, `metadata/*`) are not meant to be changed. Not called for files without `metadata/settings_version` and not for CSV files. If the file has a higher version than the game, a warning is printed and the data is read as it is.

### _read_from_engine
`void` **_read_from_engine**(settings: `Resource`) virtual

Called by `read_from_engine()` and while the defaults are captured. Write the current engine state of the values that have no binding into `settings`. Values with a binding are read through the binding.

### _validate_value
`Variant` **_validate_value**(name: `StringName`, value: `Variant`) virtual const

Called by `set_value()`, `set_session_override()` and `load()` for every value, after the built-in checks (range hints are clamped, enum hints are rejected with an error and the old value is kept). Return the value to use, for example a corrected value. The default returns `value` unchanged.

### _value_applied
`void` **_value_applied**(name: `StringName`, value: `Variant`) virtual

Called once per value after it reached the engine and the applied copy is updated, before `applied` is emitted. `value` is the value the engine uses now (a session override wins over the stored value). It is called by `apply()` (also at startup after the file is loaded, and after `reset_to_defaults()` in `APPLY_MODE_IMMEDIATE`), by `apply_with_confirmation()`, by `cancel_confirmation()` for the restored values, and when a session override is set or cleared. It is not called for pending changes in `APPLY_MODE_MANUAL`, nor by `confirm_changes()` (the values reached the engine already). Values with `SETTING_FLAG_NO_ENGINE_TARGET` are included: they count as applied when `apply()` stores them.

Emit the typed signals of your domain here, for example `volume_changed(volume)`, so the game does not compare value names. The built-in domains emit theirs from the C++ counterpart of this method, for example `bus_volume_changed` of [AudioBusSettingsServer](Class-AudioBusSettingsServer).

### apply
`Error` **apply**()

Pushes all values that differ between the pending and the applied copy to the engine, makes the pending copy the applied one, emits `applied` and queues an autosave. Returns `OK` when there is nothing to apply.

**Bindings.** A setting is pushed to the engine in one of three ways:

- a property of an object (`bind_setting_property()`),
- a property of an engine singleton (`bind_setting_singleton_property()`),
- two callables (`bind_setting_callbacks()`).

Settings without a binding are passed to `_apply()`. The same bindings are used to read the engine state in `read_from_engine()` and for the defaults. Use `SettingFlags` to mark values that need a restart or a confirmation.

If one of the changed values has `SETTING_FLAG_CONFIRM` (and the server is not starting), `apply_with_confirmation()` is called instead and its result is returned. Values with `SETTING_FLAG_RESTART_REQUIRED` are listed in `get_restart_required_names()` and reported with `restart_required`.

If a confirmation is pending (`is_confirmation_pending()`), it is kept first (`confirm_changes()`: `confirmation_finished` with `true`): the player changed more settings while the confirmation dialog was open, so the pending values work. A later `cancel_confirmation()` only reverts the values of a new confirmation.

### apply_with_confirmation
`Error` **apply_with_confirmation**(timeout_sec: `float` = `-1.0`)

Applies the pending changes like `apply()`, keeps a backup of the previous applied state and waits for `confirm_changes()`. If it is not called within `timeout_sec` seconds, `cancel_confirmation()` restores the backup. A negative `timeout_sec` uses `ProjectSettings.settings/general/confirmation_timeout`. Emits `confirmation_requested`.

The changes are not saved until they are confirmed. Returns `OK` when there is nothing to apply. If a confirmation is already pending, it is kept first (`confirm_changes()`), then the new confirmation starts with its own backup and timeout.

- **What it is for:** the old values come back when the player does not confirm in time, for example when a new video mode shows a black screen.
- **The timeout** is checked every frame of the [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) (`SceneTree.process_frame`). Without a [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html) call `confirm_changes()` or `cancel_confirmation()` yourself.
- **Automatic:** in `APPLY_MODE_IMMEDIATE`, values with `SETTING_FLAG_CONFIRM` go through the confirmation automatically.

### bind_setting_callbacks
`void` **bind_setting_callbacks**(name: `StringName`, setter: `Callable`, getter: `Callable`, flags: `SettingFlags` = `0`)

Binds the setting `name` to two callables: `setter` is called with the new value to push it to the engine, `getter` is called without arguments and returns the current engine value (used by `read_from_engine()` and for the defaults). `getter` can be invalid if the engine state can't be read. Replaces an earlier binding of the same setting. Reports an error if `setter` is not valid.

### bind_setting_property
`void` **bind_setting_property**(name: `StringName`, target: `Object`, property: `StringName`, flags: `SettingFlags` = `0`)

Binds the setting `name` to the property `property` of `target`. The server keeps only the instance ID of `target`; if the object is freed, a warning is printed when the value is pushed.

### bind_setting_singleton_property
`void` **bind_setting_singleton_property**(name: `StringName`, singleton: `StringName`, property: `StringName`, flags: `SettingFlags` = `0`)

Binds the setting `name` to the property `property` of the engine singleton called `singleton`, for example `&"Engine"` with `&"max_fps"`. The singleton is looked up each time, so it only has to exist when the value is pushed; otherwise a warning is printed.

### cancel_confirmation
`void` **cancel_confirmation**()

Restores the state from before `apply_with_confirmation()`, pushes the old values to the engine and emits `value_changed` and `applied` for them and `confirmation_finished` with `false`. Does nothing if no confirmation is pending. Called automatically when the timeout ends.

### clear_session_override
`void` **clear_session_override**(name: `StringName`)

Removes the session override of the setting `name` and pushes the applied value to the engine again. Does nothing if there is no override.

### confirm_changes
`void` **confirm_changes**()

Keeps the changes of `apply_with_confirmation()`, queues an autosave and emits `confirmation_finished` with `true`. Does nothing if no confirmation is pending.

### get_applied_settings
`Resource` **get_applied_settings**() const

Returns the settings resource with the values the engine uses now. Do not change it; use `set_value()`.

### get_applied_value
`Variant` **get_applied_value**(name: `StringName`) const

Returns the applied value of the setting `name`. Reports an error and returns `null` if the domain has no such setting.

### get_apply_phase
`ApplyPhase` **get_apply_phase**() const

Returns the phase in which [SettingsServerManager](Class-SettingsServerManager) starts this server, from `_get_apply_phase()`. The default is `APPLY_PHASE_SERVERS`.

### get_confirmation_time_left
`float` **get_confirmation_time_left**() const

Returns the seconds left until a pending confirmation is canceled, or `0.0` if no confirmation is pending.

### get_default_settings
`Resource` **get_default_settings**() const

Returns the settings resource with the default values: the values a player gets without a settings file. Do not change it.

The defaults are built in this order:

1. The default values of the class.
2. The engine state captured at startup (`_read_from_engine()` and the getters of the bindings).
3. An optional `res://` resource named in the project setting `settings/<domain>/defaults`, for example `settings/audio/defaults = "res://audio_defaults.tres"`. Only the properties that exist in both resources are taken from that resource.

### get_default_value
`Variant` **get_default_value**(name: `StringName`) const

Returns the default value of the setting `name`. Reports an error and returns `null` if the domain has no such setting.

### get_dirty_setting_names
`PackedStringArray` **get_dirty_setting_names**() const

Returns the names of the settings whose pending value differs from the applied value.

### get_domain
`StringName` **get_domain**() const

Returns the name of the domain, from `_get_domain()`.

### get_format_version
`int` **get_format_version**() const

Returns the version of the settings format, from `_get_format_version()`. The default is `1`.

### get_restart_required_names
`PackedStringArray` **get_restart_required_names**() const

Returns the names of the settings with `SETTING_FLAG_RESTART_REQUIRED` whose applied value differs from the value the engine started with. Their new values take effect after a restart. A name is removed when its value is applied back to the value of the start (also by `cancel_confirmation()` or `reset_to_defaults()`), and the list is cleared when [SettingsServerManager](Class-SettingsServerManager) starts the server. Before the server is started, the defaults are the values of the start.

### get_setting_flags
`SettingFlags` **get_setting_flags**(name: `StringName`) const

Returns the `SettingFlags` of the setting `name`. Returns `SETTING_FLAG_NONE` for settings without flags.

### get_setting_names
`PackedStringArray` **get_setting_names**() const

Returns the names of all settings of the domain: the stored properties of the settings resource.

### get_settings
`Resource` **get_settings**() const

Returns the pending settings resource, with the values that `set_value()` changed. Do not change it directly; use `set_value()`, so that validation, signals and `apply()` are not skipped. `get_dirty_setting_names()` lists the values that differ from the applied copy.

### get_value
`Variant` **get_value**(name: `StringName`) const

Returns the pending value of the setting `name`. In `APPLY_MODE_IMMEDIATE` this is also the applied value. Reports an error and returns `null` if the domain has no such setting.

### has_session_override
`bool` **has_session_override**(name: `StringName`) const

Returns `true` if the setting `name` has a session override.

### has_setting
`bool` **has_setting**(name: `StringName`) const

Returns `true` if the domain has a setting called `name`.

### has_unsaved_changes
`bool` **has_unsaved_changes**() const

Returns `true` if values were applied since the last successful `save()` and the file is not up to date. Not set by changes that are only pending, and not by changes that wait for a confirmation.

### is_confirmation_pending
`bool` **is_confirmation_pending**() const

Returns `true` while `apply_with_confirmation()` waits for `confirm_changes()`.

### is_dirty
`bool` **is_dirty**() const

Returns `true` if there are pending values that are not applied (`get_dirty_setting_names()` is not empty).

### is_setting_bound
`bool` **is_setting_bound**(name: `StringName`) const

Returns `true` if the setting `name` has a binding to the engine.

### is_started
`bool` **is_started**() const

Returns `true` if [SettingsServerManager](Class-SettingsServerManager) has started the server: the defaults are captured, the file is loaded and the values are applied.

### is_value_supported
`bool` **is_value_supported**(name: `StringName`) const

Returns `true` if the domain has a setting `name` and `_is_value_supported()` does not report it as unsupported on this platform.

### load
`Error` **load**()

Reads the settings file into the pending copy: the defaults, with the values from the file on top. Values that are missing in the file keep their default. Values from the file are validated (`_validate_value()`) and old files are converted with `_migrate()`. Emits `settings_changed` with the values that changed and then `loaded`. Nothing is pushed to the engine; call `apply()` to use the values ([SettingsServerManager](Class-SettingsServerManager) does this at startup).

Returns `ERR_FILE_NOT_FOUND` if there is no file yet; the defaults are used and no warning is printed: this is the normal first start. Returns an error code, prints a warning, emits `load_failed` and uses the defaults if the file can't be read or is not valid; the file is not overwritten until the next `save()`.

### read_from_engine
`void` **read_from_engine**()

Reads the current engine state of the bound values (and `_read_from_engine()`) into the pending copy and makes it the applied copy. Use it after the engine changed a value by other means, for example the window was resized by the player. Emits `settings_changed` with the values that changed, then `read_from_engine_finished`. Values without a getter keep their pending value.

### reset_to_defaults
`void` **reset_to_defaults**()

Sets all pending values to the defaults, clears the session overrides of the changed values and emits `value_changed` for each changed value, `settings_changed` once and `reset`. In `APPLY_MODE_IMMEDIATE` the defaults are applied at once.

### reset_value
`void` **reset_value**(name: `StringName`)

Sets the setting `name` to its default value, like `set_value()`. Reports an error if the domain has no such setting.

### revert
`void` **revert**()

Drops all pending changes: the pending copy is set to the applied copy. Emits `value_changed` for each changed value and `settings_changed` once.

### save
`Error` **save**()

Writes the applied state to the settings file and creates the folder if needed. While a confirmation is pending, the state from before the confirmation is written. With `ProjectSettings.settings/general/only_changed_values`, only values that differ from the defaults are written (INI and JSON). Values are compared by their stored properties, like `is_dirty()`: the list of a [RecordSettingsServer](Class-RecordSettingsServer) is not written while its entries have the values of the default entries, even though they are other resources. Emits `saved`. Returns an error code, prints an error and emits `save_failed` if the file can't be written (also when the text can't be built, the folder can't be created or the path is read-only, such as `res://` in an exported game).

**Note:** Pending values that are not applied are not saved. A save that was queued by autosave is cleared.

- **Only changed values:** XML, TOML and YAML files always hold all values. Because INI and JSON files hold only the changed values, values added in a game update reach players who never changed them.
- **Autosave:** with `ProjectSettings.settings/general/autosave`, a save is queued after every `apply()` and runs at the end of the frame, at most once per frame.
- **Why:** this is needed on the Web, where `user://` is synchronized to IndexedDB asynchronously and the game gets no notification on exit, and on Android, where the process can be killed after the game is paused.
- **On exit:** [SettingsServerManager](Class-SettingsServerManager) runs queued saves.

### set_session_override
`void` **set_session_override**(name: `StringName`, value: `Variant`)

Pushes `value` for the setting `name` to the engine without changing the stored value, for example from a command line argument. The override is validated, never saved, and does not change `get_value()`. It stays until `clear_session_override()`, `set_value()` for the same setting, or `reset_to_defaults()`.

### set_setting_flags
`void` **set_setting_flags**(name: `StringName`, flags: `SettingFlags`)

Sets the `SettingFlags` of the setting `name`. The setting does not need a binding.

### set_value
`void` **set_value**(name: `StringName`, value: `Variant`)

Changes the pending value of the setting `name`. The value is validated first (a `float` is snapped to the step of its range hint or to `0.001` with `snap_float()`, range hints are clamped, invalid enum values are rejected with an error, then `_validate_value()` is called and a `float` it returns is snapped again). A session override of the setting is removed. If the value changed, `value_changed` and `settings_changed` are emitted and, in `APPLY_MODE_IMMEDIATE`, `apply()` is called. Reports an error if the domain has no such setting.

### snap_float
`float` **snap_float**(value: `float`, step: `float` = `0.001`, offset: `float` = `0.0`) static

Returns `value` with at most three decimals, as the settings servers store every `float` setting: snapped to `step` relative to `offset` (a step below `0.001` counts as `0.001`), then to `0.001`. `-0.0` becomes `0.0`; infinite and NaN values are returned unchanged.

The settings servers use the step and the minimum of the property's range hint (`"-80,24,0.1"` snaps to `0.1`); a `float` without a range hint or with a smaller step is snapped to `0.001`. This applies to `set_value()`, session overrides, loaded files, defaults, values read from the engine and the float fields of list entries ([RecordSettingsServer](Class-RecordSettingsServer)). `get_value()`, `get_applied_value()`, `get_default_value()` and `value_changed` return the snapped value, also for a setting stored as a 32-bit float (`0.2`, not `0.20000000298023224`).

**GDScript**
```gdscript
print(SettingsServer.snap_float(0.30000000000000004)) # 0.3
print(SettingsServer.snap_float(-6.0206, 0.1)) # -6.0
print(SettingsServer.snap_float(-0.0000014)) # 0.0
```

**C#**
```csharp
GD.Print(SettingsServer.SnapFloat(0.30000000000000004)); // 0.3
GD.Print(SettingsServer.SnapFloat(-6.0206, 0.1)); // -6
GD.Print(SettingsServer.SnapFloat(-0.0000014)); // 0
```

### unbind_setting
`void` **unbind_setting**(name: `StringName`)

Removes the binding of the setting `name`. The flags of the setting are removed with it.

## Example
**GDScript**
```gdscript
# game_settings_resource.gd
class_name GameSettingsResource
extends Resource

@export_range(0.0, 1.0, 0.01) var music_volume := 0.8
@export_enum("Easy", "Normal", "Hard") var difficulty := 1
@export var show_hints := true

# game_settings.gd, listed in settings/general/custom_servers.
extends SettingsServer

func _get_domain() -> StringName:
	return &"game"

func _create_settings() -> Resource:
	return GameSettingsResource.new()

func _apply(settings: Resource, names: PackedStringArray) -> void:
	if "music_volume" in names:
		var bus = AudioServer.get_bus_index("Music")
		AudioServer.set_bus_volume_db(bus, linear_to_db(settings.music_volume))

# Anywhere in the game:
func _on_difficulty_selected(index):
	var game = SettingsServerManager.get_server(&"game")
	game.set_value("difficulty", index) # Applied and saved to user://settings/game.ini.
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

// GameSettings.cs, listed in settings/general/custom_servers.
public partial class GameSettings : SettingsServer
{
    public override StringName _GetDomain() => "game";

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

**Note:** In C#, the settings server of a C++ domain that is an engine singleton is reached through its `Singleton` property, for example `AudioDeviceSettingsServer.Singleton.Apply()`. The generator only puts the methods of the class itself into the static class, so the methods of `SettingsServer` are not available as `AudioDeviceSettingsServer.Apply()`.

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

	Ref<Resource> _create_settings() const override {
		Ref<GameSettingsResource> settings; // A Resource class of your extension.
		settings.instantiate();
		return settings;
	}

	void _apply(const Ref<Resource> &p_settings, const PackedStringArray &p_names) override {
		UtilityFunctions::print("Applied: ", p_names);
	}
};

// In the initialization callback of level MODULE_INITIALIZATION_LEVEL_SCENE:
GDREGISTER_CLASS(GameSettings);
GameSettings *game = memnew(GameSettings);
SettingsServerManager::get_singleton()->register_server(game);

// Anywhere in the game:
game->set_value("difficulty", 2);

// In the termination callback: free the server (it unregisters itself).
memdelete(game);
```

## Guides

- [Guide: Settings-Servers](Settings-Servers)
- [Accessibility Settings](Accessibility-Settings)
- [Audio Bus Settings](Audio-Bus-Settings)
- [Audio Device Settings](Audio-Device-Settings)
- [Camera 3D Settings](Camera-3D-Settings)
- [Engine Settings](Engine-Settings)
- [Graphics Presets](Graphics-Presets)
- [Input Settings](Input-Settings)
- [Language Settings](Language-Settings)
- [Render Effect Settings](Render-Effect-Settings)
- [Render Quality Settings](Render-Quality-Settings)
- [Shadow Settings](Shadow-Settings)
- [Texture Settings](Texture-Settings)
- [Texture Streaming Settings](Texture-Streaming-Settings)
- [Viewport registry](Viewport-Registry)
- [Window Settings](Window-Settings)
- [XR Settings](XR-Settings)

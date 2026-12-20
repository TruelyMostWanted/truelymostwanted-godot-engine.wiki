# StreamingAssetsServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#88](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/88)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Finds the streaming assets of the running game and serves them through the `streaming://` path prefix.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum Mode](#enum-mode)<br>
&emsp;3.2\. [enum Fallback](#enum-fallback)<br>
&emsp;3.3\. [enum Location](#enum-location)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [expand_template](#expand_template)<br>
&emsp;4.2\. [get_exe_name](#get_exe_name)<br>
&emsp;4.3\. [get_fallback](#get_fallback)<br>
&emsp;4.4\. [get_location](#get_location)<br>
&emsp;4.5\. [get_mode](#get_mode)<br>
&emsp;4.6\. [get_os_path](#get_os_path)<br>
&emsp;4.7\. [get_root](#get_root)<br>
&emsp;4.8\. [get_source_folder](#get_source_folder)<br>
&emsp;4.9\. [is_enabled](#is_enabled)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


Streaming assets are files that ship with a game unchanged, outside the import pipeline: videos, large audio files, configuration files, data for native libraries or files that players may replace (mods). They live in one folder of the project, `ProjectSettings.filesystem/streaming_assets/source_folder`, and are turned on with `ProjectSettings.filesystem/streaming_assets/enabled`.

`StreamingAssetsServer` owns these project settings and the locked `streaming://` path prefix of [PathPrefixServer](Class-PathPrefixServer). Once at startup, after the project settings and the main pack are loaded, it finds where the files are on this run (see `Location`) and points `streaming://` there:

- in the editor and in games run from the editor: the source folder of the project (`LOCATION_SOURCE_FOLDER`);
- in `Raw` mode on Windows and Linux: the folder `ProjectSettings.filesystem/streaming_assets/target_folder` next to the executable (`LOCATION_EXTERNAL_FOLDER`);
- in `Raw` mode on macOS and iOS: the same folder inside the bundle resources (`LOCATION_BUNDLE`);
- in `Pack` mode: the streaming pack `ProjectSettings.filesystem/streaming_assets/pack_file` next to the main pack, which is mounted at startup (`LOCATION_PACK`);
- otherwise, with the `Embed` fallback (Android, the Web): the copy of the folder inside the main pack (`LOCATION_EMBEDDED`).

Games read the files the same way on every platform, with [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), [DirAccess](Class-DirAccess) and the runtime loaders:



**C++ (GDExtension)**

The settings need a restart: the location is resolved once. Debug builds and the editor accept the command line argument `--streaming-assets-path=<folder>`, which forces `LOCATION_EXTERNAL_FOLDER` with that folder, for example to test the layout of an export.

**Note:** `streaming://` is read-only except for the source folder in the editor. It can't be replaced or removed with [`PathPrefixServer.register_prefix()`](Class-PathPrefixServer#register_prefix) or [`PathPrefixServer.unregister_prefix()`](Class-PathPrefixServer#unregister_prefix).

**Note:** With `LOCATION_SOURCE_FOLDER` (the editor and games run from it), [DirAccess](Class-DirAccess) lists the source folder as it is, including the `.import` and `.uid` files that exports leave out. Skip them when you list files.

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `String` | [expand_template](#expand_template)(template: `String`, exe_name: `String`) static |
| 0.1.0 | `String` | [get_exe_name](#get_exe_name)() static |
| 0.1.0 | `Fallback` | [get_fallback](#get_fallback)() const |
| 0.1.0 | `Location` | [get_location](#get_location)() const |
| 0.1.0 | `Mode` | [get_mode](#get_mode)() const |
| 0.1.0 | `String` | [get_os_path](#get_os_path)(streaming_path: `String`) const |
| 0.1.0 | `String` | [get_root](#get_root)() const |
| 0.1.0 | `String` | [get_source_folder](#get_source_folder)() const |
| 0.1.0 | `bool` | [is_enabled](#is_enabled)() const |

## Enumerations


### enum Mode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `MODE_RAW` | 0 | The files are shipped unchanged in a folder and read through `streaming://`. |
| 0.1.0 | `MODE_PACK` | 1 | The folder is shipped as a second pack, mounted at startup. The files keep their `res://` paths. |

### enum Fallback

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FALLBACK_EMBED` | 0 | Where there is no external folder or pack, the files stay in the main pack. |
| 0.1.0 | `FALLBACK_NONE` | 1 | Where there is no external folder or pack, the files are not shipped. |

### enum Location

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `LOCATION_SOURCE_FOLDER` | 0 | The editor or a game run from the editor: `streaming://` points to the source folder of the project. |
| 0.1.0 | `LOCATION_EXTERNAL_FOLDER` | 1 | A folder next to the executable (Windows, Linux), or the folder given with `--streaming-assets-path=`. |
| 0.1.0 | `LOCATION_BUNDLE` | 2 | A folder inside the bundle resources (macOS, iOS). |
| 0.1.0 | `LOCATION_EMBEDDED` | 3 | The copy of the source folder inside the main pack (Android, the Web, or a missing folder with the `Embed` fallback). There is no OS path. |
| 0.1.0 | `LOCATION_PACK` | 4 | The streaming pack, mounted at startup. Its files are below the source folder in `res://`. There is no OS path. |
| 0.1.0 | `LOCATION_NONE` | 5 | The feature is disabled, or the files are not shipped on this platform. `streaming://` is not available. |

## Method Descriptions


### expand_template
`String` **expand_template**(template: `String`, exe_name: `String`) static

Expands the placeholders of `ProjectSettings.filesystem/streaming_assets/target_folder` and `ProjectSettings.filesystem/streaming_assets/pack_file`. The export plugin and the runtime use this method, so that both arrive at the same folder:

- `{exe_name}`: `exe_name`, the base name of the executable without its extension;
- `{app_name}`: `ProjectSettings.application/config/name`, made safe for file names, or `exe_name` if the name is empty;
- `{version}`: `ProjectSettings.application/config/version`, made safe for file names.

Other placeholders are left unchanged.

**GDScript**
```gdscript
print(StreamingAssetsServer.expand_template("{exe_name}_Data/StreamingAssets", "MyGame")) # Prints "MyGame_Data/StreamingAssets".
```

### get_exe_name
`String` **get_exe_name**() static

Returns the `{exe_name}` of the running game: the base name of the executable without its extension (`MyGame` for `MyGame.exe` or `MyGame.x86_64`). Inside a macOS app bundle, it is the name of the bundle (`MyGame` for `MyGame.app`), because the binary inside the bundle may be named differently.

### get_fallback
`Fallback` **get_fallback**() const

Returns the value of `ProjectSettings.filesystem/streaming_assets/fallback` that was read at startup.

### get_location
`Location` **get_location**() const

Returns where the streaming assets are on this run. `LOCATION_NONE` if the feature is disabled or the files are not shipped.

### get_mode
`Mode` **get_mode**() const

Returns the value of `ProjectSettings.filesystem/streaming_assets/mode` that was read at startup.

### get_os_path
`String` **get_os_path**(streaming_path: `String`) const

Returns the absolute OS path of `streaming_path`, for code that can't read through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), such as native libraries or video players that open files themselves. `streaming_path` is a `streaming://` path or a path relative to the streaming assets folder.

Returns an empty string if the files have no OS path on this run (`LOCATION_EMBEDDED`, `LOCATION_PACK` and `LOCATION_NONE`, for example on Android and the Web), if the path uses another prefix or if it leaves the folder with `..`.

### get_root
`String` **get_root**() const

Returns the folder behind `streaming://`: an absolute OS path for `LOCATION_EXTERNAL_FOLDER` and `LOCATION_BUNDLE`, the `res://` source folder for `LOCATION_SOURCE_FOLDER`, `LOCATION_EMBEDDED` and `LOCATION_PACK`, and an empty string for `LOCATION_NONE`.

### get_source_folder
`String` **get_source_folder**() const

Returns the `res://` folder of the project that holds the streaming assets, without a trailing slash. This is `ProjectSettings.filesystem/streaming_assets/source_folder`, or `"res://streaming_assets"` if the setting is not a folder below `res://`.

### is_enabled
`bool` **is_enabled**() const

Returns `true` if `ProjectSettings.filesystem/streaming_assets/enabled` was on at startup.

## Example

**GDScript**

```gdscript
var file = FileAccess.open("streaming://config/levels.json", FileAccess.READ)
var levels = JSON.parse_string(file.get_as_text())
var image = Image.load_from_file("streaming://textures/skybox.png")
print(StreamingAssetsServer.get_location())
# An OS path for native libraries, or "" if the files are inside a pack.
print(StreamingAssetsServer.get_os_path("streaming://video/intro.ogv"))
```

**C#**

```csharp
using var file = FileAccess.Open("streaming://config/levels.json", FileAccess.ModeFlags.Read);
var levels = Json.ParseString(file.GetAsText());
var image = Image.LoadFromFile("streaming://textures/skybox.png");
GD.Print(StreamingAssetsServer.GetLocation());
// An OS path for native libraries, or "" if the files are inside a pack.
GD.Print(StreamingAssetsServer.GetOsPath("streaming://video/intro.ogv"));
```

**C++**

```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/streaming_assets_server.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void read_levels() {
	Ref<FileAccess> file = FileAccess::open("streaming://config/levels.json", FileAccess::READ);
	if (file.is_valid()) {
		UtilityFunctions::print(file->get_as_text());
	}
	StreamingAssetsServer *streaming = StreamingAssetsServer::get_singleton();
	UtilityFunctions::print(streaming->get_location(), " ", streaming->get_os_path("streaming://video/intro.ogv"));
}
```

## Guides


- [Guide: Streaming assets](Streaming-Assets)

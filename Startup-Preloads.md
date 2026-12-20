# Startup preloads

> [!IMPORTANT]
> **VERSION:** [0.3.1](Whats-New-0.3.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/9)

The menu music, the UI font and the icons of the first screen must be in memory before the first scene shows. Put them into a `Preloads` file and list that file in the project setting `filesystem/resources/preloads`: `ResourceDatabase` loads it at game start, before the autoloads, so every script and autoload can call `get_resource()` from its first frame on. Named `FilesManifest`s go into `filesystem/manifests/autoload`; `FilesManifestServer` registers them by name on first use.

You set this up in the **Preloads** tab of the Project Settings. The editor does not preload anything, so a setup that works in the editor is only checked by a run of the game.

<!-- toc -->
**Contents**

1\. [Order at start](#order-at-start)<br>
2\. [Set up the Preloads tab](#set-up-the-preloads-tab)<br>
3\. [Write a Preloads file](#write-a-preloads-file)<br>
4\. [Name a manifest](#name-a-manifest)<br>
5\. [Find a resource at run time](#find-a-resource-at-run-time)<br>
6\. [Load the assets of a later scene](#load-the-assets-of-a-later-scene)<br>
7\. [Platforms](#platforms)<br>
8\. [Further](#further)
<!-- /toc -->

## Order at start

1. `ResourceDatabase` loads the `Preloads` files of `filesystem/resources/preloads`, in list order, synchronously.
2. The autoloads are created. They may already use `ResourceDatabase.get_resource()`.
3. `FilesManifestServer` registers the manifests of `filesystem/manifests/autoload` on first use.
4. Your scenes run. `ResourceDatabase` holds strong references, so the startup files stay in memory.

## Set up the Preloads tab

Open **Project > Project Settings > Preloads** (the tab right after **Globals**). It has three sections:

- **Preloads Files** (`filesystem/resources/preloads`): **Add Preloads File** adds a `.tres` or `.res` file. The order of the list is the load order. Move a file up or down, or remove it. All changes can be undone. Moving or deleting a listed file in the FileSystem dock updates the list. The two settings are not shown in the General tab; their feature overrides (such as `filesystem/resources/preloads.web`) still are.
- **Named Manifests** (`filesystem/manifests/autoload`): **Add Files Manifest** adds a `FilesManifest` file. Its name is the file name without extension (`icons.tres` becomes `icons`). Double-click a name to rename it. Reorder or remove entries the same way.
- **Preview** (folded by default; unfolding loads the Preloads files with their resources into the editor, built again only when a list or a listed file changes): a read-only tree of what each Preloads file loads: resources, paths, manifests with their files (the first 100) and keys. Each named manifest lists its files here too. Use it to check the setup without starting the game.

![Project Settings, Preloads tab: one Preloads file, the named manifest "sounds" and the folded Preview](images/Startup-Preloads/ps-preloads-tab.png)

## Write a Preloads file

This example puts the menu music, the UI font and the logo into one file. Save it once in the editor, then add the saved path in the Preloads tab.

**GDScript**
```gdscript
var startup := Preloads.new()
startup.paths = PackedStringArray([
	"res://audio/menu_theme.ogg",
	"res://fonts/ui_bold.ttf",
])
startup.keys = { "menu_theme": "res://audio/menu_theme.ogg", "logo": "res://ui/logo.png" }
ResourceSaver.save(startup, "res://preload/startup.tres")
```

**C#**
```csharp
var startup = new Preloads
{
    Paths = ["res://audio/menu_theme.ogg", "res://fonts/ui_bold.ttf"],
    Keys = new Godot.Collections.Dictionary<string, string>
    {
        { "menu_theme", "res://audio/menu_theme.ogg" },
        { "logo", "res://ui/logo.png" },
    },
};
ResourceSaver.Save(startup, "res://preload/startup.tres");
```

- `paths` loads each file under its path. `keys` adds a short name for the same resource.
- `resources` holds resources you already have in memory, for example a `Resource` created by a script. A resource without a path is stored under its `resource_name`.
- `manifests` loads every file of a `FilesManifest` (see [File Manifests](File-Manifests)).

## Name a manifest

A `FilesManifest` that lists the icons of the game, saved as `res://preload/icons.tres`, is registered by its name in the Preloads tab. Then any script can list its files:

**GDScript**
```gdscript
var icon_files := FilesManifestServer.get_file_paths("icons")
```

**C#**
```csharp
var iconFiles = FilesManifestServer.GetFilePaths("icons");
```

`get_manifest_names()` returns every registered name.

## Find a resource at run time

`ResourceDatabase.get_resource()` takes a key or a path (`res://` or `uid://`). Keys are case-sensitive. It returns `null` when nothing is stored under that name.

**GDScript**
```gdscript
var theme_music: AudioStream = ResourceDatabase.get_resource("menu_theme")
var font := ResourceDatabase.get_resource("res://fonts/ui_bold.ttf") as Font
```

**C#**
```csharp
var themeMusic = (AudioStream)ResourceDatabase.GetResource("menu_theme");
var font = (Font)ResourceDatabase.GetResource("res://fonts/ui_bold.ttf");
```

Use `has_resource()` to check first, or `find_keys()` and `find_resources()` to search by pattern and type (see [Resource Database](Resource-Database)).

## Load the assets of a later scene

Startup preloads stay in memory. Assets for one level or menu are better loaded when that scene starts. Two ways:

- **Transition:** a [TransitionScreen](Class-TransitionScreen) has `preload_assets` (a `Preloads`). While the screen loads `next_scene`, its step `assets` loads these files into the `ResourceDatabase`. When every step is done, the screen emits `loaded` while fully visible and then changes the scene.
- **Own request:** a [LoadRequest](Class-LoadRequest) takes the `Preloads` with `add_preloads()`, and `start()` runs it. Its `finished` signal is emitted when every step is done.

To free the assets of a level again, remove them with `ResourceDatabase.remove_matching()` or `clear()`.

## Platforms

- **Desktop, Android, iOS:** no difference in the setup. Everything stored stays in memory, so keep the startup lists small on Android and iOS.
- **Web (default single-threaded export):** `ResourceDatabase` loads the startup files synchronously and blocks until they are loaded. Files come only from the PCK and `user://`. A single large file is one blocking frame, and everything stored stays in memory.

## Further

- [Resource Database](Resource-Database): the lookup in detail and the Web limits.
- [File Manifests](File-Manifests): folders, extensions and watching.
- [Load Requests](Load-Requests): steps, progress and weights.
- [Scene Transitions](Scene-Transitions): the screen that changes the scene.
- [Project Settings of Truely](Project-Settings-Of-Truely): all settings of this fork and the rename table.
- API: [Preloads](Class-Preloads), [ResourceDatabase](Class-ResourceDatabase), [FilesManifest](Class-FilesManifest), [FilesManifestServer](Class-FilesManifestServer).

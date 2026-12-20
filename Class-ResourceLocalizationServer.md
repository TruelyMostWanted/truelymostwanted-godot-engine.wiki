# ResourceLocalizationServer

> [!IMPORTANT]
> **CREATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **LAST UPDATED IN:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#344](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/344)

**Inherits:** [LocalizationServer](https://docs.godotengine.org/en/stable/classes/class_localizationserver.html)

Loads localized resources (voice, textures, fonts) through `load()` from [ResourceLocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationcatalog.html)s.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Signals](#signals)<br>
&emsp;3.1\. [resources_relocalized(paths: `PackedStringArray`)](#resources_relocalizedpaths-packedstringarray)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_localized_path](#get_localized_path)<br>
&emsp;4.2\. [get_localized_paths](#get_localized_paths)<br>
&emsp;4.3\. [get_missing_locales](#get_missing_locales)<br>
&emsp;4.4\. [has_localization](#has_localization)<br>
&emsp;4.5\. [is_relocalizing](#is_relocalizing)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`ResourceLocalizationServer` is the resource server of the localization system. It replaces the project setting `internationalization/locale/translation_remaps` (the Remaps tab of the Localization settings), which is **deprecated** for game code. It reads [ResourceLocalizationCatalog](https://docs.godotengine.org/en/stable/classes/class_resourcelocalizationcatalog.html)s; their keys are the original resource paths (see [LocalizationServer](https://docs.godotengine.org/en/stable/classes/class_localizationserver.html) for layers, priorities and the locale chain).

**load() follows the locale:** `load()`, `ResourceLoader.load()`, `preload()`ed scenes and threaded loading load the localized file of the active locale and cache it under the original path. Nothing has to change in scenes or scripts.

**Which path is used:** for each original path, the locale chain of its channel (see `LocalizationServer.get_locale_chain()`: `de_DE` takes `de_DE`, then `de`, then the closest other country such as `de_AT`, then the fallback locale). When two layers have the same locale, the higher priority wins. This gives the results of `translation_remaps` for the usual cases. If the localized file does not exist, the original is loaded with a warning.

**Channels:** a resource follows the `LocalizationCatalog.channel` of its catalog; by default the channel of its type: [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html)s follow `audio`, subtitles follow `subtitles`, everything else `interface`. `TranslationServer.set_locale_for(&"audio", "ja")` loads only the voice files again.

**Locale changes without a hitch:** after a locale or catalog change, every cached resource whose localized path changed is loaded again on worker threads and then updated in place on the main thread, like `ResourceLoader.CACHE_MODE_REPLACE`: nodes that use it show the new data. Until then, `load()` of the original path returns the cached resource without waiting. When all are done, `resources_relocalized` is emitted. Without worker threads (single-threaded Web export), the resources are loaded during the locale change, as before.

**Old remaps and mods:** `LocalizationServer.load_project_catalogs()` imports `translation_remaps` as the first layer of priority 0, then the resource catalog manifests of `ProjectSettings.internationalization/localization/catalog_manifests` (for example `user://mods/*/voice`). Mods can also be added with `LocalizationServer.add_catalog_manifest()`.

**Editor:** like `translation_remaps`, `load()` in the editor loads the original resources, so scenes are edited with them. The methods of this class work in the editor too.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.2.0 | `String` | [get_localized_path](#get_localized_path)(path: `String`, locale: `String` = `""`) const |
| 0.2.0 | `Dictionary[String, String]` | [get_localized_paths](#get_localized_paths)(path: `String`) const |
| 0.2.0 | `PackedStringArray` | [get_missing_locales](#get_missing_locales)(path: `String`) const |
| 0.2.0 | `bool` | [has_localization](#has_localization)(path: `String`) const |
| 0.2.0 | `bool` | [is_relocalizing](#is_relocalizing)() const |

## Signals

### resources_relocalized(paths: `PackedStringArray`)

Emitted on the main thread when the cached resources of `paths` (their original paths) were loaded again for a new locale or catalog and updated in place. Changes during a running relocalization are queued and reported by the next emission.

## Method Descriptions

### get_localized_path
`String` **get_localized_path**(path: `String`, locale: `String` = `""`) const

Returns the localized path of the resource `path` for `locale`, or `path` itself if no catalog has a path for it. An empty `locale` means the active locale: then it is one hash lookup in the resolved data, the same that `load()` uses. The existence of the file is not checked.

### get_localized_paths
`Dictionary[String, String]` **get_localized_paths**(path: `String`) const

Returns all localized paths of the resource `path` as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of locale to path, over all layers (a higher layer overrides the path of a locale). Empty if no catalog lists `path`. Reads all locales of the catalogs; meant for tools and checks.

### get_missing_locales
`PackedStringArray` **get_missing_locales**(path: `String`) const

Returns the locales of `LocalizationServer.get_available_locales()` that have no localized path for the resource `path`, for example to list missing voice files of a language.

### has_localization
`bool` **has_localization**(path: `String`) const

Returns `true` if a catalog lists the resource `path`. Such paths are loaded through this server and are not remapped by `translation_remaps` anymore.

### is_relocalizing
`bool` **is_relocalizing**() const

Returns `true` while cached resources are loaded again after a locale or catalog change, until `resources_relocalized` is emitted.

## Example

**GDScript**
```gdscript
# The catalog lists the German and Polish voice line of res://voice/intro.ogg.
var catalog = ResourceLocalizationCatalog.new()
catalog.set_localized_path(&"res://voice/intro.ogg", "de", "res://voice/de/intro.ogg")
ResourceLocalizationServer.add_catalog(catalog)

TranslationServer.set_locale("de")
$Voice.stream = load("res://voice/intro.ogg") # Loads res://voice/de/intro.ogg.
print(ResourceLocalizationServer.get_localized_path("res://voice/intro.ogg", "fr")) # res://voice/intro.ogg

# Wait until cached resources follow a locale change.
TranslationServer.set_locale("en")
await ResourceLocalizationServer.resources_relocalized
```

**C#**
```csharp
// The catalog lists the German voice line of res://voice/intro.ogg.
var catalog = new ResourceLocalizationCatalog();
catalog.SetLocalizedPath("res://voice/intro.ogg", "de", "res://voice/de/intro.ogg");
// Inherited methods and signals are reached through the singleton instance.
ResourceLocalizationServer.Singleton.AddCatalog(catalog);

TranslationServer.SetLocale("de");
GetNode<AudioStreamPlayer>("Voice").Stream = GD.Load<AudioStream>("res://voice/intro.ogg");
GD.Print(ResourceLocalizationServer.GetLocalizedPath("res://voice/intro.ogg", "fr"));

TranslationServer.SetLocale("en");
await ToSignal(ResourceLocalizationServer.Singleton, "resources_relocalized");
```

## Guides

- [Dialogue and cutscenes](Dialogue-And-Cutscenes)
- [Locale Channels](Locale-Channels)

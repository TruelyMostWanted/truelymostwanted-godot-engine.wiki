# Project Settings of Truely

The **Project Settings** of this engine are Godot's, plus the settings our fork adds. This page lists the added settings by Godot's top-level section, the two tabs that edit them, the names changed in 0.3.1 and the rule that moves old projects to the new names. Godot's own settings keep their names and are not listed here.

<!-- toc -->
**Contents**

1\. [Added settings](#added-settings)<br>
2\. [The Localization tab](#the-localization-tab)<br>
3\. [The Preloads tab](#the-preloads-tab)<br>
4\. [Renamed settings (0.3.1)](#renamed-settings-031)<br>
5\. [How a project moves to the new names](#how-a-project-moves-to-the-new-names)<br>
6\. [Further](#further)
<!-- /toc -->

## Added settings

Dynamic names: `settings/<domain>/*` has one group per settings domain, `input_devices/icons/<family>` one value per input family, and `cheat_codes/<name>` one entry per cheat code (own tab, not listed here).

| Setting | Default | Guide |
|---|---|---|
| **analytics** | | |
| `analytics/achievements/enabled`, `auto_load_packs`, `auto_save`, `auto_save_interval`, `definitions`, `states` | off, `On Unlock`, `60`, `""`, `user://achievements.cfg` | [Achievements](Achievements) |
| `analytics/statistics/enabled`, `auto_load_packs`, `auto_save`, `auto_save_interval`, `definitions`, `values` | off, `On Unlock`, `60`, `""`, `user://statistics.cfg` | [Statistics](Statistics) |
| **application** | | |
| `application/boot_splash/scene` | `""` | [Splash Screen](Class-SplashScreen) |
| `application/callables/declared_names` | empty | [Callable Server](Callable-Server) |
| `application/commands/console` | off | [Commands](Commands) |
| `application/packs/replaced_resources` | `1` | [PCK Packages](PCK-Packages) |
| `application/run/load_request_frame_budget_msec` | `8` | [Load Requests](Load-Requests) |
| `application/run/timer_nodes_use_time_server` | off | [Timers](Timers) |
| **audio** | | |
| `audio/general/read_file_tags` | on | [Audio Track Information](Audio-Track-Information) |
| `audio/mixer/default_commands`, `audio/mixer/default_layout` | `""` | [Audio Mixer](Audio-Mixer) |
| `audio/subtitles/speakers` | `""` | [Subtitles](Subtitles) |
| **data_files** (advanced) | | |
| `data_files/mapping/enum_form`, `color_form`, `name_case` | `Name`, `Hex Code`, `snake_case` | [Data Mapper](Data-Mapper) |
| `data_files/csv/separator`, `header`, `line_ending` | `Auto`, on, `LF` | [CSV](CSV) |
| `data_files/ini/blank_line`, `data_files/toml/blank_line` | on | [INI](INI), [TOML](TOML) |
| `data_files/json/indent`, `data_files/xml/indent` | `Tab` (choices: Tab, 2 Spaces, 4 Spaces, None) | [JSON](JSON), [XML](XML) |
| `data_files/yaml/indent_width`, `quotes` | `2`, `Double` | [YAML](YAML) |
| `data_files/docks/max_file_size_mb` | `4` | [Data Files: View Mode And Edit Mode](Data-Files-View-And-Edit-Mode#file-size-limit) |
| **debug** | | |
| `debug/performance_recording/enabled`, `budget`, `output_path`, `profile` | off, `""` | [Performance Recorder](Performance-Recorder) |
| **display** | | |
| `display/screenshots/file_name`, `folder`, `format`, `quality` | `Screenshot {year}-{month}-{day} {hour}-{minute}-{second}`, `user://screenshots`, `png`, `0.9` | [Screenshots](Screenshots) |
| **editor** | | |
| `editor/export/convert_flow_graphs_to_binary` | on | [Flow Graph Formats](Flow-Graph-Formats) |
| **filesystem** | | |
| `filesystem/data_tables/document_limit_mb` | `4` | [Data Tables](Data-Tables) |
| `filesystem/data_tables/memory_budget_mb` (`.mobile`, `.web`) | `256` (`64`, `64`) | [Large Data Tables](Large-Data-Tables) |
| `filesystem/data_tables/undo_confirm_mb` | `32` | [Data Tables](Data-Tables) |
| `filesystem/manifests/autoload` | `{}` | [File Manifests](File-Manifests) |
| `filesystem/path_prefixes/defaults` | on | [Path Prefixes](Path-Prefixes) |
| `filesystem/resources/preloads` | empty | [Startup Preloads](Startup-Preloads) |
| `filesystem/resources/text_formats/indent`, `csv_delimiter` | `"  "` (two spaces), `","` | the text of settings files and the `TextValues` table; see [Text Serialization](Text-Serialization) |
| `filesystem/scene_formats/*` (`animation_fps`, `animation_trimming`, `embedded_image_handling`, `import_animations`, `remove_immutable_tracks`) | see the guide | [Scene Formats](Scene-Formats) |
| `filesystem/streaming_assets/*` (`enabled`, `fallback`, `mode`, `pack_file`, `source_folder`, `target_folder`) | off, see the guide | [Streaming Assets](Streaming-Assets) |
| **input_devices** | | |
| `input_devices/icons/keyboard_mouse`, `xbox`, `playstation`, `nintendo`, `generic_gamepad` | `""` | [Input Icons](Input-Icons) |
| **internationalization** | | |
| `internationalization/localization/catalog_manifests` | `[]` | [Localization Catalogs](Localization-Catalogs) |
| `internationalization/localization/export/convert_text_to_binary` | on | [Localization Editor](Localization-Editor) |
| `internationalization/text_insertion/default_values`, `escape_bbcode`, `warn_missing_values` | empty, off, on | [Text Insertion](Text-Insertion) |
| **navigation** | | |
| `navigation/path_graph/neighbors_data_layer` | `path_neighbors` | [Tile Map Pathfinding](Tile-Map-Pathfinding) |
| **settings** | | |
| `settings/general/apply_on_startup`, `custom_servers`, `autosave`, `confirmation_timeout`, `default_format`, `folder`, `only_changed_values` | see the guide | [Settings Servers](Settings-Servers) |
| `settings/<domain>/file_name`, `format`, `override_format`, `defaults` for each domain (`accessibility`, `audio_bus`, `audio_device`, `camera_3d`, `engine`, `graphics_preset`, `input`, `input_map`, `language`, `render_effect`, `render_quality`, `shadow`, `texture`, `texture_streaming`, `tts_personas`, `window`, `xr`) | `"<domain>"`, `1`, off, `""` | [Settings Servers](Settings-Servers) |
| `settings/<domain>/*` domain values, e.g. `settings/audio_bus/store_volume`, `settings/camera_3d/field_of_view`, `settings/input_map/save_mode` | see the domain | the domain's page, e.g. [Audio Bus Settings](Audio-Bus-Settings) |

## The Localization tab

The **Localization** tab replaces Godot's **Localization** tab at the same place. It has five sections:

- **Catalogs**: read-only list (built while the section is unfolded; a catalog file is read again only when it changed) of the text and resource catalogs of `internationalization/localization/catalog_manifests`: path, type, channel, locales and key count. Edit the catalogs as tables (see [Localization Editor](Localization-Editor)).
- **Resource Remaps**: Godot's `internationalization/locale/translation_remaps`. Deprecated in favor of `ResourceLocalizationCatalog` (shown with a warning), still read and still editable as in Godot: add or remove a resource, add or remove a remap, change its locale, all with undo.
- **POT Generation**: Godot's template generation, unchanged: the files with translation strings (`internationalization/locale/translations_pot_files`, **Add...**, **Quick Add...**, remove), **Add Built-in Strings**, **Add Project Title** and **Generate** (also "Generate Translation Template" in the command palette). The POT of a text catalog is saved with **Save POT** in the Data Tables dock.
- Moving or deleting a file in the FileSystem dock updates the legacy translations, the remaps and the POT files, as Godot's tab did; the same holds for the paths in the Preloads tab.
- **Insertions**: the three `internationalization/text_insertion/*` values, edited in place with tooltips (see [Text Insertion](Text-Insertion)).
- **Legacy Translations**: Godot's `.po` and `.translation` files of `internationalization/locale/translations`. Still loaded and collapsed by default; add, remove and drag to reorder as in Godot, with undo. Convert them (see [Localization](Localization#migrate-from-csv-and-translation-files)).

![The Localization tab: Catalogs, Resource Remaps (Deprecated), POT Generation, Insertions and the folded Legacy Translations](images/Project-Settings-Of-Truely/ps-localization-tab.png)

![POT Generation with one script added to the files with translation strings](images/Project-Settings-Of-Truely/ps-localization-pot.png)

## The Preloads tab

The **Preloads** tab sits right after **Globals**. It has three sections: **Preloads Files** (`filesystem/resources/preloads`), **Named Manifests** (`filesystem/manifests/autoload`) and **Preview** (folded by default, read-only). Both settings are hidden from the General tab, like Godot's `autoload/`: this tab is their place. The steps are on [Startup Preloads](Startup-Preloads#set-up-the-preloads-tab).

![The Preloads tab: one Preloads file, the named manifest "sounds" and the folded Preview](images/Startup-Preloads/ps-preloads-tab.png)

## Renamed settings (0.3.1)

Only settings our fork adds were renamed. Godot's own settings keep their names. The old names still load (see the next section).

| Old name | New name | Why |
|---|---|---|
| `application/callable_server/declared_call_names` | `application/callables/declared_names` | No class name in a setting; group named after the feature |
| `application/callable_server/names` (before #599) | `application/callables/declared_names` | Same target, one step |
| `application/data_tables/document_limit_mb` | `filesystem/data_tables/document_limit_mb` | Data tables are files: one group with the schema files |
| `application/data_tables/undo_confirm_mb` | `filesystem/data_tables/undo_confirm_mb` | Same group |
| `application/data_tables/memory_budget_mb` (`.web`, `.mobile`) | `filesystem/data_tables/memory_budget_mb` (`.web`, `.mobile`) | Same group; feature overrides move with it |
| `filesystem/data/schema_files` | `filesystem/data_tables/schema_files` | Same group; removed in 0.3.3 with the schemas |
| `audio/info/read_file_tags` | `audio/general/read_file_tags` | Godot's `audio/general` group instead of a one-setting group |
| `flow_graph/export/convert_text_to_binary` | `editor/export/convert_flow_graphs_to_binary` | Next to Godot's `editor/export/convert_text_resources_to_binary` |
| `tile_map/path_graph/neighbors_data_layer` | `navigation/path_graph/neighbors_data_layer` | Godot's `navigation` section; no own section for one module |
| `settings/startup/apply_on_startup` | `settings/general/apply_on_startup` | `startup/apply_on_startup` said "startup" twice; all global values in one group |
| `settings/startup/custom_servers` | `settings/general/custom_servers` | Same group |
| `settings/defaults/<domain>` | `settings/<domain>/defaults` | Each domain group has all its values |
| `statistics/*`, `achievements/*` (before #638) | `analytics/statistics/*`, `analytics/achievements/*` | Moved with the statistics and achievements domains |

## How a project moves to the new names

When `project.godot` or `override.cfg` is loaded, every old name is moved to its new name. The next save writes only the new name.

- A new name that the project already sets to something other than its default keeps its value; the old one is dropped.
- An override file (`override.cfg` or a custom one) loads after `project.godot`: its old names win over the new names of the project. A `project.binary` of an earlier build is migrated the same way.
- Feature overrides move with their setting: `name.web` becomes `new_name.web`.
- New renames are added at the end of the table; entries are never removed, so an old project moves in one step.

The table is `ProjectSettingsMigration` (`core/config/project_settings_migration.cpp`), one table for all renames.

## Further

- [Settings Servers](Settings-Servers) and [How To Add a Project Setting](How-To-Add-Project-Settings) for your own settings.
- [Localization](Localization) and [Startup Preloads](Startup-Preloads) for the two tabs in use.

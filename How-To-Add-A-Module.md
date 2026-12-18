# How to add a module

A **module** is a self-contained part of the engine in its own folder under [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules): GDScript, Mono (C#), glTF and our `toml`, `yaml`, `flow_graph` and `sqlite`. It can be switched off at build time (`module_toml_enabled=no`), so games that don't need it stay smaller. Model to copy: the **TOML** module ([TOML](TOML)), [`modules/toml/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Module or not?](#module-or-not)<br>
3\. [How it works](#how-it-works)<br>
4\. [Where the files go](#where-the-files-go)<br>
5\. [Naming](#naming)<br>
6\. [Step 1: config.py](#step-1-configpy)<br>
7\. [Step 2: SCsub](#step-2-scsub)<br>
8\. [Step 3: register_types.h](#step-3-register_typesh)<br>
9\. [Step 4: register_types.cpp](#step-4-register_typescpp)<br>
10\. [Step 5: Class reference, icons, tests](#step-5-class-reference-icons-tests)<br>
11\. [Step 6: Use it from outside](#step-6-use-it-from-outside)<br>
12\. [Step 7: Build with and without it](#step-7-build-with-and-without-it)<br>
13\. [Watch out](#watch-out)<br>
14\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
15\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Decide: does it have to be a module?
2. Make the folder `modules/<name>/` with `config.py` and `SCsub`.
3. Write `register_types.h` / `.cpp` with `initialize_<name>_module()` and `uninitialize_<name>_module()`.
4. Register classes at the right level; remove everything again on shutdown.
5. Add class reference, icons and tests.
6. Build with and without the module.

## Module or not?

| Make it a module when ... | Keep it in `core/`, `scene/`, `editor/` when ... |
|---|---|
| a game can live without it (file format, database, graph system) | everything depends on it |
| it is a bigger, closed feature with own classes, editor and tests | it is one class, or an addition to an existing one |
| it brings third-party code (`thirdparty/`) | |

- Modules are **optional**. Code outside must still build and work with the module off. The CI minimal template checks that.

## How it works

The build finds a module by its `config.py` and `SCsub`. At startup the engine calls `initialize_<name>_module()` once per **level**, at shutdown `uninitialize_<name>_module()` in reverse.

| Level | Register here |
|---|---|
| `MODULE_INITIALIZATION_LEVEL_CORE` | core types other modules need very early |
| `MODULE_INITIALIZATION_LEVEL_SERVERS` | servers |
| `MODULE_INITIALIZATION_LEVEL_SCENE` | classes, loaders, savers (**most modules only use this**) |
| `MODULE_INITIALIZATION_LEVEL_EDITOR` | editor plugins, highlighters (editor builds only) |

## Where the files go

| What | Where |
|---|---|
| Build settings | [`modules/toml/config.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/config.py) |
| Compiled files | [`modules/toml/SCsub`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/SCsub) |
| Registration | [`modules/toml/register_types.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/register_types.h), [`.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/register_types.cpp) |
| Runtime classes | [`modules/toml/toml.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/toml.h), [`toml_options.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/toml_options.h) |
| Editor-only code | [`modules/toml/editor/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/editor) |
| Class reference | [`modules/toml/doc_classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/doc_classes) |
| Icons (by class name) | [`modules/toml/icons/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/icons) |
| Unit tests (headers) | [`modules/toml/tests/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/toml/tests) |

## Naming

- Folder: short, `snake_case`. It is also the build option `module_<folder>_enabled` and the define `MODULE_<FOLDER>_ENABLED` (`flow_graph` -> `MODULE_FLOW_GRAPH_ENABLED`).
- Functions are always `initialize_<folder>_module` and `uninitialize_<folder>_module`. The build finds them by name.
- Classes follow [How to add a new Node or Resource](How-To-Nodes-And-Resources#names-and-file-layout).

## Step 1: config.py

- `can_build()` returns `False` to skip the module (for example on a platform). Prefer making it work everywhere.
- `get_doc_classes()` lists every class that has a class reference.

<!-- embed: modules/toml/config.py -->
```python
def can_build(env, platform):
    return True


def configure(env):
    pass


def get_doc_classes():
    return [
        "TOML",
    ]


def get_doc_path():
    return "doc_classes"


def get_icons_path():
    return "icons"
```
<sub>[`modules/toml/config.py`, whole file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/toml/config.py)</sub>
<!-- /embed -->

## Step 2: SCsub

- Says what is compiled. `editor/` goes only into editor builds, never into export templates.

<!-- embed: modules/toml/SCsub#L4-L13 -->
```
Import("env")
Import("env_modules")

env_toml = env_modules.Clone()

# Own TOML 1.0 reader and writer, no third-party code.
env_toml.add_source_files(env.modules_sources, "*.cpp")

if env.editor_build:
    env_toml.add_source_files(env.modules_sources, "editor/*.cpp")
```
<sub>[`modules/toml/SCsub`, lines 4–13](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/toml/SCsub#L4-L13)</sub>
<!-- /embed -->

## Step 3: register_types.h

- Always the same two lines.

<!-- embed: modules/toml/register_types.h#L31-L36 -->
```cpp
#pragma once

#include "modules/register_module_types.h"

void initialize_toml_module(ModuleInitializationLevel p_level);
void uninitialize_toml_module(ModuleInitializationLevel p_level);
```
<sub>[`modules/toml/register_types.h`, lines 31–36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/toml/register_types.h#L31-L36)</sub>
<!-- /embed -->

## Step 4: register_types.cpp

- Objects you add somewhere live in static `Ref`s, so you can remove them again.

<!-- embed: modules/toml/register_types.cpp#L63-L64 -->
```cpp
static Ref<ResourceFormatLoaderTextData> resource_loader_text_data_toml;
static Ref<ResourceFormatSaverTextData> resource_saver_text_data_toml;
```
<sub>[`modules/toml/register_types.cpp`, lines 63–64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/register_types.cpp#L63-L64)</sub>
<!-- /embed -->

- Initialize: check the level first, editor code only behind `TOOLS_ENABLED`.

<!-- embed: modules/toml/register_types.cpp#L95-L133 -->
```cpp
void initialize_toml_module(ModuleInitializationLevel p_level) {
#ifdef TOOLS_ENABLED
    if (p_level == MODULE_INITIALIZATION_LEVEL_EDITOR) {
        GDREGISTER_INTERNAL_CLASS(TOMLEditorFormat);
        DataTextEdit::set_tree_reader("TOML", &TOMLEditorFormat::read_tree);
        if (EditorDataFormats::get_singleton()) {
            EditorDataFormats::get_singleton()->register_format(Ref<TOMLEditorFormat>(memnew(TOMLEditorFormat)));
        }
        EditorNode::add_init_callback(&_register_toml_syntax_highlighter);
        return;
    }
#endif // TOOLS_ENABLED
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }

    TOMLOptions::register_settings();
    TOMLOptions::register_default_watch();

    GDREGISTER_CLASS(TOML);
    GDREGISTER_CLASS(TOMLOptions);
    GDREGISTER_CLASS(TOMLReader);
    GDREGISTER_CLASS(TOMLWriter);
    GDREGISTER_ABSTRACT_CLASS(TOMLSerializer);
    GDREGISTER_ABSTRACT_CLASS(TOMLDeserializer);
#ifndef ADVANCED_GUI_DISABLED
    GDREGISTER_INTERNAL_CLASS(TOMLSyntaxHighlighter); // Runtime highlighter (#584).
    DataSyntaxHighlighter::register_factory(DataTable::FORMAT_TOML, &_create_toml_data_highlighter);
#endif // ADVANCED_GUI_DISABLED

    // Plain TOML files as TOML resources.
    resource_loader_text_data_toml.instantiate("TOML", Vector<String>{ "toml" });
    ResourceLoader::add_resource_format_loader(resource_loader_text_data_toml);
    resource_saver_text_data_toml.instantiate("TOML", Vector<String>{ "toml" });
    ResourceSaver::add_resource_format_saver(resource_saver_text_data_toml);

    TextValues::register_format(TextValues::FORMAT_TOML, &_write_toml_values, &_read_toml_values);
}

```
<sub>[`modules/toml/register_types.cpp`, lines 95–133](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/register_types.cpp#L95-L133)</sub>
<!-- /embed -->

- Uninitialize: everything in reverse. Unregister, remove, unref.

<!-- embed: modules/toml/register_types.cpp#L135-L155 -->
```cpp
#ifdef TOOLS_ENABLED
    if (p_level == MODULE_INITIALIZATION_LEVEL_EDITOR) {
        if (EditorDataFormats::get_singleton()) {
            EditorDataFormats::get_singleton()->unregister_format("TOML");
        }
        DataTextEdit::set_tree_reader("TOML", nullptr);
        return;
    }
#endif // TOOLS_ENABLED
    if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
        return;
    }

    TOMLOptions::unregister_default_watch();
    DataSyntaxHighlighter::unregister_factory(DataTable::FORMAT_TOML);
    TextValues::unregister_format(TextValues::FORMAT_TOML);
    ResourceLoader::remove_resource_format_loader(resource_loader_text_data_toml);
    resource_loader_text_data_toml.unref();
    ResourceSaver::remove_resource_format_saver(resource_saver_text_data_toml);
    resource_saver_text_data_toml.unref();
}
```
<sub>[`modules/toml/register_types.cpp`, lines 135–155](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/register_types.cpp#L135-L155)</sub>
<!-- /embed -->

- A module **server** is created and registered here too: [How to add a Server](How-To-Add-A-Server).

## Step 5: Class reference, icons, tests

- One XML per class in `doc_classes/`, listed in `get_doc_classes()`. Generate with `--doctool` after the first build ([steps](How-To-Nodes-And-Resources#icon-class-reference-tests)).
- Icons: `icons/<ClassName>.svg`.
- Tests: **headers** in `tests/*.h`, for example [`test_toml.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/modules/toml/tests/test_toml.h). The build collects them, nothing to list by hand:

<!-- embed: modules/SCsub#L45-L55 -->
```
        # Lookup potential headers in `tests` subfolder.
        import glob

        module_tests = sorted(glob.glob(os.path.join(base_path, "tests", "*.h")))
        if module_tests != []:
            test_headers += module_tests


# Generate header to be included in `tests/test_main.cpp` to run module-specific tests.
if env["tests"]:
    env.CommandNoCache("modules_tests.gen.h", test_headers, env.Run(modules_builders.modules_tests_builder))
```
<sub>[`modules/SCsub`, lines 45–55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/modules/SCsub#L45-L55)</sub>
<!-- /embed -->

## Step 6: Use it from outside

- Outside code must not assume the module exists. Check the generated define, as the tests of the data files do:

<!-- embed: tests/core/io/test_data_file_resources.cpp#L64-L66 -->
```cpp
#ifdef MODULE_TOML_ENABLED
    { "TOML", "toml", "# the server\n[server]\nport = 8080\nnames = [\"a\", { x = 1 }]\n", "{\"server\": {\"names\": [\"a\", {\"x\": 1}],\"port\": 8080}}", "a = 1\n", "a = 1\nb = \n", 2, "{}" },
#endif
```
<sub>[`tests/core/io/test_data_file_resources.cpp`, lines 64–66](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/core/io/test_data_file_resources.cpp#L64-L66)</sub>
<!-- /embed -->

- Better: don't call the module at all. Let it **register** with a registry in core, and let core return an error code when nobody did. `TextValues::register_format()` does this: without TOML, `TextValues::write()` and `read()` for `FORMAT_TOML` return `ERR_UNAVAILABLE` with a message. See [How to add a file format](How-To-Add-A-File-Format).

## Step 7: Build with and without it

```bash
./truely/build.ps1 module_mono_enabled=yes                          # with the module
./truely/build.ps1 module_mono_enabled=yes module_toml_enabled=no   # without: must build, tests must pass
```

- That is Windows (PowerShell). Linux/macOS: add the same flags to the plain `scons` line from [How-To-Build-Locally](How-To-Build-Locally#step-3-build-the-editor-with-net).

## Watch out

- A missing module is an error code, never a crash or build error.
- Editor code in `editor/`, behind `TOOLS_ENABLED`, at the editor level.
- Prefer own files over edits to Godot files outside the module.
- Third-party code goes into `thirdparty/<name>/` with its license.
- `undefined reference to initialize_x_module` -> function name does not match the folder.
- Editor build works, export template fails -> editor include or class outside `TOOLS_ENABLED`.
- Build fails with the module off -> other code includes its headers without the `MODULE_..._ENABLED` check.
- Class reference missing in editor help -> class not in `get_doc_classes()`.

## From GDScript, C# or GDExtension?

A module is compiled into the engine. The nearest things outside:

- **GDExtension (C++):** a shared library with the same `initialize` / `uninitialize` per level, loaded by a `.gdextension` file. Register classes with `GDREGISTER_CLASS` at `MODULE_INITIALIZATION_LEVEL_SCENE`.
- **GDScript and C#:** an **addon** in `addons/<name>/` with a `plugin.cfg`. Global classes (`class_name` / `[GlobalClass]`) replace `GDREGISTER_CLASS`; `_enter_tree()` / `_exit_tree()` replace initialize / uninitialize.
- Make it an engine module when all our games should switch it on without installing anything, or when it needs engine internals.

## Checklist

- [ ] `config.py` with `can_build`, `configure`, `get_doc_classes`, `get_doc_path`, `get_icons_path`.
- [ ] `SCsub`; editor files only with `env.editor_build`.
- [ ] `register_types.*` with exact names; level checked first; editor code behind `TOOLS_ENABLED`.
- [ ] Everything added in `initialize` is removed in `uninitialize`.
- [ ] Class reference, `--doctool` without a diff; icons.
- [ ] Tests as `tests/*.h`.
- [ ] Builds and tests pass with `module_<name>_enabled=no`.

See also: [How to add a file format](How-To-Add-A-File-Format), [How to add a Server](How-To-Add-A-Server), [How to choose a class kind](How-To-Nodes-And-Resources).

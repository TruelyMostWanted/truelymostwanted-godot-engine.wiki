# How to add a module

A **module** is a self-contained part of the engine in its own folder under `modules/`: GDScript, Mono (C#), glTF and our `toml`, `yaml`, `flow_graph` and `sqlite` are modules. A module can be switched off when building (`module_toml_enabled=no`), so games that don't need it stay smaller. This page shows how to make one, using the **TOML** module of this fork ([TOML](TOML)) as the model to copy.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Module or not?](#module-or-not)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Names and file layout](#names-and-file-layout)<br>
5\. [Step by step](#step-by-step)<br>
&emsp;5.1\. [config.py](#configpy)<br>
&emsp;5.2\. [SCsub](#scsub)<br>
&emsp;5.3\. [register_types.h](#register_typesh)<br>
&emsp;5.4\. [register_types.cpp](#register_typescpp)<br>
&emsp;5.5\. [Class reference and icons](#class-reference-and-icons)<br>
&emsp;5.6\. [Tests](#tests)<br>
&emsp;5.7\. [Using the module from outside](#using-the-module-from-outside)<br>
&emsp;5.8\. [Build with and without it](#build-with-and-without-it)<br>
6\. [Our rules for modules](#our-rules-for-modules)<br>
7\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
8\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

The build system looks into every folder under `modules/`. If it finds a `config.py` and an `SCsub`, it's a module. At startup the engine calls the module's `initialize_<name>_module()` several times, once per **initialization level**, and at shutdown `uninitialize_<name>_module()` in reverse order:

| Level | Order | Register here |
|---|---|---|
| `MODULE_INITIALIZATION_LEVEL_CORE` | 1 | core types other modules need very early |
| `MODULE_INITIALIZATION_LEVEL_SERVERS` | 2 | servers |
| `MODULE_INITIALIZATION_LEVEL_SCENE` | 3 | classes, resource loaders and savers — **most modules only use this one** |
| `MODULE_INITIALIZATION_LEVEL_EDITOR` | 4 | editor plugins, inspector plugins, syntax highlighters (only in editor builds) |

## Module or not?

| Make it a module when ... | Keep it in `core/` / `scene/` / `editor/` when ... |
|---|---|
| a game can live without it (a file format, a database, a graph system) | everything depends on it |
| it's a larger, closed feature with its own classes, editor and tests | it's one class or an addition to an existing one |
| it brings third-party code (`thirdparty/`) | |

Our rule: modules are **optional**. Code outside the module must still build and work when the module is switched off; that's also what the CI's minimal template checks.

## Where the files go

The TOML module ([`modules/toml/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml)):

```text
modules/toml/
├── config.py               build settings, doc and icon folders
├── SCsub                   which .cpp files are compiled
├── register_types.h        initialize_toml_module() / uninitialize_toml_module()
├── register_types.cpp
├── toml.h / toml.cpp       the runtime classes
├── resource_format_toml.h / .cpp
├── doc_classes/TOML.xml    class reference of the module's classes
├── icons/TOML.svg          editor icons (by class name)
├── editor/                 editor-only code: inspector plugin, syntax highlighter, ...
└── tests/test_toml.h       unit tests (headers, picked up automatically)
```

## Names and file layout

- Folder name: short, `snake_case`, it's also the build option (`module_<folder>_enabled`) and the define (`MODULE_<FOLDER>_ENABLED`). `modules/flow_graph` → `MODULE_FLOW_GRAPH_ENABLED`.
- The functions in `register_types.*` are always named `initialize_<folder>_module` and `uninitialize_<folder>_module`. The build system finds them by that name.
- Classes follow the normal rules ([How to add a new Node or Resource](How-To-Nodes-And-Resources#names-and-file-layout)).

## Step by step

### config.py

Tells the build system about the module. [`modules/toml/config.py`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/config.py#L1-L20):

```python
def can_build(env, platform):
    return True          # False to skip the module on some platforms.


def configure(env):
    pass                 # Extra build flags, if any.


def get_doc_classes():
    return [
        "TOML",          # Every class of the module that has a class reference.
    ]


def get_doc_path():
    return "doc_classes"


def get_icons_path():
    return "icons"
```

`can_build()` is where you say "not on the Web" or "needs another module": return `False` and the module is left out. Prefer making it work everywhere.

### SCsub

Says what is compiled. [`modules/toml/SCsub`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/SCsub#L1-L13):

```python
#!/usr/bin/env python
from misc.utility.scons_hints import *

Import("env")
Import("env_modules")

env_toml = env_modules.Clone()

env_toml.add_source_files(env.modules_sources, "*.cpp")

if env.editor_build:
    env_toml.add_source_files(env.modules_sources, "editor/*.cpp")
```

The `editor/` folder is only compiled into editor builds. Export templates don't contain it.

### register_types.h

Always the same two lines. [`modules/toml/register_types.h` (lines 31–36)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/register_types.h#L31-L36):

```cpp
#pragma once

#include "modules/register_module_types.h"

void initialize_toml_module(ModuleInitializationLevel p_level);
void uninitialize_toml_module(ModuleInitializationLevel p_level);
```

### register_types.cpp

This is where the module plugs itself into the engine. [`modules/toml/register_types.cpp` (lines 62–117)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/register_types.cpp#L62-L117), shortened:

```cpp
// Objects the module registers somewhere are kept in static Refs, so it can remove them again.
static Ref<ResourceFormatLoaderResourceTOML> resource_loader_toml;
static Ref<ResourceFormatSaverResourceTOML> resource_saver_toml;

void initialize_toml_module(ModuleInitializationLevel p_level) {
#ifdef TOOLS_ENABLED
	if (p_level == MODULE_INITIALIZATION_LEVEL_EDITOR) {
		// Editor parts: run once the editor exists.
		EditorNode::add_init_callback(&_register_toml_syntax_highlighter);
		EditorNode::add_init_callback(&_register_toml_inspector_plugin);
		return;
	}
#endif // TOOLS_ENABLED
	if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
		return; // Nothing to do at the other levels.
	}

	GDREGISTER_CLASS(TOML);

	resource_loader_toml.instantiate();
	ResourceLoader::add_resource_format_loader(resource_loader_toml);
	resource_saver_toml.instantiate();
	ResourceSaver::add_resource_format_saver(resource_saver_toml);

	ResourceTextSerializer::register_format(ResourceTextSerializer::FORMAT_TOML, &TOML::write_resource, &_parse_toml_format);
}

void uninitialize_toml_module(ModuleInitializationLevel p_level) {
	if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
		return;
	}
	// Everything in reverse: unregister, remove, unref.
	ResourceTextSerializer::unregister_format(ResourceTextSerializer::FORMAT_TOML);
	ResourceLoader::remove_resource_format_loader(resource_loader_toml);
	resource_loader_toml.unref();
	ResourceSaver::remove_resource_format_saver(resource_saver_toml);
	resource_saver_toml.unref();
}
```

The pattern to remember:

1. **Check the level first** and return early for levels you don't use.
2. **Editor code only inside `#ifdef TOOLS_ENABLED`**, at `MODULE_INITIALIZATION_LEVEL_EDITOR`. Includes of `editor/...` headers too (lines 42–60).
3. **Whatever you add, you remove** in `uninitialize`, in reverse order. Otherwise you get leaks or crashes at exit.
4. A module **server** (singleton) is created and registered here as well, see [How to add a Server](How-To-Add-A-Server).

### Class reference and icons

- One XML per class in `modules/<name>/doc_classes/`, listed in `get_doc_classes()`. Generate the skeleton with `--doctool` after the first build, as described in [How to add a new Node or Resource](How-To-Nodes-And-Resources#icon-class-reference-tests).
- Icons as `modules/<name>/icons/<ClassName>.svg`.

### Tests

Put test **headers** into `modules/<name>/tests/`, for example [`modules/toml/tests/test_toml.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/toml/tests/test_toml.h). The build collects every `tests/*.h` of every enabled module into `modules_tests.gen.h` ([`modules/SCsub` lines 45–55](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/SCsub#L45-L55)). There is nothing to list by hand. Note the difference to engine tests, which are `.cpp` files with `TEST_FORCE_LINK`.

### Using the module from outside

Code outside the module (in `core/`, `scene/`, `tests/`, another module) must not assume the module exists. Check the generated define, as [`tests/core/io/test_resource_text_serializer_xml.cpp` (lines 46–50)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/core/io/test_resource_text_serializer_xml.cpp#L46-L50) does:

```cpp
#include "modules/modules_enabled.gen.h" // For yaml.

#ifdef MODULE_YAML_ENABLED
#include "modules/yaml/yaml.h"
#endif
```

Better still: don't call the module directly at all. Let the module **register** itself with something in core (a registry), and let core return an error code when nobody registered. That's exactly what `ResourceTextSerializer::register_format()` does: without the TOML module, `serialize(res, FORMAT_TOML)` returns `ERR_UNAVAILABLE` instead of crashing. See [How to add a file format](How-To-Add-A-File-Format).

### Build with and without it

```bash
./truely/build.ps1 module_mono_enabled=yes                       # with the module (default: modules are on)
./truely/build.ps1 module_mono_enabled=yes module_toml_enabled=no  # without it: must still build and the tests must pass
```

## Our rules for modules

- Optional for real: the engine builds and works without it. A missing module is an error code, never a crash or build error.
- Editor code in `editor/`, behind `TOOLS_ENABLED`, registered at the editor level.
- Own files instead of edits to Godot files outside the module, where possible.
- Third-party code goes into `thirdparty/<name>/` with its license, not into the module folder.

## Can I do this from GDScript, C# or GDExtension?

A module is an engine concept: it's compiled into the engine binary. The equivalents outside the engine:

- **GDExtension (C++)** is the closest thing: a shared library with the same `initialize`/`uninitialize` per level, loaded by a `.gdextension` file in the project. The code inside looks almost the same:

```cpp
#include <godot_cpp/core/class_db.hpp>
#include <godot_cpp/godot.hpp>

using namespace godot;

void initialize_my_module(ModuleInitializationLevel p_level) {
	if (p_level != MODULE_INITIALIZATION_LEVEL_SCENE) {
		return;
	}
	GDREGISTER_CLASS(MyClass);
}

void uninitialize_my_module(ModuleInitializationLevel p_level) {
}

extern "C" GDExtensionBool GDE_EXPORT my_module_init(GDExtensionInterfaceGetProcAddress p_get_proc_address, const GDExtensionClassLibraryPtr p_library, GDExtensionInitialization *r_initialization) {
	GDExtensionBinding::InitObject init_obj(p_get_proc_address, p_library, r_initialization);
	init_obj.register_initializer(initialize_my_module);
	init_obj.register_terminator(uninitialize_my_module);
	init_obj.set_minimum_library_initialization_level(MODULE_INITIALIZATION_LEVEL_SCENE);
	return init_obj.init();
}
```

- **GDScript and C#**: an **addon** in `addons/<name>/` with a `plugin.cfg` that the user enables in Project Settings > Plugins. Global classes (`class_name` / `[GlobalClass]`) take the place of `GDREGISTER_CLASS`, the plugin's `_enter_tree()`/`_exit_tree()` take the place of initialize/uninitialize.

Make it an engine module when all our games should be able to switch it on without installing anything, or when it needs engine internals.

## Checklist and common mistakes

- [ ] `config.py` with `can_build`, `configure`, `get_doc_classes`, `get_doc_path` (and `get_icons_path` if there are icons).
- [ ] `SCsub`, editor files only with `env.editor_build`.
- [ ] `register_types.h/.cpp` with the exact function names; level checked first; editor code behind `TOOLS_ENABLED`.
- [ ] Everything added in `initialize` is removed in `uninitialize`.
- [ ] Class reference in `doc_classes/`, `--doctool` without a diff; icons in `icons/`.
- [ ] Tests as `tests/*.h`.
- [ ] Builds and tests pass with `module_<name>_enabled=no`; outside code checks `MODULE_<NAME>_ENABLED` or goes through a registry.

Typical errors:

- *"undefined reference to initialize_x_module"* → function name doesn't match the folder name.
- *Editor build works, export template fails* → editor include or class used outside `TOOLS_ENABLED`.
- *Build fails with the module off* → other code includes the module's headers without the `MODULE_..._ENABLED` check.
- *Class reference missing in the editor help* → class not listed in `get_doc_classes()`.

See also: [How to add a file format](How-To-Add-A-File-Format), [How to add a Server](How-To-Add-A-Server), [How to add a new Node or Resource](How-To-Nodes-And-Resources).

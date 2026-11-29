# How to change or deprecate an API

Sooner or later a name turns out to be wrong, or a better API replaces an old one. This page shows how to change an API **without breaking** the games, scenes and scripts that already use it: when you may simply rename, when you keep the old name as a deprecated alias, and how old `.tres` files keep loading. All examples are real: the rename `AudioCommandList` → `AudioCommands` (#423, #426) and Godot's own compatibility code.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Which case is mine?](#which-case-is-mine)<br>
3\. [Where the files go](#where-the-files-go)<br>
4\. [Step by step](#step-by-step)<br>
&emsp;4.1\. [Rename a class: old files keep loading](#rename-a-class-old-files-keep-loading)<br>
&emsp;4.2\. [Rename a method: a deprecated alias](#rename-a-method-a-deprecated-alias)<br>
&emsp;4.3\. [Rename a Project Setting: still read the old one](#rename-a-project-setting-still-read-the-old-one)<br>
&emsp;4.4\. [Mark it deprecated in the class reference](#mark-it-deprecated-in-the-class-reference)<br>
&emsp;4.5\. [Change the signature of a Godot method: compat.inc](#change-the-signature-of-a-godot-method-compatinc)<br>
&emsp;4.6\. [Test that the old way still works](#test-that-the-old-way-still-works)<br>
&emsp;4.7\. [Update everything else](#update-everything-else)<br>
5\. [Our rules](#our-rules)<br>
6\. [What it means for GDScript, C# and GDExtension](#what-it-means-for-gdscript-c-and-gdextension)<br>
7\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## How it works

An API is used in three places, and each one needs its own kind of compatibility:

| Where the old name lives | What breaks if you just rename | What keeps it working |
|---|---|---|
| **Saved files** (`.tscn`, `.tres`, `project.godot`) | the file doesn't load, or the value is lost | a *compatibility class* (`ClassDB::add_compatibility_class`), reading the old setting name |
| **Scripts** (GDScript, C#) | the script doesn't compile | a *deprecated alias*: the old method name is bound to the new function |
| **GDExtensions** (compiled `.dll`/`.so`) | the extension fails to load | a *compatibility method* (`*.compat.inc`) with the old signature |

All of that compatibility code sits inside `#ifndef DISABLE_DEPRECATED`. A build with `deprecated=no` drops it, which shows you at once whether anything still depends on the old names.

## Which case is mine?

| The API is ... | What to do |
|---|---|
| **our own and not released yet** (only on a feature branch or in `truely-godot-engine` since the last release) | Just rename it. No aliases. Update docs, wiki, glossary and tests in the same issue. |
| **our own and already released** | Ask the owner. Default: rename, keep old files loading and keep a deprecated alias, as in #426. |
| **Godot's own API** that our new API replaces | Never remove or rebuild it. Mark it **deprecated** in the class reference, pointing to the new API (example: `TranslationServer` text methods → `TextLocalizationServer`, #339). |
| **Godot's own method** whose parameters you must change | Avoid it. If you can't: a compatibility method in `<file>.compat.inc`. |

The background is in [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), rules "Ergänzen statt ersetzen" (additive, not destructive) and "Unveröffentlichte API" (section 1.1 and 1.2a).

## Where the files go

| What | Where | Example |
|---|---|---|
| Compatibility class (old type name in saved files) | right after `GDREGISTER_CLASS` of the new class, e.g. `scene/register_scene_types.cpp` | `ClassDB::add_compatibility_class("AudioCommandList", "AudioCommands");` |
| Deprecated alias of a method | `_bind_methods()` of the class | `execute_list` in `scene/audio/audio_mixer_server.cpp` |
| Old Project Setting name | where the setting is read | `filesystem/resources/preload_lists` in `core/io/resource_database.cpp` |
| Compatibility methods for GDExtension | `<file>.compat.inc` next to the `.cpp`, included at its top | `editor/inspector/editor_inspector.compat.inc` |
| Allowed API changes for GDExtension | `misc/extension_api_validation/<version>/GH-<pr>.txt` | |
| `deprecated="..."` attribute | `doc/classes/<Class>.xml` | `doc/classes/AudioMixerServer.xml` |
| Test that old files/names still work | the class's test file, inside `#ifndef DISABLE_DEPRECATED` | `tests/scene/test_audio_command.cpp` |

## Step by step

### Rename a class: old files keep loading

A `.tres` file stores the class name: `[gd_resource type="AudioCommandList" ...]`. After a rename, the loader would not find that class any more. One line maps the old name to the new class, [`scene/register_scene_types.cpp` (lines 1146–1149)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/register_scene_types.cpp#L1146-L1149):

```cpp
GDREGISTER_CLASS(AudioCommands);
#ifndef DISABLE_DEPRECATED
	// Renamed in 0.2.2 (naming rule: no container type in a name); saved resources keep loading.
	ClassDB::add_compatibility_class("AudioCommandList", "AudioCommands");
#endif // DISABLE_DEPRECATED
```

What this does and doesn't do:

- Saved scenes and resources with the old name **load** as the new class. When they are saved again, they get the new name.
- **Scripts** that write `AudioCommandList.new()` or `var x: AudioCommandList` do **not** work any more. Say that in the class reference, as [`AudioCommands.xml` (line 8)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/AudioCommands.xml#L8) does.
- Rename the files too (`audio_command_list.*` → `audio_commands.*`, `doc/classes/AudioCommandList.xml` → `AudioCommands.xml`) with `git mv`, so the history follows.
- If your class can be saved in our text formats (JSON, INI, TOML, …), check that `ResourceTextSerializer` also maps the old type name. #426 had to fix that separately.

### Rename a method: a deprecated alias

Bind the old name **to the new function** a second time. Nothing else is needed: same code, two names. See [`audio_mixer_server.cpp` (lines 1259–1262)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/audio/audio_mixer_server.cpp#L1259-L1262):

```cpp
ClassDB::bind_method(D_METHOD("execute_commands", "commands"), &AudioMixerServer::execute_commands);
#ifndef DISABLE_DEPRECATED
	ClassDB::bind_method(D_METHOD("execute_list", "commands"), &AudioMixerServer::execute_commands); // Deprecated alias.
#endif
```

The same works for a renamed **property**: bind the old setter and getter names as aliases, and add the old property with `ADD_PROPERTY` and `PROPERTY_USAGE_NO_EDITOR`, so old files still set it but the Inspector only shows the new one. (Not used in #426; this is the usual Godot pattern.)

For a renamed **signal**, there is no alias: emit both signals during the deprecation time, or keep the old name.

### Rename a Project Setting: still read the old one

A project that set the old name in `project.godot` should keep its value. Define only the new setting, but also read the old one if it's there, [`core/io/resource_database.cpp` (lines 660–669)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/core/io/resource_database.cpp#L660-L669):

```cpp
if (settings_singleton->has_setting("filesystem/resources/preloads")) {
	paths = GLOBAL_GET("filesystem/resources/preloads");
}
#ifndef DISABLE_DEPRECATED
	// Deprecated name of the setting, still read.
	if (settings_singleton->has_setting("filesystem/resources/preload_lists")) {
		const PackedStringArray legacy_paths = GLOBAL_GET("filesystem/resources/preload_lists");
		paths.append_array(legacy_paths);
	}
#endif
```

More about settings: [How to add a Project Setting](How-To-Add-Project-Settings).

### Mark it deprecated in the class reference

Add `deprecated="..."` to the method, member, signal or class in `doc/classes/<Class>.xml` and point to the replacement. [`AudioMixerServer.xml` (lines 163–169)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/AudioMixerServer.xml#L163-L169):

```xml
<method name="execute_list" deprecated="Use [method execute_commands] instead.">
	<return type="int" enum="Error" />
	<param index="0" name="commands" type="AudioCommands" />
	<description>
		Deprecated alias of [method execute_commands].
	</description>
</method>
```

This is also how we retire a **Godot** API that our feature replaces. The code stays as it is; only the docs change. Example: `TranslationServer.add_translation` is marked `deprecated="Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code."` ([`TranslationServer.xml`, line 33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/TranslationServer.xml#L33)).

The editor then shows the member as deprecated in the help and in code completion, and C# gets an `[Obsolete]` attribute (see below).

### Change the signature of a Godot method: compat.inc

A compiled GDExtension calls a method by its name **and a hash of its signature**. If you add a parameter to an existing Godot method, the old hash disappears and the extension fails to load. Godot solves that with a compatibility method that has the *old* signature and calls the new one.

Real example, [`editor/inspector/editor_inspector.compat.inc` (lines 31–45)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_inspector.compat.inc#L31-L45): `add_property_editor` got a fourth parameter, the old three-parameter version stays available:

```cpp
#ifndef DISABLE_DEPRECATED

void EditorInspectorPlugin::_add_property_editor_bind_compat_92322(const String &p_for_property, Control *p_prop, bool p_add_to_end) {
	add_property_editor(p_for_property, p_prop, p_add_to_end, "");
}

void EditorInspectorPlugin::_bind_compatibility_methods() {
	ClassDB::bind_compatibility_method(D_METHOD("add_property_editor", "property", "editor", "add_to_end"), &EditorInspectorPlugin::_add_property_editor_bind_compat_92322, DEFVAL(false));
}

#endif // DISABLE_DEPRECATED
```

Three pieces belong together:

1. The `.compat.inc` file, included at the top of the `.cpp` ([`editor_inspector.cpp`, line 32](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_inspector.cpp#L32)): `#include "editor_inspector.compat.inc"`.
2. The declarations in the header, also inside `#ifndef DISABLE_DEPRECATED` ([`editor_inspector.h`, lines 374–377](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/editor/inspector/editor_inspector.h#L374-L377)).
3. The number in the name (`_92322`) is the PR or issue that made the change, so the next person knows why it exists.

The CI checks this with the step "Check for GDExtension compatibility" ([`linux_builds.yml`, lines 263–267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/.github/workflows/linux_builds.yml#L263-L267)). It compares the API with the last stable Godot release. An intended break must be listed in `misc/extension_api_validation/<version>/` with an explanation ([README](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/misc/extension_api_validation/README.md)). Our own new classes are not part of that stable API, so this only matters when you touch Godot's existing methods. That's one more reason to add new methods instead of changing old ones.

### Test that the old way still works

Write a test that uses the **old** name and expects the **new** behavior, inside `#ifndef DISABLE_DEPRECATED`. [`tests/scene/test_audio_command.cpp` (lines 457–472)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/scene/test_audio_command.cpp#L457-L472) writes a `.tres` with the old type and loads it:

```cpp
#ifndef DISABLE_DEPRECATED
TEST_CASE("[AudioCommands] A .tres with the old type AudioCommandList loads as AudioCommands") {
	const String path = TestUtils::get_temp_path("old_audio_command_list.tres");
	Ref<FileAccess> file = FileAccess::open(path, FileAccess::WRITE);
	REQUIRE(file.is_valid());
	file->store_string("[gd_resource type=\"AudioCommandList\" format=3]\n\n[sub_resource type=\"AudioCommand\" id=\"1\"]\ncommand_name = &\"pad\"\n\n[resource]\ncommands = [SubResource(\"1\")]\n");
	file.unref();

	const Ref<AudioCommands> loaded = ResourceLoader::load(path, "", ResourceFormatLoader::CACHE_MODE_IGNORE);
	REQUIRE(loaded.is_valid());
	CHECK(loaded->get_class() == "AudioCommands");
	// ...
}
#endif // DISABLE_DEPRECATED
```

Write the old file as a string in the test, not as a file in the repository: then the test shows exactly which old format it protects.

### Update everything else

A rename is only done when nothing points to the old name any more. Search for it everywhere:

```bash
git grep -n "AudioCommandList"
```

Then update, in the same issue:

- `doc/classes/*.xml` (other classes link to it with `[AudioCommandList]`), then `--doctool` without a diff.
- [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md): the new term, with a note "was `AudioCommandList` before 0.2.2".
- Wiki: the `Class-<New>` page, the guides that mention it, the sidebar. Leave the old `Class-<Old>` page as a short redirect ("Renamed to …") so old links still lead somewhere.
- Error messages and comments that name the old class.
- The test project: GDScript and C# checks use the new name.
- C# glue: regenerate it, see [How to test and check](How-To-Test-And-Check).

## Our rules

- **Additive, not destructive.** New APIs get their own names and data model; Godot APIs they replace are only marked deprecated, never removed (until the owner decides otherwise for a release of our own engine).
- **Our unreleased API: rename freely.** No alias for something nobody could use yet.
- **Every compatibility line** is inside `#ifndef DISABLE_DEPRECATED` and has a one-line comment *why* (which rename, which version).
- **Point to the replacement** in every `deprecated="..."`: "Use [method X] instead."
- **Never renumber enum values** — that's a silent break of saved files, no alias can fix it.

## What it means for GDScript, C# and GDExtension

**GDScript**: a deprecated alias keeps scripts running. The editor shows the old name as deprecated in the help and code completion. A renamed class (not an alias) breaks scripts that use the old class name; the compatibility class only helps saved files.

**C#**: the glue generator turns every `deprecated="..."` into an `[Obsolete("...")]` attribute ([`bindings_generator.cpp`, line 2170](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/modules/mono/editor/bindings_generator.cpp#L2170)). Old code still compiles, with a warning. After any rename, regenerate the glue and rebuild the assemblies, or C# still sees the old API. A renamed class gets a renamed C# class (`AudioCommandList` → `AudioCommands`); C# code using the old name stops compiling.

**C++ (GDExtension)**: calls go through method name + hash. A deprecated alias works (it's a normal bound method). A changed signature needs a compatibility method (`.compat.inc`), otherwise the extension fails to load. Extensions get the new names after regenerating `extension_api.json` (`--dump-extension-api`) and rebuilding `godot-cpp`.

The same ideas work in your own script code: keep an old function name as a thin wrapper that calls the new one and mark it with a `## @deprecated` doc comment (GDScript) or `[Obsolete]` (C#).

## Checklist and common mistakes

- [ ] Decided the case: own unreleased (rename) / own released (ask, alias) / Godot API (deprecate only).
- [ ] Old saved files load: `add_compatibility_class`, old setting still read.
- [ ] Old script calls work: alias bound with the old name to the new function.
- [ ] Godot method signature changed? `.compat.inc` with `bind_compatibility_method`.
- [ ] All compatibility code inside `#ifndef DISABLE_DEPRECATED`, with a comment.
- [ ] `deprecated="Use ... instead."` in the class reference; `--doctool` without a diff.
- [ ] Test with the old name, inside `#ifndef DISABLE_DEPRECATED`.
- [ ] `git grep` for the old name returns only the compatibility lines.
- [ ] Glossary, wiki (with a redirect page), test project, C# glue updated.

Typical errors:

- *Old `.tres` files fail to load ("Cannot get class")* → compatibility class missing or misspelled.
- *Build with `deprecated=no` fails* → a compatibility line outside `#ifndef DISABLE_DEPRECATED`, or a test that uses the old name without the guard.
- *C# still shows the old name, or not the `[Obsolete]`* → glue not regenerated.
- *"Check for GDExtension compatibility" fails in the CI* → a Godot method signature changed without a compatibility method or a validation entry.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to add a Project Setting](How-To-Add-Project-Settings), [How to test and check](How-To-Test-And-Check).

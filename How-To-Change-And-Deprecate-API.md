# How to change or deprecate an API

Sooner or later a name is wrong, or a better API replaces an old one. This page shows how to change an API **without breaking** the games, scenes and scripts that use it: when you may just rename, when you keep a deprecated alias, and how old `.tres` files keep loading. Real examples: the rename `AudioCommandList` -> `AudioCommands` (#423, #426) and Godot's own compatibility code.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [How it works](#how-it-works)<br>
3\. [Which case is mine?](#which-case-is-mine)<br>
4\. [Where the files go](#where-the-files-go)<br>
5\. [Step 1: Rename a class](#step-1-rename-a-class)<br>
6\. [Step 2: Rename a method](#step-2-rename-a-method)<br>
7\. [Step 3: Rename a Project Setting](#step-3-rename-a-project-setting)<br>
8\. [Step 4: Mark it deprecated in the class reference](#step-4-mark-it-deprecated-in-the-class-reference)<br>
9\. [Step 5: Change a Godot method signature (compat.inc)](#step-5-change-a-godot-method-signature-compatinc)<br>
10\. [Step 6: Test the old way](#step-6-test-the-old-way)<br>
11\. [Step 7: Update everything else](#step-7-update-everything-else)<br>
12\. [Watch out](#watch-out)<br>
13\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
14\. [Checklist](#checklist)
<!-- /toc -->

## At a glance

1. Find your case (table below): own unreleased, own released, or a Godot API.
2. Renamed class? `ClassDB::add_compatibility_class`.
3. Renamed method? Bind the old name to the new function.
4. Renamed setting? Still read the old one.
5. Mark the old thing `deprecated="Use ... instead."` in the class reference.
6. Changed a Godot method signature? A `.compat.inc` method.
7. Test the old way; `git grep` the old name; update docs, wiki, glossary, glue.

## How it works

An API lives in three places. Each needs its own compatibility:

| Old name lives in | Breaks if you just rename | What keeps it working |
|---|---|---|
| **Saved files** (`.tscn`, `.tres`, `project.godot`) | file does not load, value lost | a *compatibility class*, reading the old setting name |
| **Scripts** (GDScript, C#) | script does not compile | a *deprecated alias*: old name bound to the new function |
| **GDExtensions** (`.dll` / `.so`) | extension fails to load | a *compatibility method* (`*.compat.inc`) with the old signature |

- All compatibility code sits inside `#ifndef DISABLE_DEPRECATED`. A build with `deprecated=no` drops it, so you see what still depends on the old names.

## Which case is mine?

| The API is ... | Do this |
|---|---|
| **our own, not released** (feature branch, or `truely-godot-engine` since the last release) | Just rename. No aliases. Update docs, wiki, glossary, tests in the same issue. |
| **our own, released** | Ask the owner. Default: rename, keep old files loading, keep a deprecated alias (as in #426). |
| **Godot's API** that our new API replaces | Never remove it. Mark it **deprecated**, point to the new API (`TranslationServer` text methods -> `TextLocalizationServer`, #339). |
| **a Godot method** whose parameters you must change | Avoid it. If you cannot: `<file>.compat.inc`. |

Background: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), "Ergänzen statt ersetzen" and "Unveröffentlichte API" (1.1, 1.2a).

## Where the files go

| What | Where |
|---|---|
| Compatibility class | right after `GDREGISTER_CLASS` of the new class, e.g. [`scene/register_scene_types.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/register_scene_types.cpp) |
| Deprecated method alias | `_bind_methods()`, e.g. [`scene/audio/audio_mixer_server.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/scene/audio/audio_mixer_server.cpp) |
| Old Project Setting name | where it is read, e.g. [`core/io/resource_database.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/io/resource_database.cpp) |
| Compat methods for GDExtension | `<file>.compat.inc` next to the `.cpp`, e.g. [`editor/inspector/editor_inspector.compat.inc`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/editor/inspector/editor_inspector.compat.inc) |
| Allowed GDExtension API changes | [`misc/extension_api_validation/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/misc/extension_api_validation) `<version>/GH-<pr>.txt` |
| `deprecated="..."` attribute | [`doc/classes/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/doc/classes) `<Class>.xml` |
| Test of the old way | the class test file, e.g. [`tests/scene/test_audio_command.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/tests/scene/test_audio_command.cpp) |

## Step 1: Rename a class

- A `.tres` stores the class name (`[gd_resource type="AudioCommandList" ...]`). One line maps the old name to the new class:

<!-- embed: scene/register_scene_types.cpp#L1145-L1149 -->
```cpp
    GDREGISTER_CLASS(AudioCommands);
#ifndef DISABLE_DEPRECATED
    // Renamed in 0.2.2 (naming rule: no container type in a name); saved resources keep loading.
    ClassDB::add_compatibility_class("AudioCommandList", "AudioCommands");
#endif // DISABLE_DEPRECATED
```
<sub>[`scene/register_scene_types.cpp`, lines 1145–1149](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/register_scene_types.cpp#L1145-L1149)</sub>
<!-- /embed -->

- Saved scenes and resources with the old name **load** as the new class, and get the new name when saved again.
- **Scripts** with `AudioCommandList.new()` or `var x: AudioCommandList` do **not** work any more. Say so in the class reference:

<!-- embed: doc/classes/AudioCommands.xml#L8 -->
```xml
[b]Note:[/b] This class was called [code]AudioCommandList[/code] before 0.2.2. The old name is deprecated: saved resources with the old type still load as [AudioCommands], but scripts must use the new name.
```
<sub>[`doc/classes/AudioCommands.xml`, line 8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/doc/classes/AudioCommands.xml#L8)</sub>
<!-- /embed -->

- Rename the files with `git mv` (`audio_command_list.*` -> `audio_commands.*`, the XML too), so history follows.
- Class saved by our text formats (JSON, INI, TOML, ...)? Check that `ResourceTextSerializer` maps the old type name too (#426 fixed that separately).

## Step 2: Rename a method

- Bind the old name **to the new function** a second time. Same code, two names:

<!-- embed: scene/audio/audio_mixer_server.cpp#L1259-L1262 -->
```cpp
    ClassDB::bind_method(D_METHOD("execute_commands", "commands"), &AudioMixerServer::execute_commands);
#ifndef DISABLE_DEPRECATED
    ClassDB::bind_method(D_METHOD("execute_list", "commands"), &AudioMixerServer::execute_commands); // Deprecated alias.
#endif
```
<sub>[`scene/audio/audio_mixer_server.cpp`, lines 1259–1262](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/audio/audio_mixer_server.cpp#L1259-L1262)</sub>
<!-- /embed -->

- A renamed **property**: bind old setter and getter as aliases, and add the old property with `PROPERTY_USAGE_NO_EDITOR`, so old files still set it but the Inspector shows only the new one. This is the usual Godot pattern (not used in #426).
- A renamed **signal** has no alias: emit both during the deprecation time, or keep the old name.

## Step 3: Rename a Project Setting

- Define only the new setting, but still read the old one if present. More: [How to add Project Settings](How-To-Add-Project-Settings).

<!-- embed: core/io/resource_database.cpp#L660-L669 -->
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
<sub>[`core/io/resource_database.cpp`, lines 660–669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/io/resource_database.cpp#L660-L669)</sub>
<!-- /embed -->

## Step 4: Mark it deprecated in the class reference

- Add `deprecated="..."` to the method, member, signal or class, and point to the replacement:

<!-- embed: doc/classes/AudioMixerServer.xml#L163-L169 -->
```xml
<method name="execute_list" deprecated="Use [method execute_commands] instead.">
    <return type="int" enum="Error" />
    <param index="0" name="commands" type="AudioCommands" />
    <description>
        Deprecated alias of [method execute_commands].
    </description>
</method>
```
<sub>[`doc/classes/AudioMixerServer.xml`, lines 163–169](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/doc/classes/AudioMixerServer.xml#L163-L169)</sub>
<!-- /embed -->

- This also retires a **Godot** API that our feature replaces. The code stays, only the docs change:

<!-- embed: doc/classes/TranslationServer.xml#L33 -->
```xml
<method name="add_translation" deprecated="Use [TextLocalizationServer] and [TextLocalizationCatalog] for texts in game code.">
```
<sub>[`doc/classes/TranslationServer.xml`, line 33](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/doc/classes/TranslationServer.xml#L33)</sub>
<!-- /embed -->

- The editor shows it as deprecated in help and code completion. C# gets `[Obsolete]`.

## Step 5: Change a Godot method signature (compat.inc)

- A compiled GDExtension calls a method by name **and a hash of its signature**. Add a parameter and the old hash is gone: the extension fails to load. Fix: a compat method with the *old* signature that calls the new one. Here `add_property_editor` got a fourth parameter:

<!-- embed: editor/inspector/editor_inspector.compat.inc#L31-L45 -->
```cpp
#ifndef DISABLE_DEPRECATED

#include "editor_inspector.h"

#include "core/object/class_db.h"

void EditorInspectorPlugin::_add_property_editor_bind_compat_92322(const String &p_for_property, Control *p_prop, bool p_add_to_end) {
    add_property_editor(p_for_property, p_prop, p_add_to_end, "");
}

void EditorInspectorPlugin::_bind_compatibility_methods() {
    ClassDB::bind_compatibility_method(D_METHOD("add_property_editor", "property", "editor", "add_to_end"), &EditorInspectorPlugin::_add_property_editor_bind_compat_92322, DEFVAL(false));
}

#endif // DISABLE_DEPRECATED
```
<sub>[`editor/inspector/editor_inspector.compat.inc`, lines 31–45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/inspector/editor_inspector.compat.inc#L31-L45)</sub>
<!-- /embed -->

- Three pieces belong together:
  - the `.compat.inc`, included at the top of the `.cpp`:

<!-- embed: editor/inspector/editor_inspector.cpp#L32 -->
```cpp
#include "editor_inspector.compat.inc"
```
<sub>[`editor/inspector/editor_inspector.cpp`, line 32](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/inspector/editor_inspector.cpp#L32)</sub>
<!-- /embed -->

  - the declarations in the header, also in `#ifndef DISABLE_DEPRECATED`:

<!-- embed: editor/inspector/editor_inspector.h#L374-L377 -->
```cpp
#ifndef DISABLE_DEPRECATED
    void _add_property_editor_bind_compat_92322(const String &p_for_property, Control *p_prop, bool p_add_to_end);
    static void _bind_compatibility_methods();
#endif // DISABLE_DEPRECATED
```
<sub>[`editor/inspector/editor_inspector.h`, lines 374–377](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/editor/inspector/editor_inspector.h#L374-L377)</sub>
<!-- /embed -->

  - the number in the name (`_92322`) is the PR or issue of the change.
- CI step "Check for GDExtension compatibility" compares with the last stable Godot:

<!-- embed: .github/workflows/linux_builds.yml#L263-L267 -->
```yaml
# Check API backwards compatibility
- name: Check for GDExtension compatibility – JSON check
  if: matrix.api-compat
  run: |
    ./misc/scripts/validate_extension_api.sh "${{ matrix.bin }}"
```
<sub>[`.github/workflows/linux_builds.yml`, lines 263–267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/.github/workflows/linux_builds.yml#L263-L267)</sub>
<!-- /embed -->

- An intended break goes into `misc/extension_api_validation/<version>/` with an explanation ([README](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/misc/extension_api_validation/README.md)). Our own new classes are not part of that stable API, so this only matters for Godot's existing methods. Another reason to add methods instead of changing them.

## Step 6: Test the old way

- Use the **old** name, expect the **new** behavior, inside `#ifndef DISABLE_DEPRECATED`. Write the old file as a string in the test, so the test shows exactly which old format it protects.

<!-- embed: tests/scene/test_audio_command.cpp#L457-L472 -->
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
    CHECK(loaded->get_commands().size() == 1);
    CHECK(loaded->find_command("pad").is_valid());
    DirAccess::remove_absolute(path);
}
#endif // DISABLE_DEPRECATED
```
<sub>[`tests/scene/test_audio_command.cpp`, lines 457–472](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/tests/scene/test_audio_command.cpp#L457-L472)</sub>
<!-- /embed -->

## Step 7: Update everything else

A rename is done only when nothing points to the old name:

```bash
git grep -n "AudioCommandList"
```

- `doc/classes/*.xml` (links like `[AudioCommandList]`), then `--doctool` without a diff.
- [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md): the new term, with "was `AudioCommandList` before 0.2.2".
- Wiki: `Class-<New>`, guides, sidebar. Leave `Class-<Old>` as a short "Renamed to ..." redirect.
- Error messages and comments; the test project checks.
- C# glue: regenerate ([How to test and check](How-To-Test-And-Check)).

## Watch out

- **Additive, not destructive.** New APIs get their own names; replaced Godot APIs are only marked deprecated.
- **Our unreleased API: rename freely.** No alias for something nobody could use.
- Every compatibility line is inside `#ifndef DISABLE_DEPRECATED` with a one-line comment: which rename, which version.
- Every `deprecated="..."` points to the replacement.
- **Never renumber enum values.** A silent break of saved files; no alias fixes it.
- Old `.tres` fails ("Cannot get class") -> compatibility class missing or misspelled.
- `deprecated=no` build fails -> a compat line or old-name test outside `#ifndef DISABLE_DEPRECATED`.
- C# still shows the old name or no `[Obsolete]` -> glue not regenerated.
- CI "Check for GDExtension compatibility" fails -> a Godot signature changed without compat method or validation entry.

## From GDScript, C# or GDExtension?

- **GDScript:** an alias keeps scripts running; the editor shows the old name as deprecated. A renamed class (not an alias) breaks scripts; the compatibility class only helps saved files.
- **C#:** the glue generator turns `deprecated="..."` into `[Obsolete("...")]`. Old code compiles with a warning. After any rename regenerate the glue and rebuild the assemblies. A renamed class is a renamed C# class.

<!-- embed: modules/mono/editor/bindings_generator.cpp#L2169-L2172 -->
```cpp
if (itype.is_deprecated) {
    output.append("[Obsolete(\"");
    output.append(bbcode_to_text(itype.deprecation_message, &itype));
    output.append("\")]\n");
```
<sub>[`modules/mono/editor/bindings_generator.cpp`, lines 2169–2172](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/mono/editor/bindings_generator.cpp#L2169-L2172)</sub>
<!-- /embed -->

- **GDExtension (C++):** an alias works (a normal bound method). A changed signature needs a compat method. Extensions get new names after `--dump-extension-api` and a `godot-cpp` rebuild.
- Same idea in your own scripts: keep the old function as a thin wrapper, mark it `## @deprecated` (GDScript) or `[Obsolete]` (C#).

## Checklist

- [ ] Case decided: own unreleased (rename) / own released (ask, alias) / Godot API (deprecate only).
- [ ] Old saved files load: compatibility class, old setting read.
- [ ] Old script calls work: alias bound.
- [ ] Godot signature changed? `.compat.inc` with `bind_compatibility_method`.
- [ ] All compat code in `#ifndef DISABLE_DEPRECATED`, with a comment.
- [ ] `deprecated="Use ... instead."`; `--doctool` without a diff.
- [ ] Test with the old name, guarded.
- [ ] `git grep` of the old name returns only compat lines.
- [ ] Glossary, wiki with redirect, test project, C# glue.

See also: [How to add a new Node or Resource](How-To-Nodes-And-Resources), [How to add Project Settings](How-To-Add-Project-Settings), [How to test and check](How-To-Test-And-Check).

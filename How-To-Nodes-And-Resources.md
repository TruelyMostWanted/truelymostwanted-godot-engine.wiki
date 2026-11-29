# How to add a new Node or Resource

This page walks you through adding a new class to the engine itself: a **Resource** (data you edit in the Inspector and save as a file) or a **Node** (something that lives in a scene). It uses a real pair from this fork as the model to copy: [`Cutscene`](Class-Cutscene) (Resource) and [`CutscenePlayer`](Class-CutscenePlayer) (Node), from issue #486.

Code links point to a fixed commit, so the line numbers stay correct even when the files change later.

<!-- toc -->
**Contents**

1\. [Resource or Node?](#resource-or-node)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Names and file layout](#names-and-file-layout)<br>
4\. [Step by step: a new Resource](#step-by-step-a-new-resource)<br>
&emsp;4.1\. [Write the header](#write-the-header)<br>
&emsp;4.2\. [Write the setters](#write-the-setters)<br>
&emsp;4.3\. [Bind methods, properties and enums](#bind-methods-properties-and-enums)<br>
&emsp;4.4\. [Register the class](#register-the-class)<br>
5\. [Step by step: a new Node](#step-by-step-a-new-node)<br>
6\. [Icon, class reference, tests](#icon-class-reference-tests)<br>
7\. [Build and check](#build-and-check)<br>
8\. [Can I do this from GDScript, C# or GDExtension?](#can-i-do-this-from-gdscript-c-or-gdextension)<br>
9\. [Checklist and common mistakes](#checklist-and-common-mistakes)
<!-- /toc -->

## Resource or Node?

Ask yourself one question: **does it need to be in the scene tree?**

| You want ... | Use | Example in Godot | Example in this fork |
|---|---|---|---|
| Data: edit it in the Inspector, save it as `.tres`, share it between scenes | `Resource` | `Animation`, `AudioStream` | `Cutscene`, `FlowGraph`, `SpriteSheet` |
| The state of one *use* of that data (current time, current step) | `RefCounted` ("playback") | `AudioStreamPlayback` | `FlowGraphPlayback` |
| Something that lives in a scene: `_process`, a transform, a place in the tree | `Node` | `AudioStreamPlayer` | `CutscenePlayer`, `SubtitlePlayer` |
| Shared state for the whole game | Server (singleton) | `AudioServer` | `PathPrefixServer`, settings servers |

Most features are **Resource + Node**: the Resource holds the data, the Node is a *thin* bridge that plays it. Keep the logic out of the Node where you can. The full reasoning is in [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) (section 2).

## Where the files go

| What | Folder | Example |
|---|---|---|
| Resources | `scene/resources/` (or a sub-folder like `scene/resources/audio/`) | `scene/resources/cutscene.h` / `.cpp` |
| Nodes (general) | `scene/main/` | `scene/main/cutscene_player.h` / `.cpp` |
| Nodes for 2D / 3D / GUI | `scene/2d/`, `scene/3d/`, `scene/gui/` | `scene/gui/locale_option_button.h` |
| Audio nodes and helpers | `scene/audio/` | `scene/audio/audio_command.h` |
| A whole optional feature | `modules/<name>/` with its own `register_types.cpp` | `modules/flow_graph/` |
| Registration | `scene/register_scene_types.cpp` (or the module's `register_types.cpp`) | |
| Class reference | `doc/classes/<ClassName>.xml` (or `modules/<name>/doc_classes/`) | `doc/classes/Cutscene.xml` |
| Editor icon | `editor/icons/<ClassName>.svg` | `editor/icons/SubtitlePlayer.svg` |
| Unit tests | `tests/scene/test_<name>.cpp` | `tests/scene/test_cutscene.cpp` |

You don't need to touch any build file: every `SCsub` in these folders already picks up all `*.cpp` files. Only a brand-new folder needs its own `SCsub` (copy one from a sibling folder).

## Names and file layout

- **Class:** `PascalCase`, acronyms in capitals like Godot does (`HTTPRequest`, `TTSServer`). C# turns them into `HttpRequest`, `TtsServer` by itself.
- **Files:** `snake_case`, same name as the class: `CutscenePlayer` → `cutscene_player.h` + `cutscene_player.cpp`.
- **Methods, properties, signals:** `snake_case`. Booleans are a property without `is_`, the getter has it: property `skippable`, getter `is_skippable()`.
- **Enums:** type in `PascalCase`, values in `UPPER_SNAKE_CASE` with a common prefix and a `*_MAX` at the end (`SOURCE_NONE` … `SOURCE_MAX`).
- **No type in the name:** one thing is singular, a collection is plural: `DialogueSpeaker` / `DialogueSpeakers`, never `...List` or `...Array`.
- **No name clashes:** before you pick a name, search for it: `grep -rn "class MyName\b" core scene servers modules editor`.
- **Every file** starts with the Godot license header (copy it from any `.h` file) and the header uses `#pragma once`.

More rules: [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md) (section 1.2 and 1.2a).

## Step by step: a new Resource

### Write the header

Open [`scene/resources/cutscene.h` (lines 40–87)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.h#L40-L87) next to your new file. The shape is always the same:

```cpp
#pragma once

#include "core/io/resource.h"

class Cutscene : public Resource {
	GDCLASS(Cutscene, Resource); // 1. The macro that makes it a Godot class.

public:
	enum Source { // 2. Enums first, public.
		SOURCE_NONE,
		SOURCE_ANIMATION,
		SOURCE_SCENE,
		SOURCE_VIDEO,
		SOURCE_MAX,
	};

private:
	String scene_path; // 3. The data, with defaults.
	bool skippable = true;

protected:
	static void _bind_methods(); // 4. Where the API is made visible.

public:
	void set_skippable(bool p_skippable); // 5. One setter and one getter per property.
	bool is_skippable() const { return skippable; }
};

VARIANT_ENUM_CAST(Cutscene::Source); // 6. Needed for every enum you bind.
```

Things to watch:

- Parameters start with `p_` (`p_skippable`), output parameters with `r_`.
- A Resource holds **data only**: no "current position", no timer. That belongs in the Node or a playback object.

### Write the setters

Every setter of a Resource calls `emit_changed()`. That signal is how the Inspector, previews and Nodes that use the Resource find out that something changed. See [`cutscene.cpp` (lines 63–66)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.cpp#L63-L66):

```cpp
void Cutscene::set_skippable(bool p_skippable) {
	skippable = p_skippable;
	emit_changed();
}
```

### Bind methods, properties and enums

`_bind_methods()` is the API. Whatever you bind here is what GDScript sees directly, what C# gets through the generated glue, and what GDExtension sees. Whatever you **don't** bind does not exist for them. See [`cutscene.cpp` (lines 195–225)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.cpp#L195-L225):

```cpp
void Cutscene::_bind_methods() {
	// 1. Every public method, with the names of its parameters.
	ClassDB::bind_method(D_METHOD("set_skippable", "skippable"), &Cutscene::set_skippable);
	ClassDB::bind_method(D_METHOD("is_skippable"), &Cutscene::is_skippable);
	ClassDB::bind_method(D_METHOD("validate"), &Cutscene::validate);

	// 2. Properties: type, name, hint (how the Inspector edits it), then setter and getter.
	ADD_PROPERTY(PropertyInfo(Variant::STRING, "scene_path", PROPERTY_HINT_FILE, "*.tscn,*.scn"), "set_scene_path", "get_scene_path");
	ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skippable"), "set_skippable", "is_skippable");
	ADD_PROPERTY(PropertyInfo(Variant::FLOAT, "skip_hold_time", PROPERTY_HINT_RANGE, "0,10,0.05,or_greater,suffix:s"), "set_skip_hold_time", "get_skip_hold_time");

	// 3. Every enum value.
	BIND_ENUM_CONSTANT(SOURCE_NONE);
	BIND_ENUM_CONSTANT(SOURCE_ANIMATION);
	// ...
}
```

The **hint** decides which field the Inspector shows. The ones you will use most:

| Hint | Inspector shows | Hint string example |
|---|---|---|
| none | default field for the type | |
| `PROPERTY_HINT_RANGE` | slider / spin box | `"0,10,0.05,or_greater,suffix:s"` |
| `PROPERTY_HINT_ENUM` | drop-down (`OptionButton`) | `"Plain,Godot Variant"` |
| `PROPERTY_HINT_FILE` | path with a file dialog | `"*.tscn,*.scn"` |
| `PROPERTY_HINT_DIR` | path with a folder dialog | |
| `PROPERTY_HINT_RESOURCE_TYPE` | resource picker | `"Cutscene"` |
| `PROPERTY_HINT_NODE_PATH_VALID_TYPES` | node picker limited to a type | `"AnimationPlayer"` |
| `PROPERTY_HINT_INPUT_NAME` | input action picker | `"show_builtin,loose_mode"` |

Property names are also the keys when the Resource is saved as `.tres`, JSON, INI or CSV. Pick them carefully; renaming later breaks saved files.

To change a hint **at runtime** (for example a list of suggestions that depends on another property), override `_validate_property()`. `Cutscene` does that to suggest the animations of the chosen scene: [`cutscene.cpp` (lines 156–172)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/resources/cutscene.cpp#L156-L172). Call `notify_property_list_changed()` in the setter of the property it depends on, so the Inspector asks again.

### Register the class

One line in `register_scene_types()` makes the class known to the engine (you can create it in the Inspector, `ClassDB` knows it, scripts can use it). See [`scene/register_scene_types.cpp` (lines 551–552)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/register_scene_types.cpp#L551-L552):

```cpp
#include "scene/resources/cutscene.h" // at the top, with the other includes

GDREGISTER_CLASS(Cutscene); // Fork: cutscenes (#486).
GDREGISTER_CLASS(CutscenePlayer);
```

- `GDREGISTER_CLASS`: normal class you can create.
- `GDREGISTER_ABSTRACT_CLASS`: a base class nobody should create directly.
- `GDREGISTER_VIRTUAL_CLASS`: a base class that scripts may extend.
- Mark your own lines with a short `// Fork: ... (#issue)` comment. It makes merges with Godot much easier.

## Step by step: a new Node

A Node is built exactly like a Resource (header, `_bind_methods()`, `GDREGISTER_CLASS`), with three differences. Compare with [`scene/main/cutscene_player.h` (lines 43–112)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/cutscene_player.h#L43-L112):

**1. It reacts to the scene through notifications.** Instead of `_process()` and `_exit_tree()` like in GDScript, C++ nodes use `_notification()`. See [`cutscene_player.cpp` (lines 349–365)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/cutscene_player.cpp#L349-L365):

```cpp
void CutscenePlayer::_notification(int p_what) {
	switch (p_what) {
		case NOTIFICATION_INTERNAL_PROCESS: {
			// Runs every frame, but only while set_process_internal(true).
		} break;
		case NOTIFICATION_EXIT_TREE: {
			stop();
		} break;
	}
}
```

Use the `INTERNAL_` variants (`set_process_internal(true)`), not `set_process(true)`. Otherwise a user script on the node that overrides `_process` would turn your logic off. And only process while you have work to do: `CutscenePlayer` only processes while the skip button is held.

**2. It points at other nodes with `NodePath`s**, not with pointers. The Inspector gets a node picker limited to the right type:

```cpp
ADD_PROPERTY(PropertyInfo(Variant::OBJECT, "cutscene", PROPERTY_HINT_RESOURCE_TYPE, "Cutscene"), "set_cutscene", "get_cutscene");
ADD_PROPERTY(PropertyInfo(Variant::NODE_PATH, "animation_player", PROPERTY_HINT_NODE_PATH_VALID_TYPES, "AnimationPlayer"), "set_animation_player", "get_animation_player");
```

**3. It usually has signals**, so the game can react. See [`cutscene_player.cpp` (lines 399–402)](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/scene/main/cutscene_player.cpp#L399-L402):

```cpp
ADD_SIGNAL(MethodInfo("started"));
ADD_SIGNAL(MethodInfo("skip_progress", PropertyInfo(Variant::FLOAT, "ratio")));
ADD_SIGNAL(MethodInfo("finished"));
```

Fire them with `emit_signal(SNAME("finished"));`. The `SNAME` macro caches the name, so it is cheap to call every frame.

## Icon, class reference, tests

**Icon.** Put a 16×16 SVG named exactly like the class into `editor/icons/` (`editor/icons/CutscenePlayer.svg`). The editor finds it by name. Without one, the class shows the icon of its parent class. Copy the colors from a sibling icon so it fits the theme.

**Class reference.** Every bound class needs `doc/classes/<ClassName>.xml`. You don't write it from scratch: build the engine, then let it generate the skeleton:

```bash
bin/godot.windows.editor.x86_64.mono.exe --headless --doctool .
```

Now fill in every empty `<description>` in English. In the XML, write `>` as `&gt;`, even in code examples. Run `--doctool` again: `git status` must not show a new change. If it does, the CI will fail later. See [`doc/classes/Cutscene.xml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/doc/classes/Cutscene.xml) as a model.

**Unit tests.** Add `tests/scene/test_<name>.cpp`. Copy the top of [`tests/scene/test_cutscene.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/12bdcc424dceeba09717d7077c95bfab835d700e/tests/scene/test_cutscene.cpp#L33-L52): the line `TEST_FORCE_LINK(test_<name>)` is all it takes to be picked up, no list to edit.

```cpp
TEST_FORCE_LINK(test_cutscene)

namespace TestCutscene {
TEST_CASE("[Cutscene] Source, validation and the voice track of a video") {
	Ref<Cutscene> cutscene;
	cutscene.instantiate();
	CHECK(cutscene->get_source() == Cutscene::SOURCE_NONE);
}
} // namespace TestCutscene
```

## Build and check

1. Build with Mono: `./truely/build.ps1 module_mono_enabled=yes`.
2. Regenerate the C# glue so C# sees the new class: `bin/<exe> --headless --generate-mono-glue modules/mono/glue`, then build the assemblies (see [`FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md), section 3).
3. Run the unit tests: `bin/<exe> --headless --test --test-case="*Cutscene*"`.
4. Run `--doctool` (see above) — no diff.
5. Open the editor: **Add Node** must list the node, **New Resource** the resource, both with your icon, and **F1** must show your class reference.
6. In the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project), add the GDScript and C# checks.

## Can I do this from GDScript, C# or GDExtension?

Yes, all three can add new Nodes and Resources. They show up in **Add Node** / **New Resource** like engine classes. The difference: they live in *your project* (or your extension), not in the engine, so every other project doesn't get them for free.

**GDScript**: `class_name` registers the class, `@icon` sets the icon, `@export` makes properties.
```gdscript
@icon("res://icons/cutscene.svg")
class_name MyCutscene
extends Resource

@export_file("*.tscn", "*.scn") var scene_path: String
@export var skippable: bool = true:
	set(value):
		skippable = value
		emit_changed()
```

**C#**: `[GlobalClass]` registers it, `[Icon]` sets the icon, `[Export]` makes properties. The class must be `partial`.
```csharp
using Godot;

[GlobalClass, Icon("res://icons/cutscene.svg")]
public partial class MyCutscene : Resource
{
    [Export(PropertyHint.File, "*.tscn,*.scn")]
    public string ScenePath { get; set; } = "";

    [Export]
    public bool Skippable { get; set; } = true;
}
```

**C++ (GDExtension)**: almost the same code as in the engine (`GDCLASS`, `_bind_methods()`, `ADD_PROPERTY`), registered in your extension's `initialize` function. Includes come from `godot_cpp/`.
```cpp
#include <godot_cpp/classes/resource.hpp>

using namespace godot;

class MyCutscene : public Resource {
	GDCLASS(MyCutscene, Resource);

	bool skippable = true;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_skippable", "skippable"), &MyCutscene::set_skippable);
		ClassDB::bind_method(D_METHOD("is_skippable"), &MyCutscene::is_skippable);
		ADD_PROPERTY(PropertyInfo(Variant::BOOL, "skippable"), "set_skippable", "is_skippable");
	}

public:
	void set_skippable(bool p_skippable) {
		skippable = p_skippable;
		emit_changed();
	}
	bool is_skippable() const { return skippable; }
};

// In your register_types.cpp, at MODULE_INITIALIZATION_LEVEL_SCENE:
// GDREGISTER_CLASS(MyCutscene);
```

When to put it into the **engine** instead: when every game of ours should have it, when it needs engine internals that are not bound, or when it must be fast in a hot path.

## Checklist and common mistakes

- [ ] Right kind of class (Resource for data, Node only if it lives in the scene)?
- [ ] Every setter of a Resource calls `emit_changed()`.
- [ ] Every public method, property, signal and enum value is bound. Unbound = invisible for GDScript, C# and GDExtension.
- [ ] `VARIANT_ENUM_CAST` for every bound enum, outside the class.
- [ ] Registered with `GDREGISTER_CLASS`, include added.
- [ ] `doc/classes/<Class>.xml` filled in, `--doctool` without a diff.
- [ ] Icon in `editor/icons/<Class>.svg`.
- [ ] Unit test with `TEST_FORCE_LINK`.
- [ ] C# glue regenerated; checks in GDScript **and** C# in the test project.
- [ ] Entry in [`GLOSSARY.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/GLOSSARY.md), wiki pages `Class-<Class>` and a guide.

Typical errors:

- *"Class not found"* in the editor → `GDREGISTER_CLASS` missing, or the file that contains it was not rebuilt.
- *Property is not saved* → no setter/getter pair in `ADD_PROPERTY`, or the getter returns a copy that never changes.
- *C# doesn't know the new method* → glue not regenerated after the build.
- *CI fails at "Check for class reference updates"* → `--doctool` produced a diff you didn't commit.

See also: [How to add a dock](How-To-Add-A-Dock), [How to change the Inspector of a Resource](How-To-Customize-The-Inspector).

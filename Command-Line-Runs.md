# Command-Line Runs

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950)

Run and check the scripts of a game without opening the editor, for example on a build server. Every class with a `class_name` is known, also in a fresh copy without an import. This page uses one class `Enemy` and one small tool script. The details are in [[Class-ProjectSettings]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Write a class and a script that uses it](#1-write-a-class-and-a-script-that-uses-it)<br>
&emsp;3.2\. [2. Run the script](#2-run-the-script)<br>
&emsp;3.3\. [3. Check a script without running it](#3-check-a-script-without-running-it)<br>
&emsp;3.4\. [4. Rename or move a class](#4-rename-or-move-a-class)<br>
&emsp;3.5\. [5. List all classes](#5-list-all-classes)<br>
&emsp;3.6\. [6. Use it on a build server](#6-use-it-on-a-build-server)<br>
&emsp;3.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.8\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Only on the command line. There is nothing to switch on or off.

A fresh copy, without an import:

```text
$ godot --headless --script tools/print_enemy.gd
Health: 10
```

## Data model and files

- `units/enemy.gd`: the class `Enemy`
- `tools/print_enemy.gd`: a script that uses it

A run reads the class names from the scripts and saves nothing. The editor keeps its own list in `.godot/global_script_class_cache.cfg`. You never have to delete or copy that file.

- It is the same for a script, a check, a scene and the whole game, with and without `--headless`.
- It works in a read-only folder, and several runs at once do not disturb each other.
- Classes of addons count too. In a folder without `project.godot`, nothing is searched.

## Use it

### 1. Write a class and a script that uses it

A script for the command line extends `SceneTree`.

**GDScript**
```gdscript
# units/enemy.gd
class_name Enemy
extends RefCounted

var health: int = 10
```
```gdscript
# tools/print_enemy.gd
extends SceneTree

func _init() -> void:
	var enemy: Enemy = Enemy.new()
	print("Health: ", enemy.health)
	quit()
```

**C#**
```csharp
// units/Enemy.cs
using Godot;

[GlobalClass]
public partial class Enemy : RefCounted
{
    public int Health { get; set; } = 10;
}
```
```csharp
// tools/PrintEnemy.cs
using Godot;

public partial class PrintEnemy : SceneTree
{
    public override void _Initialize()
    {
        var enemy = new Enemy();
        GD.Print("Health: ", enemy.Health);
        Quit();
    }
}
```

With `[GlobalClass]`, a GDScript file can use the C# class by its name too. That is where the list of class names counts. C# itself finds its classes when it builds.

A class name can be used only once in a project. If you keep both the GDScript and the C# `Enemy` in one project, leave out `[GlobalClass]` in `units/Enemy.cs`.

**C++ (GDExtension)**
```cpp
// A class of an extension is known when the extension is loaded, without a script.
class Enemy : public RefCounted {
	GDCLASS(Enemy, RefCounted)

	int health = 10;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("get_health"), &Enemy::get_health);
	}

public:
	int get_health() const { return health; }
};
```

### 2. Run the script

```
godot --headless --script tools/print_enemy.gd
```

It prints `Health: 10`. A C# project is built first:

```
godot --headless --build-solutions --quit
godot --headless --script tools/PrintEnemy.cs
```

### 3. Check a script without running it

```
godot --headless --check-only --script tools/print_enemy.gd
```

Exit code 0 means the script is fine, 1 means it has an error. Any GDScript file works here, not only a `SceneTree`. C# files are checked by the build.

### 4. Rename or move a class

Change `class_name Enemy` to `class_name Monster`, forget the tool script, and check it again:

```text
$ godot --headless --check-only --script tools/print_enemy.gd
SCRIPT ERROR: Parse Error: Could not find type "Enemy" in the current scope.
   at: GDScript::reload (res://tools/print_enemy.gd:4)
SCRIPT ERROR: Parse Error: Identifier "Enemy" not declared in the current scope.
   at: GDScript::reload (res://tools/print_enemy.gd:4)
ERROR: Failed to load script "res://tools/print_enemy.gd" with error "Parse error".
$ echo $?
1
```

If you only move `enemy.gd` to another folder, nothing has to be changed. Both scripts pass:

```text
$ godot --headless --check-only --script tools/print_enemy.gd
$ echo $?
0
$ godot --headless --script tools/print_enemy.gd
Health: 10
```

### 5. List all classes

**GDScript**
```gdscript
for entry: Dictionary in ProjectSettings.get_global_class_list():
	print(entry["class"], " is in ", entry["path"])
```

**C#**
```csharp
foreach (Godot.Collections.Dictionary entry in ProjectSettings.GetGlobalClassList())
{
    GD.Print(entry["class"], " is in ", entry["path"]);
}
```

**C++ (GDExtension)**
```cpp
// Needs <godot_cpp/classes/project_settings.hpp> and <godot_cpp/variant/utility_functions.hpp>.
TypedArray<Dictionary> list = ProjectSettings::get_singleton()->get_global_class_list();
for (int i = 0; i < list.size(); i++) {
	Dictionary entry = list[i];
	UtilityFunctions::print(entry["class"], " is in ", entry["path"]);
}
```

### 6. Use it on a build server

Class names need no import. Other things in a fresh copy do:

| The run uses | Run `--import` first? |
|---|---|
| Only scripts and classes | No |
| Images, sounds, 3D models, or scenes with them | Yes |
| `preload("uid://...")` or a main scene given as UID | Yes |
| Classes of a GDExtension | Yes |

A check of all scripts, for example before a merge:

```
for file in $(git ls-files "*.gd"); do
  godot --headless --check-only --script "$file" || failed=1
done
exit ${failed:-0}
```

Scripts that use an autoload fail this check, see the table below. Leave them out.

Every check reads all class names again. With 1000 scripts that is less than 0.1 seconds per file. In a large project, check only the files that changed: `git diff --name-only --diff-filter=d main -- "*.gd"` instead of `git ls-files "*.gd"`.

### When something goes wrong

A typo:

```text
$ godot --headless --check-only --script tools/print_enemy.gd
SCRIPT ERROR: Parse Error: Could not find type "Enemi" in the current scope.
   at: GDScript::reload (res://tools/print_enemy.gd:4)
SCRIPT ERROR: Parse Error: Identifier "Enemi" not declared in the current scope.
   at: GDScript::reload (res://tools/print_enemy.gd:4)
ERROR: Failed to load script "res://tools/print_enemy.gd" with error "Parse error".
$ echo $?
1
```

How many classes were found:

```text
$ godot --verbose --headless --script tools/print_enemy.gd
...
Global classes: 1 in 2 scripts, read in 2 ms.
...
Health: 10
```

A damaged cache file:

```text
$ godot --headless --script tools/print_enemy.gd
ERROR: ConfigFile parse error at res://.godot/global_script_class_cache.cfg:0: Unterminated string.
Health: 10
```

| You see | Reason |
|---|---|
| `Could not find type "Enemi" in the current scope.` | A typo, or the class was renamed or deleted. |
| The same for a class that exists | Its folder has a `.gdignore` file, or a C# class is not built yet. |
| `Class "Enemy" hides a global script class.` | Two files have the same `class_name`. Rename one. |
| `Identifier not found: Game` | `Game` is an autoload. A script started with `--script` is loaded before the autoloads. Start a scene instead. |
| `Preload file "uid://..." does not exist.` | Run `--import` once, see step 6. |
| An error about `global_script_class_cache.cfg` | The file is damaged. The run works, and the next start of the editor repairs it. |
| Exit code 0 although a scene printed errors | A scene runs on without the broken script. With `--script` and `--check-only`, a script that cannot be loaded gives exit code 1. |

### C++ (GDExtension)

godot-cpp already knows `get_global_class_list()`. The list holds only classes of scripts. A class of your extension is in `ClassDB`, and the extension is loaded only after one `--import` of a fresh copy.

## Example

The scripts of steps 1 and 5: [command-line-runs](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/command-line-runs) in the test project.

## Further

- Windows, Linux and macOS, with the editor build. Exported games have a complete list on every platform.
- Reading the names takes longer with more scripts. `--verbose` shows the time.
- A game that you start from the editor uses the list of the editor and starts as fast as before.
- Run tests from the command line: [[Unit-Tests]].
- Issue: [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950)

## Measurements

AMD Ryzen 9 9900X, Windows 11, editor build with C#, scripts of 100 lines. Time added is measured against the engine without the feature.

| What | Expected | Measured |
|---|---|---|
| 5000 scripts, time added (two runs) | at most 1 s | 0.665 and 0.558 s |
| 100 scripts, time added (two runs) | at most 0.05 s | 0.008 and -0.004 s |
| 1000 checks in a row, 1000 scripts (one run) | at most 10 minutes | 6.0 minutes |
| 5000 scripts: editor start (one run) | 5.158 s, as without the feature | 4.481 s |
| 5000 scripts: import (one run) | 5.152 s, as without the feature | 4.388 s |
| 5000 scripts: game started from the editor (one run) | 0.300 s, as without the feature | 0.272 s |

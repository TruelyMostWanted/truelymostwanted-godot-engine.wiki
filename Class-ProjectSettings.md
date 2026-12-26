# ProjectSettings

> [!IMPORTANT]
> **EXTENDED IN:** [0.1.0](Whats-New-0.1.0), [0.2.0](Whats-New-0.2.0), [0.2.1](Whats-New-0.2.1), [0.2.2](Whats-New-0.2.2), [0.3.0](Whats-New-0.3.0), [0.3.1](Whats-New-0.3.1), [0.3.2](Whats-New-0.3.2), [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3) [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5) [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8) [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950) and 38 more [!238](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/238) [!417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417) [!426](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/426) and 33 more [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** Object, see [Godot's page](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)

The settings of a project. This page lists only what this engine adds.

<!-- toc -->
**Contents**

1\. [application/run/specific_errors](#applicationrunspecific_errors)<br>
2\. [Global classes in runs without the editor](#global-classes-in-runs-without-the-editor)<br>
3\. [audio/transitions/default_list](#audiotransitionsdefault_list)<br>
4\. [Guides](#guides)<br>
5\. [Planned Changes](#planned-changes)<br>
&emsp;5.1\. [debug/tests/timeout](#debugteststimeout)<br>
&emsp;5.2\. [Start parameters](#start-parameters)<br>
&emsp;5.3\. [Decisions](#decisions)
<!-- /toc -->

## application/run/specific_errors

`bool` **application/run/specific_errors** = `false`

If `true`, functions of the engine return exact causes of an error, such as `ERR_FILE_DISK_FULL` in place of `ERR_FILE_CANT_WRITE`. It is off in a project that does not have it yet, and on in a project made with this engine. A change counts from the next start. Which function returns what: [@GlobalScope](Class-GlobalScope). Since 0.4.0.

## Global classes in runs without the editor

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#950](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/950)

`Array[Dictionary]` **get_global_class_list()**

Godot's method, with the same entries. New: in a run without the editor, the list holds the classes that the scripts have now, not those of the last import. See [Command-Line-Runs](Command-Line-Runs).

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

| Start | Class names |
|---|---|
| `--script`, `--check-only`, a scene or the whole game from the command line, with or without `--headless` | Read from all scripts before the first one runs |
| From the editor | From the cache file, which the editor keeps fresh |
| Exported game, or a pack with `--main-pack` | From the list inside the pack |
| A folder without `project.godot` | None, no folder is searched |

On invalid input:

- A script with errors in its code still counts, as long as its `class_name` line can be read.
- Two scripts have the same `class_name`: the same one wins as in the editor.
- `.godot/global_script_class_cache.cfg` is damaged: its error is printed, the list is complete.
- The C# project is not built: its classes are those of the last import, as long as the files exist.

More:

- Nothing is saved. A read-only project folder works, and several runs at once do not disturb each other.
- Folders with a `.gdignore` file or a project of their own are left out.
- `icon` is empty for classes that the cache file does not know.
- There is no switch that turns the reading off.
- Names of autoloads in a checked script and `uid://` paths are not part of this. They work as before.
- With `--verbose`, one line says how many classes were found: `Global classes: 214 in 1000 scripts, read in 155 ms.`

**Why is the list not saved?** Two runs could overwrite each other's file, and a build server may not write at all.

**Why not only for `--headless`?** The list is as old with a window as without one.

## audio/transitions/default_list

`String`, default `""`. The [AudioStreamTransitions](Class-AudioStreamTransitions) file that all players and playlists ask for a change of stream, after their own list. Empty: no list. An export contains the file. Guide: [Stream transitions](Stream-Transitions). Since 0.4.0 ([#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)).

## Guides

- [Specific errors](Specific-Errors)
- [Command-Line Runs](Command-Line-Runs)

## Planned Changes


> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

One setting for the time limit of tests, and two start parameters that run them.

**GDScript**
```gdscript
var seconds: float = ProjectSettings.get_setting("debug/tests/timeout")
```

**C#**
```csharp
double seconds = ProjectSettings.GetSetting(name: "debug/tests/timeout").AsDouble();
```

### debug/tests/timeout

`float` **debug/tests/timeout** = `10.0`

Seconds that one test may wait. Then it fails with `Waited longer than 10 seconds.`, and the next one starts.

- `0` means no limit. A negative number counts as `0`.
- Time at a breakpoint does not count.
- It works only while a test waits with `await`. A loop that never ends has to be stopped with **Stop** or by the build server.

### Start parameters

| Parameter | Meaning |
|---|---|
| `--run-tests` | Runs all tests of the project and quits. Autoloads are loaded, the main scene is not. The tests use the real `user://` folder, unless [`--user-dir`](Class-OS#--user-dir) is given. |
| `--test-filter <text>` | Runs only tests whose name contains the text, or whose place, written as `res://player.gd::_test_armor`. Upper and lower case do not matter. May be given several times: one match is enough. |

```
godot --headless --path my_game --run-tests
godot --headless --path my_game --run-tests --test-filter player.gd
godot --headless --path my_game --run-tests --test-filter player.gd::_test_armor
```

| Exit code | Meaning |
|---|---|
| 0 | At least one test ran, and all passed. |
| 1 | A test failed, a script with tests cannot be loaded, no test was found, or the run ended early. |

On invalid input:

- `--test-filter` without a text, or without `--run-tests`: an error, exit code 1.
- A filter without a match: `No test matches "plaier.gd".`, exit code 1.
- Together with `--script`, `--main-loop` or a scene: an error, exit code 1.
- In a release export, both parameters are unknown and the game starts as usual.

### Decisions

**Why not `--test`?** It runs the C++ tests of the engine itself and belongs to Godot.

**Why is an empty run a failure?** A typo in the filter would otherwise look like success for months.

**Why are the start parameters on this page?** They and the setting control the same thing: how tests run.

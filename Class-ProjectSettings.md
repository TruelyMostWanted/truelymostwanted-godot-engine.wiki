# ProjectSettings

> [!IMPORTANT]
> **EXTENDED IN:** [0.1.0](Whats-New-0.1.0), [0.2.0](Whats-New-0.2.0), [0.2.1](Whats-New-0.2.1), [0.2.2](Whats-New-0.2.2), [0.3.0](Whats-New-0.3.0), [0.3.1](Whats-New-0.3.1), [0.3.2](Whats-New-0.3.2), [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#3](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3) [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5) [#8](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/8) and 38 more [!238](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/238) [!417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417) [!426](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/426) and 33 more

**Inherits:** Object, see [Godot's page](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)

The settings of a project. This page lists only what this engine adds for unit tests.

<!-- toc -->
**Contents**

1\. [Planned changes](#planned-changes)<br>
&emsp;1.1\. [debug/tests/timeout](#debugteststimeout)<br>
&emsp;1.2\. [Start parameters](#start-parameters)<br>
&emsp;1.3\. [Decisions](#decisions)
<!-- /toc -->

## Planned changes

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

Seconds that one test may wait. After that it fails with `Waited longer than 10 seconds.`, and the next test starts.

- `0` means no limit. A negative number counts as `0`.
- Time at a breakpoint does not count.
- It works only while a test waits with `await`. A loop that never ends has to be stopped with **Stop** or by the build server.

### Start parameters

| Parameter | Meaning |
|---|---|
| `--run-tests` | Runs all tests of the project and quits. Autoloads are loaded, the main scene is not. |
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

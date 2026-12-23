# Application Parameters

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)

Start your game with parameters, such as a level or a player name, and read them in a script. Related: [[Class-ApplicationParameterServer]], [[Class-ApplicationParameter]], [[Command-Line-Runs]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Read your own parameters](#1-read-your-own-parameters)<br>
&emsp;3.2\. [2. Ask for a parameter of the engine](#2-ask-for-a-parameter-of-the-engine)<br>
&emsp;3.3\. [3. Open files that were dropped on the game](#3-open-files-that-were-dropped-on-the-game)<br>
&emsp;3.4\. [4. Write the start line into a bug report](#4-write-the-start-line-into-a-bug-report)<br>
&emsp;3.5\. [5. Start the game again](#5-start-the-game-again)<br>
&emsp;3.6\. [6. Set the parameters in the editor](#6-set-the-parameters-in-the-editor)<br>
&emsp;3.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.8\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

In the editor, under Debug, "Customize Run Instances...". The lower part shows what the chosen game will get:

![Run Instances with the parameters of the second game](images/Application-Parameters/final-run-instances.png)

In a script:

![Drawing of a script that reads the parameters, with the console lines of two real runs: the values, and the warning for a level that is not a number](images/Application-Parameters/final-script.png)

## Data model and files

Nothing is saved. The parameters belong to one start of the game. This page uses one start all the way through:

```
godot --path dungeon --max-fps 30 -- --level=2 --name "Red Fox" --hardcore
```

- Before `--` stand the parameters of the engine.
- After `--` stand your own. The engine never touches them.

## Use it

### 1. Read your own parameters

Give a default, and you get a value of the same type:

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var level: int = ApplicationParameterServer.get_value("level", 1)
	var player: String = ApplicationParameterServer.get_value("name", "Player")
	var hardcore: bool = ApplicationParameterServer.get_value("hardcore", false)
	print("%s starts in level %d, hardcore: %s" % [player, level, hardcore])
```

**C#**
```csharp
using Godot;

public partial class StartLevel : Node
{
    public override void _Ready()
    {
        int level = (int)ApplicationParameterServer.GetValue(name: "level", defaultValue: 1);
        string player = (string)ApplicationParameterServer.GetValue(name: "name", defaultValue: "Player");
        bool hardcore = (bool)ApplicationParameterServer.GetValue(name: "hardcore", defaultValue: false);
        GD.Print($"{player} starts in level {level}, hardcore: {hardcore}");
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class StartLevel : public Node {
	GDCLASS(StartLevel, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Variant parameters = Engine::get_singleton()->call("get_singleton", "ApplicationParameterServer");
		int64_t level = parameters.call("get_value", "level", 1);
		String player = parameters.call("get_value", "name", "Player");
		bool hardcore = parameters.call("get_value", "hardcore", false);
		UtilityFunctions::print(player, " starts in level ", level, ", hardcore: ", hardcore);
	}
};
```

```
Red Fox starts in level 2, hardcore: true
```

`--level=2` and `--level 2` are the same. Without the parameters, the player starts in level 1. If one is given twice, the last value counts. `--name=` gives an empty text, not the default.

### 2. Ask for a parameter of the engine

The engine keeps `--headless` for itself, but you can still ask for it:

**GDScript**
```gdscript
if ApplicationParameterServer.has_parameter("headless"):
	start_server()
```

**C#**
```csharp
if (ApplicationParameterServer.HasParameter(name: "headless"))
    StartServer();
```

**C++ (GDExtension)**
```cpp
Variant parameters = Engine::get_singleton()->call("get_singleton", "ApplicationParameterServer");
if (parameters.call("has_parameter", "headless")) {
	start_server();
}
```

The short name counts too: `-v` is found as `verbose`.

### 3. Open files that were dropped on the game

A file has no name. Ask with an empty one:

**GDScript**
```gdscript
for path: String in ApplicationParameterServer.get_values("", ApplicationParameter.KIND_GAME):
	print("Open ", path)
```

**C#**
```csharp
foreach (string path in ApplicationParameterServer.GetValues(name: "", kinds: ApplicationParameter.ParameterKind.Game))
{
    GD.Print($"Open {path}");
}
```

**C++ (GDExtension)**
```cpp
Variant parameters = Engine::get_singleton()->call("get_singleton", "ApplicationParameterServer");
PackedStringArray paths = parameters.call("get_values", "", 1); // 1 is KIND_GAME.
for (const String &path : paths) {
	UtilityFunctions::print("Open ", path);
}
```

### 4. Write the start line into a bug report

**GDScript**
```gdscript
var kinds := ApplicationParameter.KIND_GAME | ApplicationParameter.KIND_ENGINE
print(ApplicationParameterServer.to_command_line(kinds, ["name"]))
```

**C#**
```csharp
GD.Print(ApplicationParameterServer.ToCommandLine(hiddenNames: new string[] { "name" }));
```

**C++ (GDExtension)**
```cpp
Variant parameters = Engine::get_singleton()->call("get_singleton", "ApplicationParameterServer");
PackedStringArray hidden = { "name" };
String line = parameters.call("to_command_line", 3, hidden); // 3 is KIND_GAME | KIND_ENGINE.
UtilityFunctions::print(line);
```

```
--path /home/me/dungeon --max-fps 30 -- --level=2 --name *** --hardcore
```

The player name is hidden. Do the same with everything private. A password does not belong into a parameter at all, because other programs can read it. Use an environment variable and `OS.get_environment()`.

### 5. Start the game again

Some changes need a new start. The game comes back with the same parameters:

**GDScript**
```gdscript
OS.set_restart_on_exit(true, ApplicationParameterServer.to_arguments())
get_tree().quit()
```

**C#**
```csharp
OS.SetRestartOnExit(restart: true, arguments: ApplicationParameterServer.ToArguments());
GetTree().Quit();
```

**C++ (GDExtension)**
```cpp
// Also needs <godot_cpp/classes/os.hpp> and <godot_cpp/classes/scene_tree.hpp>.
Variant parameters = Engine::get_singleton()->call("get_singleton", "ApplicationParameterServer");
PackedStringArray arguments = parameters.call("to_arguments");
OS::get_singleton()->set_restart_on_exit(true, arguments);
get_tree()->quit();
```

Try it in an exported game. A game started from the editor does not restart itself.

### 6. Set the parameters in the editor

1. Open Debug, "Customize Run Instances...".
2. Write `--level=2` into "Main Run Args".
3. For two players, turn on "Enable Multiple Instances" and write `--name "Red Fox" --max-fps 30` into "Launch Arguments" of the second row.
4. Click the second row. The lower part shows what this game will get, and the full line below it.
5. Press Play. The script of step 1 finds the same values.

You do not need `--` here, as long as the engine has no parameter with the same name. With `--`, you are always safe. What you typed in an older project stays as it is.

A program in front of `%command%` starts the game for you. **Stop** in the editor then ends only that program, and the game may keep running.

The lower part also shows mistakes:

![The lower part without parameters, with a typo, with a missing quote and with a program in front](images/Application-Parameters/final-run-instances-states.png)

### When something goes wrong

| What you see | Why |
|---|---|
| `--max-fps=30` does nothing | The engine wants a space. In the table it says "Game". |
| The value of a switch is a file | The next word counts as the value. Put the file first. |
| The wrong scene starts | The engine took a scene file that stands before `--`. |
| The game starts at level 1 and prints a warning | The text is not a number. |

### C++ (GDExtension)

godot-cpp knows the classes of this engine only after you create its bindings again from our `extension_api.json`. Until then, get the server by its name and use `call()`, as above. Keep it in a `Variant`: with an `Object *` from `get_singleton()`, the game crashes when it quits. The kinds are numbers: 1 game, 2 engine, 4 editor, 7 all.

## Example

In GDScript and C#: [`minimal-test-projects/application-parameters`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/application-parameters)

The game from step 1, with one start per row of "Run Instances".

## Further

- The parameters are ready for the first script and for extensions, also without a window and in an export.
- Windows, Linux, macOS: all parameters. Files opened with a macOS app come last.
- Web: set them in `args` of the [engine configuration](https://docs.godotengine.org/en/stable/tutorials/platform/web/html5_shell_classref.html). A page cannot start the game again.
- Android: in the export preset under "Command Line", "Extra Args". A few, such as `--background_color`, are used before the engine starts and are missing.
- iOS: in the list `godot_cmdline` of the Info.plist.
- `OS.get_cmdline_args()` and `OS.get_cmdline_user_args()` work as before.
- Issue: [#1551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1551)

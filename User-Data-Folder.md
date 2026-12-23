# User Data Folder

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949)

Start your game with its own `user://` folder, so a test never touches your real save game. The exact rules are in [[Class-OS]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Write a save game](#1-write-a-save-game)<br>
&emsp;3.2\. [2. Start it in its own folder](#2-start-it-in-its-own-folder)<br>
&emsp;3.3\. [3. Use a new folder for every run](#3-use-a-new-folder-for-every-run)<br>
&emsp;3.4\. [4. Give two players one folder each](#4-give-two-players-one-folder-each)<br>
&emsp;3.5\. [5. Open the editor with its own folder](#5-open-the-editor-with-its-own-folder)<br>
&emsp;3.6\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.7\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

On the command line:

![Sketch of the command line with a run in its own folder, and of every error](images/User-Data-Folder/command-line.png)

In the editor, in the window "Run Instances":

![Sketch of the Run Instances window with one folder per player](images/User-Data-Folder/run-instances.png)

The window "Run Instances" with one folder per player:

![Window Run Instances with two instances, each with its own --user-dir](images/User-Data-Folder/shot-run-instances.png)

## Data model and files

The parameter itself is not saved. The chosen folder looks like your normal one:

```
/tmp/run_1
  save.txt
  logs/godot.log
  shader_cache/
```

## Use it

### 1. Write a save game

This script counts how often the game was started:

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var count := 0
	if FileAccess.file_exists("user://save.txt"):
		count = int(FileAccess.get_file_as_string("user://save.txt"))
	count += 1
	var file := FileAccess.open("user://save.txt", FileAccess.WRITE)
	file.store_string(str(count))
	print("Start number %d in %s" % [count, OS.get_user_data_dir()])
```

**C#**
```csharp
using Godot;

public partial class StartCounter : Node
{
    public override void _Ready()
    {
        int count = 0;
        if (FileAccess.FileExists(path: "user://save.txt"))
            count = FileAccess.GetFileAsString(path: "user://save.txt").ToInt();
        count++;
        using FileAccess file = FileAccess.Open(path: "user://save.txt", flags: FileAccess.ModeFlags.Write);
        file.StoreString(@string: count.ToString());
        GD.Print($"Start number {count} in {OS.GetUserDataDir()}");
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/file_access.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/classes/os.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class StartCounter : public Node {
	GDCLASS(StartCounter, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		int64_t count = 0;
		if (FileAccess::file_exists("user://save.txt")) {
			count = FileAccess::get_file_as_string("user://save.txt").to_int();
		}
		count++;
		Ref<FileAccess> file = FileAccess::open("user://save.txt", FileAccess::WRITE);
		file->store_string(String::num_int64(count));
		UtilityFunctions::print("Start number ", count, " in ", OS::get_singleton()->get_user_data_dir());
	}
};
```

### 2. Start it in its own folder

```
godot --path my_game --user-dir /tmp/run_1
```

```
user:// folder: /tmp/run_1
Start number 1 in /tmp/run_1
```

- The folder is created. Start the same line again, and the number is 2: nothing is deleted.
- Your normal folder stays as it is.
- The parameter wins over a custom folder in the project settings.
- It works in the same way with `--headless`, `--script`, and `--run-tests` of [[Unit-Tests]].

A relative path starts in the project folder. Use `.godot/` for it, because the editor does not import files from there:

```
godot --path my_game --user-dir .godot/test_user
```

### 3. Use a new folder for every run

On a build server, each run should start empty. Let the shell make the folder.

**Linux and macOS**
```bash
dir=$(mktemp -d)
godot --headless --path my_game --run-tests --user-dir "$dir"
```

**Windows (PowerShell)**
```powershell
$dir = Join-Path $env:TEMP "run_$(Get-Random)"
godot --headless --path my_game --run-tests --user-dir $dir
```

If the folder cannot be used, the game does not start and the exit code is 1, so the build fails.

### 4. Give two players one folder each

1. Open the menu Debug, then "Customize Run Instances...".
2. Turn on "Enable Multiple Instances" and set the number to 2.
3. Write `--user-dir .godot/player_1` into "Launch Arguments" of the first row, and `--user-dir .godot/player_2` into the second.
4. Press Play. The Output panel names both folders. If one cannot be used, the editor says so and starts no game.

### 5. Open the editor with its own folder

```
godot --editor --path my_game --user-dir .godot/test_user
```

- Every game you start from this editor uses the folder, also the tests of the Tests tab. In an editor without the parameter, that tab uses `.godot/test_user` by itself.
- A folder in "Run Instances" still wins for its row.
- The settings of the editor stay the same. Reloading the project keeps the folder, going back to the project list does not.

### When something goes wrong

| What you see | Why |
|---|---|
| "it is a file", "it cannot be created" or "no write access" | The path in the message is the full one. Often the relative path starts elsewhere than you thought. |
| "not available in a release export" | Use a debug export, for tests and also for several servers on one PC. |
| "needs a project" | The project was not found. Add or check `--path`. |
| Pictures of the test appear in the FileSystem dock | The folder lies inside the project. Use `.godot/` or a folder elsewhere. |
| The first start takes longer | The shader cache of a new folder is empty. |

### C++ (GDExtension)

The C++ example uses only methods that Godot already has, so godot-cpp knows them all. Register `StartCounter` in your extension like any other class.

## Example

In GDScript and C#: [`minimal-test-projects/user-data-folder`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/user-data-folder)

The start counter from above, with one line for a normal start and one for a start in its own folder.

## Further

- A game that starts itself again with `OS.set_restart_on_exit()` or `OS.create_instance()` keeps its folder.
- Windows, Linux, macOS: any folder with write access. An exported macOS app needs an absolute path.
- Web: a relative path starts in `/userfs`, which the browser keeps. Files in other folders are gone when the page is closed. Set the parameter in `args` of the [engine configuration](https://docs.godotengine.org/en/stable/tutorials/platform/web/html5_shell_classref.html).
- Android and iOS: a relative path starts in the storage of the app. On Android, set it in the export preset under "Command Line", "Extra Args".
- Issue: [#949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/949)

# Unit-Tests

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

A unit test is a small function that checks one rule of your game. You mark it with `@test` in GDScript or `[Test]` in C#, and the **Tests** tab of the debugger runs it. This page tests the armor, the shield and the bag of a player. Every rule is explained in [[Class-GDScript-Annotations]], [[Class-TestAttribute]] and [[Class-ProjectSettings]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Write your first test](#1-write-your-first-test)<br>
&emsp;3.2\. [2. Run the tests](#2-run-the-tests)<br>
&emsp;3.3\. [3. Say why a test failed](#3-say-why-a-test-failed)<br>
&emsp;3.4\. [4. Return an Error](#4-return-an-error)<br>
&emsp;3.5\. [5. Wait for something](#5-wait-for-something)<br>
&emsp;3.6\. [6. Test a whole scene](#6-test-a-whole-scene)<br>
&emsp;3.7\. [7. Test wrong input](#7-test-wrong-input)<br>
&emsp;3.8\. [8. Run the tests on a build server](#8-run-the-tests-on-a-build-server)<br>
&emsp;3.9\. [9. Run the tests on a phone or on the web](#9-run-the-tests-on-a-phone-or-on-the-web)<br>
&emsp;3.10\. [C++ (GDExtension)](#c-gdextension)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the editor, open **Debugger > Tests** at the bottom. The list is there before anything runs. After a run, a failed test shows why and in which line.

![Sketch of the Tests tab: three scripts with six tests, one of them failed with its message and line](images/Unit-Tests/tests-tab.png)

<!-- chapter 3: screenshot images/Unit-Tests/tests-tab-real.png -->

## Data model and files

There is no extra file. A test is a function in one of your scripts:

| Place | Good for |
|---|---|
| In the script it tests, such as `player.gd` | Small rules. The test also reaches private functions. |
| In a script of its own, such as `tests/inventory_test.gd` | Longer tests, several classes together. |

Results are not saved. The time limit is in `project.godot` if you change it:

```ini
[debug]
tests/timeout=30.0
```

## Use it

### 1. Write your first test

Armor of 50 should halve the damage.

**GDScript**
```gdscript
# player.gd
class_name Player
extends CharacterBody2D

var health := 100
var armor := 0

func take_damage(amount: int) -> void:
	health -= roundi(amount * (1.0 - armor / 100.0))

@test("Armor halves the damage")
func _test_armor() -> bool:
	armor = 50
	take_damage(40)
	return health == 80
```

**C#**
```csharp
// Player.cs
using Godot;

public partial class Player : CharacterBody2D
{
    private int _health = 100;
    private int _armor;

    public void TakeDamage(int amount)
    {
        _health -= Mathf.RoundToInt(s: amount * (1.0 - _armor / 100.0));
    }

    [Test(name: "Armor halves the damage")]
    private bool TestArmor()
    {
        _armor = 50;
        TakeDamage(amount: 40);
        return _health == 80;
    }
}
```

- `true` means passed. The return type has to be written.
- Every test gets a new `Player`, so the health starts at 100 again.
- Without a name, the list shows the function name.

If the return type is wrong, the script editor or the C# build tells you:

![Sketch: a test in GDScript and in C#, and the error for a wrong return type](images/Unit-Tests/tests-in-scripts.png)

### 2. Run the tests

Open **Debugger > Tests** and click **Run All**. The C# code is built first. The tests run beside the editor, without a window and without your main scene.

| I want to | So |
|---|---|
| run one test or one script | right click on it, **Run** |
| run only what failed | **Run Failed** |
| see only some tests | type into **Filter Tests**, then **Run All** runs only these |
| jump to a test or its error | double click |
| end a test that hangs | **Stop** |

If you save a script, its results are cleared. A green test always belongs to the code you see.

### 3. Say why a test failed

`Returned false.` does not tell much. `assert()` in GDScript and an exception in C# add a text:

**GDScript**
```gdscript
# tests/inventory_test.gd
extends RefCounted

@test("A full bag takes no more items")
func _full_bag() -> bool:
	var bag := Inventory.new()
	bag.fill("apple", 21)
	assert(bag.size() == 20, "The bag has %d items, not 20." % bag.size())
	return true
```

**C#**
```csharp
// tests/InventoryTest.cs
using System;
using Godot;

public partial class InventoryTest : RefCounted
{
    [Test(name: "A full bag takes no more items")]
    private bool FullBag()
    {
        Inventory bag = new Inventory();
        bag.Fill(item: "apple", count: 21);
        if (bag.Size != 20)
        {
            throw new Exception(message: $"The bag has {bag.Size} items, not 20.");
        }
        return true;
    }
}
```

The run does not stop at a failed `assert()`. The test is red, and the next one starts.

### 4. Return an Error

Many functions return an `Error` already. Hand it on, and the list shows its name, such as `Returned ERR_FILE_CANT_OPEN.`

**GDScript**
```gdscript
@test("The bag can be saved")
func _save() -> Error:
	var bag := Inventory.new()
	var error := bag.save("user://test_bag.json")
	DirAccess.remove_absolute("user://test_bag.json")
	return error
```

**C#**
```csharp
[Test(name: "The bag can be saved")]
private Error Save()
{
    Inventory bag = new Inventory();
    Error error = bag.Save(path: "user://test_bag.json");
    DirAccess.RemoveAbsolute(path: "user://test_bag.json");
    return error;
}
```

Where the file goes depends on the start:

- **Tests tab:** `user://` is the folder `.godot/test_user` of your project. Your save games stay as they are.
- **Command line:** `user://` is the real folder, unless you add `--user-dir`. See [[User-Data-Folder]].

Give test files their own names and remove them. Then a test does no harm on the command line either, and finds no old file in the next run.

### 5. Wait for something

The shield comes back after 5 frames. Use `await`, and `Task<bool>` in C#:

**GDScript**
```gdscript
# player.gd
var has_shield := true

func break_shield() -> void:
	has_shield = false
	for i in 5:
		await get_tree().process_frame
	has_shield = true

@test("Shield is back after 5 frames")
func _test_shield() -> bool:
	await break_shield()
	return has_shield
```

**C#**
```csharp
// Player.cs, also needs: using System.Threading.Tasks;
private bool _hasShield = true;

public async Task BreakShield()
{
    _hasShield = false;
    for (int i = 0; i < 5; i++)
    {
        await ToSignal(source: GetTree(), signal: SceneTree.SignalName.ProcessFrame);
    }
    _hasShield = true;
}

[Test(name: "Shield is back after 5 frames")]
private async Task<bool> TestShield()
{
    await BreakShield();
    return _hasShield;
}
```

If the signal never comes, the test fails after 10 seconds. Change that in **Project Settings > Debug > Tests > Timeout**.

### 6. Test a whole scene

A test gets only the script, not the nodes of its scene. If `_ready()` needs child nodes, make the test `static` and load the scene:

**GDScript**
```gdscript
# door.gd
@test("The gold key opens the door")
static func _test_key() -> bool:
	var scene: PackedScene = load("res://door.tscn")
	var door: Door = scene.instantiate()
	var tree := Engine.get_main_loop() as SceneTree
	tree.root.add_child(door)
	door.use_key("gold_key")
	var is_open := door.is_open
	door.free()
	return is_open
```

**C#**
```csharp
// Door.cs
[Test(name: "The gold key opens the door")]
private static bool TestKey()
{
    PackedScene scene = GD.Load<PackedScene>(path: "res://door.tscn");
    Door door = scene.Instantiate<Door>();
    SceneTree tree = (SceneTree)Engine.GetMainLoop();
    tree.Root.AddChild(node: door);
    door.UseKey(key: "gold_key");
    bool isOpen = door.IsOpen;
    door.Free();
    return isOpen;
}
```

Autoloads are there, as in the game. Reset what a test changes in them.

### 7. Test wrong input

A test may cause an error message on purpose. `push_error()` is shown below the test, but does not fail it:

**GDScript**
```gdscript
@test("A wrong slot is refused")
func _wrong_slot() -> bool:
	return Inventory.new().take(99) == null
```

**C#**
```csharp
[Test(name: "A wrong slot is refused")]
private bool WrongSlot()
{
    return new Inventory().Take(slot: 99) == null;
}
```

### 8. Run the tests on a build server

The same tests run from the command line:

![Sketch of the command line: a run with one failure and exit code 1, and a filter without a match](images/Unit-Tests/tests-command-line.png)

```
godot --headless --path my_game --import
godot --headless --path my_game --build-solutions --quit
godot --headless --path my_game --run-tests
```

- The first line imports the files of a fresh copy. The second is only for C#.
- Exit code 0 means: at least one test ran, and all passed. Everything else is 1.
- `--test-filter player.gd` runs only a part.
- The tests use the real `user://` folder. Add `--user-dir .godot/test_user` to keep it as it is.
- Leave out `--headless` if a test needs real pictures.

### 9. Run the tests on a phone or on the web

Make a **debug** export and give it `--run-tests`. The result is in the log.

| Platform | Where the parameter goes |
|---|---|
| Windows, Linux, macOS | behind the name of the program |
| Android | export preset, **Command Line > Extra Args** |
| Web | `args` in the settings of the HTML page |

A release export does not know the parameter. To leave the test scripts out of it, write `tests/*` into the exclude filter of the export preset.

### C++ (GDExtension)

C++ has no mark for tests. Test an extension from a script: `@test` and `[Test]` can call every class it registers.

### When something goes wrong

| You see | Reason |
|---|---|
| My test is not in the list | The mark is missing, or the C# project is not built yet. |
| `The script has errors, its tests cannot run.` | Open the script and fix the error. |
| `Cannot create an object of this script` | `_init()` needs values. Make the test `static`. |
| `The run ended during this test.` | The game crashed, called `quit()`, or you clicked Stop on a loop. |
| C# does not know which `Test` you mean | The file also uses NUnit. See [TestAttribute](Class-TestAttribute#decisions). |

## Example

One player, two languages, every step of this page. <!-- chapter 3: link to the folder in the test project -->

## Further

- All platforms with a debug export. The tab belongs to the editor.
- Tests run one after the other, never at the same time.
- On the web, a loop that never ends freezes the page.
- Other ways: the addons [GUT](https://github.com/bitwes/Gut) and [gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) have check functions and fake objects.
- Issue: [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

## Measurements

<!-- chapter 3: 1000 empty tests in one script, baseline first -->

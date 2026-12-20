# GDScript-Annotations

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

**Inherits:** none, annotations are part of the language, see [Godot's page](https://docs.godotengine.org/en/stable/classes/class_@gdscript.html)

The annotation that this engine adds to GDScript: `@test`.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Decisions](#decisions)<br>
&emsp;3.1\. [`bool` or `Error`?](#bool-or-error)<br>
&emsp;3.2\. [Why must the return type be written?](#why-must-the-return-type-be-written)<br>
&emsp;3.3\. [Must the function name start with `test`?](#must-the-function-name-start-with-test)<br>
&emsp;3.4\. [Why does a script error win over the return value?](#why-does-a-script-error-win-over-the-return-value)<br>
4\. [Annotations](#annotations)<br>
5\. [Annotation Descriptions](#annotation-descriptions)<br>
&emsp;5.1\. [@test](#test)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** marks a GDScript function as a unit test and gives it a name.
- **Does not:** run the test. The Tests tab and the [start parameters](Class-ProjectSettings#start-parameters) do that.
- **Used by:** your scripts, the Tests tab of the debugger.
- **Data model:** #924, `TestInfo`

## Description

Write `@test` above a function and it appears in the **Tests** tab of the debugger. The function returns `bool` or `Error`. It may stand in the script it tests, or in a script of its own.

In the normal game, `@test` does nothing: the function is there, but nobody calls it.

## Decisions

### `bool` or `Error`?

Both. `bool` for a check, `Error` for code that already returns one.

```gdscript
@test("The bag is saved")
func _test_save() -> Error:
	return Inventory.new().save("user://test_bag.json")
```

### Why must the return type be written?

A forgotten `return` would give `null`. With the type, the script editor finds that mistake.

### Must the function name start with `test`?

No, the mark is enough.

```gdscript
@test
func _armor_halves_damage() -> bool:
	return true
```

### Why does a script error win over the return value?

After a script error, Godot returns the empty value of the type. For `Error` that is `OK`, so the test would pass.

## Annotations

| Signature | Description |
|---|---|
| @test(name: `String` = `""`) | Marks the next function as a test. An empty `name` shows the function name. Invalid use is an error in the script editor. |

## Annotation Descriptions

### @test

```gdscript
@test(name: String = "")
```

**When it passes**

| The function | Result |
|---|---|
| returns `true` or `OK` | passed |
| returns `false` | failed: `Returned false.` |
| returns another `Error` | failed, with its name: `Returned ERR_FILE_NOT_FOUND.` |
| has a script error or a failed `assert()`, also in a function it calls | failed, whatever it returns |
| waits longer than [debug/tests/timeout](Class-ProjectSettings#debugteststimeout) | failed, the next test starts |
| calls `push_error()` or `push_warning()` | the return value decides, the message is shown below the test |

**The object**

- Every test gets a new object of the script. It is gone after the test.
- A node is added to the scene tree first, so `_ready()` has run and `get_tree()` works. It is alone: child nodes of its scene are not there.
- A `static` function gets no object. Use it if `_init()` needs values, if the class is abstract, or to load the scene yourself.
- If no object can be created, the test fails and says why.

**Invalid use**

| Wrong | Error in the script editor |
|---|---|
| no return type, or another one | `A function with "@test" must return "bool" or "Error".` |
| parameters | `A function with "@test" cannot have parameters.` |
| inside an inner class | `"@test" works only in the main class of a script.` |
| above `_init()`, or on an abstract function | `"@test" cannot be used on this function.` |
| twice on one function | `"@test" can be used only once per function.` |

**Good to know**

- `await` works: the test is over when the function is done.
- Tests of a script run in the order of the file, scripts in the order of their path.
- Tests of a base script run only for the base script, not again for each child.
- Autoloads and `static` variables are shared. Reset what a test changes.

## Example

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
// Player.cs: the same with [Test], see Class-TestAttribute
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

## Guides

- [Unit Tests](Unit-Tests)

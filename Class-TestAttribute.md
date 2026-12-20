# TestAttribute

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#924](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/924)

**Inherits:** [Attribute](https://learn.microsoft.com/en-us/dotnet/api/system.attribute)

Marks a C# method as a unit test. Written as `[Test]`.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Constructors](#constructors)<br>
5\. [Properties](#properties)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [Name](#name)<br>
7\. [Decisions](#decisions)<br>
&emsp;7.1\. [Why is it called `[Test]` if NUnit has the same name?](#why-is-it-called-test-if-nunit-has-the-same-name)<br>
&emsp;7.2\. [May a test class have a constructor with parameters?](#may-a-test-class-have-a-constructor-with-parameters)
<!-- /toc -->

## Responsibility

- **Does:** marks a C# method as a unit test and gives it a name.
- **Does not:** run the test. The Tests tab and the [start parameters](Class-ProjectSettings#start-parameters) do that.
- **Used by:** your C# scripts, the Tests tab of the debugger.
- **Data model:** #924, `TestInfo`

## Description

`[Test]` is the C# side of [@test](Class-GDScript-Annotations). Both appear in the same list. The method returns `bool`, `Error`, `Task<bool>` or `Task<Error>` and may be private.

The class has to be a Godot script: `partial`, with a Godot class as its base and the same name as its file. Only C# has this class. The list shows the state of the last build.

**GDScript**
```gdscript
# GDScript uses the annotation instead.
@test("Healing stops at 100")
func _test_healing() -> bool:
	var health := mini(90 + 40, 100)
	return health == 100
```

**C#**
```csharp
// Armor.cs
using Godot;

public partial class Armor : RefCounted
{
    public enum DamageType
    {
        Sword,
        Fire,
    }

    public int Value { get; set; }

    public int Reduce(int damage, DamageType type)
    {
        if (type == DamageType.Fire)
        {
            return damage;
        }
        return damage * (100 - Value) / 100;
    }

    [Test(name: "Fire ignores armor")]
    private bool TestFire()
    {
        Value = 50;
        return Reduce(damage: 40, type: DamageType.Fire) == 40;
    }
}
```

## Tutorials

- [Unit Tests](Unit-Tests)

## Constructors

| Signature | Description |
|---|---|
| TestAttribute(name: `string` = `""`) | Marks the method as a test. An empty `name` or `null` shows the method name. Invalid use on a method is an error of the build, see [Name](#name). |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `string` | [Name](#name) = `""` |

## Property Descriptions

### Name
`string` **Name** = `""`
- `string Name { get; }`

The text in the Tests tab. Two tests may have the same name.

The result follows the same rules as [@test](Class-GDScript-Annotations#test). An exception fails the test and shows its message and line. A `Task` is awaited up to the time limit.

Invalid use stops the build:

| Wrong | Error |
|---|---|
| another return type, also `async void` | `A method with [Test] must return bool, Error, Task<bool> or Task<Error>.` |
| parameters, or a generic method | `A method with [Test] cannot have parameters.` |
| a class that is no Godot script, or a nested class | `[Test] works only in a Godot script class.` |

## Decisions

### Why is it called `[Test]` if NUnit has the same name?

It is short and known. In a file that uses both, C# asks which one you mean. One line answers it:

```csharp
using Godot;
using NUnit.Framework;
using Test = Godot.TestAttribute;
```

### May a test class have a constructor with parameters?

Yes, if its tests are `static`. Then no object is needed.

```csharp
[Test(name: "Empty armor changes nothing")]
private static bool TestEmpty()
{
    Armor armor = new Armor();
    return armor.Reduce(damage: 40, type: DamageType.Sword) == 40;
}
```

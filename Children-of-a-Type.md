# Children of a Type

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/239) [!240](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/240)

Find all nodes of a type below a node: all enemies of a level, all buttons of a menu, everything that can take damage. GDScript does it with `find_children()`; C# gets typed `GetChildren<T>()` and `FindChildren<T>()` that also work with plain C# classes and interfaces.

<!-- toc -->
**Contents**

1\. [The problem](#the-problem)<br>
2\. [Example: all enemies of a level](#example-all-enemies-of-a-level)<br>
3\. [Further](#further)
<!-- /toc -->

## The problem

`Node.find_children(pattern, type, recursive, owned)` already matches a class and everything that inherits from it, native classes and global script classes (`class_name`, C# `[GlobalClass]`). Two things trip people up:

- `owned` is `true` by default: nodes without an owner are skipped, and that includes the nodes of instanced scenes. Pass `false` to search everything.
- In C#, the type is a string. A C# class without `[GlobalClass]` or an interface can't be found that way, and the result is `Array<Node>`.

This engine adds two generic C# methods to `Node` for that.

| Method | Returns |
|---|---|
| `GetChildren<T>(includeInternal = false)` | the direct children that are `T` |
| `FindChildren<T>(recursive = true, owned = false, includeInternal = false)` | all descendants that are `T`, in tree order (each child before its own children) |

## Example: all enemies of a level

**GDScript**
```gdscript
# All enemies below the level, also in instanced scenes (owned = false).
var enemies := $Level.find_children("*", "Enemy", true, false)
for enemy in enemies:
	enemy.alert()
```

**C#**
```csharp
foreach (Enemy enemy in GetNode("Level").FindChildren<Enemy>())
{
    enemy.Alert();
}

// Interfaces work too, also for classes without [GlobalClass]:
foreach (IDamageable target in GetNode("Level").FindChildren<IDamageable>())
{
    target.TakeDamage(10);
}

// Only the direct children:
List<Button> buttons = GetNode("Menu").GetChildren<Button>();
```

**C++ (GDExtension)**
```cpp
TypedArray<Node> enemies = get_node<Node>("Level")->find_children("*", "Enemy", true, false);
for (int i = 0; i < enemies.size(); i++) {
    Object::cast_to<Enemy>(enemies[i])->alert();
}
```

![Editor Output panel: 6 nodes below Level, 0 enemies with owned true, 4 enemies with owned false: Grunt, Archer, Squad/Scout, Squad/Brute](images/Children-of-a-Type/output-find-children.png)

## Further

- `find_children()` in GDScript takes a class name, not an interface. GDScript has no interfaces; use a common base class or a group (`get_tree().get_nodes_in_group()`).
- `find_children()` also returns internal children; `FindChildren<T>()` skips them unless `includeInternal` is `true`.
- The C# methods walk the tree in C#; for very large trees and frequent calls, keep the result instead of searching every frame.

- Issue: [#239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/239)
- Test project: [`children-of-a-type`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/children-of-a-type)
- Class: [Node](Class-Node) (C# additions)


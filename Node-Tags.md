# Node Tags

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

A node can carry up to 64 named tags, such as enemy, flying or boss. One check asks for several tags at once, and you pick them in the inspector. This page builds a fire tower that shoots at flying or burning enemies, but never at a boss. Every name is explained in [[Class-Node]] and [[Class-SceneTree]].

| Take | When |
|---|---|
| a tag | you ask for several things at once, or pick them in the inspector |
| a group | you need more than 64 names, make up names in the game, or use `call_group()` |
| a collision layer | the physics should decide who touches whom |

Groups work as before. A node can have both.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Give the tags names](#1-give-the-tags-names)<br>
&emsp;3.2\. [2. Tag your enemies](#2-tag-your-enemies)<br>
&emsp;3.3\. [3. Check one tag](#3-check-one-tag)<br>
&emsp;3.4\. [4. Check several tags at once](#4-check-several-tags-at-once)<br>
&emsp;3.5\. [5. Pick the targets in the inspector](#5-pick-the-targets-in-the-inspector)<br>
&emsp;3.6\. [6. Find all targets](#6-find-all-targets)<br>
&emsp;3.7\. [7. Change a tag in the game](#7-change-a-tag-in-the-game)<br>
&emsp;3.8\. [8. Save tags in a save game](#8-save-tags-in-a-save-game)<br>
&emsp;3.9\. [9. Rename a tag](#9-rename-a-tag)<br>
&emsp;3.10\. [10. Find nodes in the editor](#10-find-nodes-in-the-editor)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.12\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

Every node has the group **Tags** in the inspector, above Process. Its first field is **Node Tags**. It is the grid you know from collision layers.

The group starts closed: click **Tags** to open it.

![The inspector with the Node Tags grid and its menu of names](images/Node-Tags/inspector.png)

## Data model and files

The tags of a node are one number. Each tag has its own value: 1, 2, 4, 8 and so on. A bat that is an enemy (1) and flies (2) has the number 3. The names stand once in `project.godot`:

```ini
[layer_names]

node_tags/layer_1="enemy"
node_tags/layer_2="flying"
node_tags/layer_3="burning"
node_tags/layer_4="boss"
```

A scene stores only the number, and nothing for a node without tags:

```ini
[node name="Bat" type="CharacterBody2D" parent="."]
node_tags = 3
```

## Use it

### 1. Give the tags names

Open Project Settings > Layer Names > Node Tags and write `enemy`, `flying`, `burning` and `boss` into the first four fields.

![Project Settings, Layer Names, Node Tags with names in the first fields](images/Node-Tags/project-settings.png)

### 2. Tag your enemies

Select a node and click its squares. The tooltip shows the name, and the menu on the right lists all tags with a name.

| Node | Tags |
|---|---|
| Knight | enemy |
| Bat | enemy, flying |
| Dragon | enemy, flying, boss |

The tags belong to the scene. Every bat you place or duplicate has them.

### 3. Check one tag

**GDScript**
```gdscript
if enemy.has_node_tag("boss"):
	print("This one is tough.")
```

**C#**
```csharp
if (enemy.HasNodeTag(name: "boss"))
{
    GD.Print("This one is tough.");
}
```

The script editor offers the names while you type.

![The script editor offers the tag names inside has_node_tag](images/Node-Tags/completion.png)

### 4. Check several tags at once

Turn the names into one number, once. Then ask for any of them or for all of them:

```gdscript
var hot_or_high := Node.get_node_tag_mask(["flying", "burning"])

func check(enemy: Node) -> void:
	print(enemy.has_any_node_tag(hot_or_high))   # flies or burns
	print(enemy.has_all_node_tags(hot_or_high))  # flies and burns
```

```csharp
private readonly ulong _hotOrHigh = Node.GetNodeTagMask(names: new[] { "flying", "burning" });

private void Check(Node enemy)
{
    GD.Print(enemy.HasAnyNodeTag(mask: _hotOrHigh));   // flies or burns
    GD.Print(enemy.HasAllNodeTags(mask: _hotOrHigh));  // flies and burns
}
```

### 5. Pick the targets in the inspector

Give the tower a field for tags. It shows the same grid with the same names, so you choose the targets of each tower without code.

```gdscript
# fire_tower.gd
extends Node2D

@export_flags_node_tags var targets: int
```

```csharp
// FireTower.cs
using Godot;

public partial class FireTower : Node2D
{
    [Export(PropertyHint.LayersNodeTags)] public ulong Targets { get; set; }
}
```

Select the tower and click `flying` and `burning`.

![The fire tower in the inspector with its field Targets and the grid of the node itself](images/Node-Tags/targets.png)

### 6. Find all targets

```gdscript
func shoot() -> void:
	for enemy in get_tree().get_nodes_with_any_tag(targets):
		if not enemy.has_node_tag("boss"):
			fire_at(enemy)
```

```csharp
private void Shoot()
{
    foreach (Node enemy in GetTree().GetNodesWithAnyTag(mask: Targets))
    {
        if (!enemy.HasNodeTag(name: "boss"))
        {
            FireAt(enemy: enemy);
        }
    }
}
```

The bat is a target. The dragon flies too, but the script leaves bosses out. `get_nodes_with_all_tags()` finds only nodes that fly and burn. The list goes from top to bottom of the scene tree, and nodes outside the tree are missing.

![Sketch of a game: the tower shoots at the bat, then also at the burning knight, and waits without targets](images/Node-Tags/node-tags-game.png)

### 7. Change a tag in the game

The knight catches fire. From the next `shoot()` on, he is a target:

```gdscript
knight.set_node_tag("burning", true)
```

```csharp
knight.SetNodeTag(name: "burning", enabled: true);
```

With `false` the fire is out. The other tags stay.

### 8. Save tags in a save game

Scenes save tags on their own. In a JSON file, save the names, because JSON rounds very large numbers:

```gdscript
var json := JSON.stringify({"tags": Node.get_node_tag_names(knight.node_tags)})  # {"tags":["enemy","burning"]}

var data: Dictionary = JSON.parse_string(json)
knight.node_tags = 0
for tag: String in data["tags"]:
	knight.set_node_tag(tag, true)
```

```csharp
var saved = new Godot.Collections.Dictionary { ["tags"] = Node.GetNodeTagNames(mask: knight.NodeTags) };
string json = Json.Stringify(data: saved);  // {"tags":["enemy","burning"]}

var data = Json.ParseString(jsonString: json).AsGodotDictionary();
knight.NodeTags = 0;
foreach (string tag in data["tags"].AsStringArray())
{
    knight.SetNodeTag(name: tag, enabled: true);
}
```

If you removed a tag from the project since then, only this one is missing, with an error.

### 9. Rename a tag

Right click a square and choose **Rename Layer**, or change the name in the project settings. All nodes keep the tag, because they store its place. Change the name in your scripts too. The error shows you each line you missed.

Do not move a name to another field. A bat with tag 2 would then be something else. The same happens if you delete a name and write a new one into its field: the nodes still have the old tag. Take a free field for a new name.

### 10. Find nodes in the editor

Write into the filter of the Scene dock:

| Filter | Shows |
|---|---|
| `tag:flying` | all nodes with this tag |
| `tag:` | all nodes with any tag |

![The Scene dock filtered with tag:flying](images/Node-Tags/filter.png)

### When something goes wrong

The console shows an error or a warning, and the game goes on.

![The debugger shows the error for the unknown tag bos](images/Node-Tags/errors.png)

| Input | Result |
|---|---|
| `has_node_tag("bos")` | `false`, the error names the word |
| `set_node_tag("burnin", true)` | changes nothing, the error names the word |
| `get_node_tag_mask(["flyng", "burning"])` | `0`, so nothing is found. The error names the word |
| no tag chosen in `targets` | nothing is found, no error |
| a bullet hits the hitbox, a child of the bat | the child has no tags of its parent. Tag the child, or ask `hitbox.owner` |
| two tags with the same name | the lower one counts, with a warning |
| `1 << 39` in C# | means tag 8, without an error. Use `GetNodeTagMask()` |

### C++ (GDExtension)

The same calls in C++. A field for the tower is bound with the hint `PROPERTY_HINT_LAYERS_NODE_TAGS`.

**C++**
```cpp
// In FireTower::_bind_methods(), after set_targets() and get_targets().
ADD_PROPERTY(PropertyInfo(Variant::INT, "targets", PROPERTY_HINT_LAYERS_NODE_TAGS), "set_targets", "get_targets");

void FireTower::shoot() {
	TypedArray<Node> enemies = get_tree()->get_nodes_with_any_tag(targets);
	for (int i = 0; i < enemies.size(); i++) {
		Node *enemy = Object::cast_to<Node>(enemies[i]);
		if (!enemy->has_node_tag("boss")) {
			fire_at(enemy);
		}
	}
}

void FireTower::set_on_fire(Node *p_enemy) {
	p_enemy->set_node_tag("burning", true);
}
```

## Example

The fire tower as a scene, in GDScript and C#: [minimal-test-projects/node-tags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/node-tags).

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- Plain Godot opens a scene with tags and ignores them. If you save it there, the tags are gone.
- A scene that inherits and changes one tag keeps its own set. A tag added to the base scene later does not arrive there.
- If thousands of nodes have tags and you look for a few, a group is the faster list.
- Your own variables `tags` and methods `has_tag()` still work.
- A control for such numbers in a game is [BitmaskEdit](Class-BitmaskEdit), from [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946).
- Issue: [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)

## Measurements

Ryzen 9 9900X, Windows 11, editor builds with the same flags, called from GDScript. Baseline: `77e5712`, without node tags. With tags: `d4e2c1d`, creating nodes `2504e77`.

| Action | Baseline | Expected | Measured |
|---|---|---|---|
| Memory of 10,000 plain nodes | 8,000 KB | at most 160 KB more | 8,160 KB, 160 KB more |
| Create 10,000 plain nodes | 3.20 ms | at most 2 % more time | 3.24 ms, not decidable |
| Check one tag by mask | one `is_in_group()`: 50.1 ns | at most the same time | 47.8 ns |
| Check any of three tags | three `is_in_group()`: 194 ns | at most half the time | 47.7 ns |
| List 100 of 10,000 nodes | one `get_nodes_in_group()`: 0.73 µs | at most twice the time | 0.75 µs |

Creating nodes: 120 pairs of starts give +1.4 % for the median of the pairs, with a 95 % range from -0.3 % to +2.7 %. The 2 % are therefore not proven.

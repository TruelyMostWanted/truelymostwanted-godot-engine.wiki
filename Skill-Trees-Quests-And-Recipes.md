# Skill trees, quests and recipes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)

A skill needs other skills, a quest opens after two others, a sword needs iron and iron needs ore. This page shows how to build all of that with a data file and a few short scripts, and how to find the cheapest way on a map without positions. You need no new class of the engine. Copy the scripts and change them as you like.

<!-- toc -->
**Contents**

1\. [What to take](#what-to-take)<br>
2\. [The data files](#the-data-files)<br>
3\. [The shared script](#the-shared-script)<br>
4\. [Skill tree](#skill-tree)<br>
5\. [Quest chain](#quest-chain)<br>
&emsp;5.1\. [Which quests are open](#which-quests-are-open)<br>
&emsp;5.2\. [Steps inside one quest](#steps-inside-one-quest)<br>
&emsp;5.3\. [Save the quest](#save-the-quest)<br>
6\. [Crafting recipe](#crafting-recipe)<br>
7\. [Star map](#star-map)<br>
8\. [When something goes wrong](#when-something-goes-wrong)<br>
9\. [Example](#example)<br>
10\. [Further](#further)<br>
11\. [Measurements](#measurements)
<!-- /toc -->

## What to take

| You want | Take |
|---|---|
| Things that need other things: skills, quests, technologies, recipes | A data file and [needs.gd](#the-shared-script), this page |
| A story that goes on step by step, waits and branches | [[Class-FlowGraph]], see [Flow graphs](Flow-Graphs) |
| The cheapest way on a map without positions | `AStar2D` with your own costs, [this page](#star-map) |
| Roads drawn in a 2D scene | [[Class-PathGraph2D]], see [Free paths in 2D](Free-Paths-In-2D) (planned) |
| Ways on painted tiles | [Tile map pathfinding](Tile-Map-Pathfinding) |

`FlowGraph` can also hold a skill tree, but it is made for a flow with one start. It warns that skills cannot be reached.

## The data files

Every entry has an id, and names what it needs by id:

```json
[
	{ "id": "strike", "title": "Strike", "needs": [] },
	{ "id": "block", "title": "Block", "needs": [] },
	{ "id": "charge", "title": "Charge", "needs": ["strike"] },
	{ "id": "fortress", "title": "Fortress", "needs": ["charge", "block"] }
]
```

`quests.json` looks the same. This class holds one entry of both files. [[Class-JSONDeserializer]] fills it, and a file in another format works the same way, see [Load rows into your own classes](Load-Rows-Into-Your-Own-Classes).

**GDScript**
```gdscript
# unlockable.gd
class_name Unlockable extends Resource

@export var id: String
@export var title: String
@export var needs: PackedStringArray
```

**C#**
```csharp
// Unlockable.cs
using Godot;

public partial class Unlockable : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export] public string Title { get; set; } = "";
    [Export] public string[] Needs { get; set; } = [];
}
```

> [!WARNING]
> Do not let resource files need each other, such as an `Array[Skill]` in every `Skill`. Two files that need each other can be saved, but Godot cannot load them again. Ids do not have this problem.

## The shared script

Three functions answer most questions. They all take a table: the id of an entry, and the ids it needs.

| Function | Answer |
|---|---|
| `get_missing()` | What is still missing for this goal, and in which order? |
| `get_open()` | What can I learn or start now? |
| `find_mistake()` | Is there a wrong id or a circle in my file? |

**GDScript**
```gdscript
# needs.gd
class_name Needs
## Every function takes a Dictionary: the id of an entry -> the ids it needs.

const MAX_STEPS := 300 # Much deeper tables would crash, as the functions call themselves.


## Everything that is missing for `goal`, the goal included, in an order that works.
static func get_missing(needs: Dictionary, goal: String, done: Array = []) -> Array[String]:
	var order: Array[String] = []
	_collect(needs, goal, done, {}, order)
	return order


## Everything that is not done yet, but has all it needs.
static func get_open(needs: Dictionary, done: Array) -> Array[String]:
	var open: Array[String] = []
	for id: String in needs:
		if id not in done and _has_all(needs[id], done):
			open.append(id)
	return open


## The first mistake in the table as a text: an id that does not exist, or a circle. Empty if all is well.
static func find_mistake(needs: Dictionary) -> String:
	var checked := {}
	for id: String in needs:
		var mistake := _check(needs, id, [], checked)
		if mistake:
			return mistake
	return ""


static func _has_all(ids: Variant, done: Array) -> bool:
	for id: String in ids:
		if id not in done:
			return false
	return true


static func _collect(needs: Dictionary, id: String, done: Array, seen: Dictionary, order: Array[String]) -> void:
	if id in done or id in seen or id not in needs:
		return
	seen[id] = true
	for need: String in needs[id]:
		_collect(needs, need, done, seen, order)
	order.append(id)


static func _check(needs: Dictionary, id: String, way: Array, checked: Dictionary) -> String:
	if id in way:
		return "Circle: " + " -> ".join(way.slice(way.find(id)) + [id])
	if id in checked:
		return ""
	if id not in needs:
		return "%s needs %s, which does not exist." % [way.back(), id]
	if way.size() == MAX_STEPS:
		return "%s is more than %d steps deep." % [way[0], MAX_STEPS]
	var steps := 1
	for need: String in needs[id]:
		var mistake := _check(needs, need, way + [id], checked)
		if mistake:
			return mistake
		steps = maxi(steps, checked[need] + 1)
	if steps > MAX_STEPS:
		return "%s is more than %d steps deep." % [id, MAX_STEPS]
	checked[id] = steps
	return ""
```

**C#**
```csharp
// Needs.cs
using System;
using System.Collections.Generic;
using System.Linq;

/// <summary>Every method takes a table: the id of an entry -> the ids it needs.</summary>
public static class Needs
{
    private const int MaxSteps = 300; // Much deeper tables would crash, as the methods call themselves.

    /// <summary>Everything that is missing for the goal, the goal included, in an order that works.</summary>
    public static List<string> GetMissing(Dictionary<string, string[]> needs, string goal, ICollection<string> done)
    {
        var order = new List<string>();
        Collect(needs: needs, id: goal, done: done, seen: [], order: order);
        return order;
    }

    /// <summary>Everything that is not done yet, but has all it needs.</summary>
    public static List<string> GetOpen(Dictionary<string, string[]> needs, ICollection<string> done)
    {
        var open = new List<string>();
        foreach ((string id, string[] itsNeeds) in needs)
        {
            if (!done.Contains(item: id) && itsNeeds.All(predicate: done.Contains))
            {
                open.Add(item: id);
            }
        }
        return open;
    }

    /// <summary>The first mistake in the table as a text: an id that does not exist, or a circle. Empty if all is well.</summary>
    public static string FindMistake(Dictionary<string, string[]> needs)
    {
        var isChecked = new Dictionary<string, int>();
        foreach (string id in needs.Keys)
        {
            string mistake = Check(needs: needs, id: id, way: [], isChecked: isChecked);
            if (mistake != "")
            {
                return mistake;
            }
        }
        return "";
    }

    private static void Collect(Dictionary<string, string[]> needs, string id, ICollection<string> done, HashSet<string> seen, List<string> order)
    {
        if (done.Contains(item: id) || !needs.ContainsKey(key: id) || !seen.Add(item: id))
        {
            return;
        }
        foreach (string need in needs[id])
        {
            Collect(needs: needs, id: need, done: done, seen: seen, order: order);
        }
        order.Add(item: id);
    }

    private static string Check(Dictionary<string, string[]> needs, string id, List<string> way, Dictionary<string, int> isChecked)
    {
        if (way.Contains(item: id))
        {
            return "Circle: " + string.Join(separator: " -> ", values: way.Skip(count: way.IndexOf(item: id)).Append(element: id));
        }
        if (isChecked.ContainsKey(key: id))
        {
            return "";
        }
        if (!needs.ContainsKey(key: id))
        {
            return $"{way.Last()} needs {id}, which does not exist.";
        }
        if (way.Count == MaxSteps)
        {
            return $"{way[0]} is more than {MaxSteps} steps deep.";
        }
        int steps = 1;
        foreach (string need in needs[id])
        {
            string mistake = Check(needs: needs, id: need, way: [.. way, id], isChecked: isChecked);
            if (mistake != "")
            {
                return mistake;
            }
            steps = Math.Max(val1: steps, val2: isChecked[need] + 1);
        }
        if (steps > MaxSteps)
        {
            return $"{id} is more than {MaxSteps} steps deep.";
        }
        isChecked[id] = steps;
        return "";
    }
}
```

Load a file and check it at once. A mistake then shows up when the game starts, not hours later. The game goes on, but the file counts as empty:

**GDScript**
```gdscript
func load_needs(path: String) -> Dictionary:
	var entries: Array[Unlockable] = []
	JSONDeserializer.deserialize_from_file_into(path, entries)
	var needs := {}
	for entry in entries:
		needs[entry.id] = entry.needs
	var mistake := Needs.find_mistake(needs)
	if mistake:
		push_error(path, ": ", mistake)
		return {}
	return needs
```

**C#**
```csharp
private static Dictionary<string, string[]> LoadNeeds(string path)
{
    var entries = new Godot.Collections.Array<Unlockable>();
    JsonDeserializer.DeserializeFromFileInto(path: path, target: entries);
    Dictionary<string, string[]> needs = entries.ToDictionary(keySelector: entry => entry.Id, elementSelector: entry => entry.Needs);
    string mistake = Needs.FindMistake(needs: needs);
    if (mistake != "")
    {
        GD.PushError($"{path}: {mistake}");
        return [];
    }
    return needs;
}
```

## Skill tree

What is still missing for "Fortress"? The player already knows "Strike".

![Sketch: a skill tree, and a list of what is still missing for Fortress](images/Skill-Trees-Quests-And-Recipes/skill-tree.png)

**GDScript**
```gdscript
var skills := load_needs("res://data/skills.json")
var learned: Array[String] = ["strike"]
print(Needs.get_missing(skills, "fortress", learned)) # ["charge", "block", "fortress"]
print(Needs.get_open(skills, learned)) # ["block", "charge"]
```

**C#**
```csharp
Dictionary<string, string[]> skills = LoadNeeds(path: "res://data/skills.json");
List<string> learned = ["strike"];
GD.Print(string.Join(separator: ", ", values: Needs.GetMissing(needs: skills, goal: "fortress", done: learned))); // charge, block, fortress
GD.Print(string.Join(separator: ", ", values: Needs.GetOpen(needs: skills, done: learned))); // block, charge
```

`learned` is the only thing you save. The rest comes from the file. Before the player learns a skill, ask `get_open()` if it is in the list. An empty `get_missing()` alone is no permission: the file could be empty because of a mistake.

## Quest chain

![Sketch: a quest list on the left, the graph of one quest on the right](images/Skill-Trees-Quests-And-Recipes/quest-chain.png)

### Which quests are open

The coronation waits for two other quests. That is the same question as for skills:

**GDScript**
```gdscript
var quests := load_needs("res://data/quests.json")
print(Needs.get_open(quests, ["find_sword"])) # ["win_tournament"]
print(Needs.get_open(quests, ["find_sword", "win_tournament"])) # ["coronation"]
```

**C#**
```csharp
Dictionary<string, string[]> quests = LoadNeeds(path: "res://data/quests.json");
GD.Print(string.Join(separator: ", ", values: Needs.GetOpen(needs: quests, done: ["find_sword"]))); // win_tournament
GD.Print(string.Join(separator: ", ", values: Needs.GetOpen(needs: quests, done: ["find_sword", "win_tournament"]))); // coronation
```

### Steps inside one quest

A single quest goes step by step and branches. That is the job of a `FlowGraph`. This node type is one step. It waits until your game says how it goes on:

**GDScript**
```gdscript
# quest_step.gd
@tool
class_name QuestStep extends FlowNode
## A step of a quest. It waits until the game continues through one of its exits.

@export var text: String
@export var exits: PackedStringArray = ["done"]:
	set(value):
		exits = value
		notify_ports_changed()


func _get_title() -> String:
	return text


func _get_input_ports() -> Array[FlowPort]:
	return [_port("in")]


func _get_output_ports() -> Array[FlowPort]:
	var ports: Array[FlowPort] = []
	for exit in exits:
		ports.append(_port(exit))
	return ports


func _enter(_playback: FlowGraphPlayback) -> FlowGraphPlayback.EnterResult:
	return FlowGraphPlayback.ENTER_RESULT_WAIT


func _port(port_name: String) -> FlowPort:
	var port := FlowPort.new()
	port.name = port_name
	port.kind = FlowPort.PORT_KIND_FLOW
	return port
```

**C#**
```csharp
// QuestStep.cs
using Godot;

/// <summary>A step of a quest. It waits until the game continues through one of its exits.</summary>
[Tool]
[GlobalClass]
public partial class QuestStep : FlowNode
{
    private string[] _exits = ["done"];

    [Export] public string Text { get; set; } = "";

    [Export]
    public string[] Exits
    {
        get => _exits;
        set
        {
            _exits = value;
            NotifyPortsChanged();
        }
    }

    public override string _GetTitle() => Text;

    public override Godot.Collections.Array<FlowPort> _GetInputPorts() => [CreatePort(name: "in")];

    public override Godot.Collections.Array<FlowPort> _GetOutputPorts()
    {
        var ports = new Godot.Collections.Array<FlowPort>();
        foreach (string exit in Exits)
        {
            ports.Add(item: CreatePort(name: exit));
        }
        return ports;
    }

    public override FlowGraphPlayback.EnterResult _Enter(FlowGraphPlayback playback) => FlowGraphPlayback.EnterResult.Wait;

    private static FlowPort CreatePort(string name)
    {
        return new FlowPort { Name = name, Kind = FlowPort.PortKind.Flow };
    }
}
```

1. Create a `FlowGraph` resource and save it as `royal_sword.tres`. The [FlowGraph dock](Flow-Graph-Editor) opens.
2. Add a Start node, two `QuestStep` nodes and two End nodes.
3. Set the text of the steps, and `exits` of the second one to `king` and `thief`.
4. Connect them as in the picture.

Now play it:

**GDScript**
```gdscript
playback.node_waiting.connect(_on_step)
playback.finished.connect(_on_finished)
playback.start(load("res://data/royal_sword.tres"))
playback.advance_to_exit("done") # The sword is found.
```
```gdscript
func _on_step(_node_id: int, step: FlowNode) -> void:
	print(step.text, " ", step.exits) # Who gets the sword? ["king", "thief"]


func _on_finished(_end_node_id: int) -> void:
	print("The quest is over.")
```

**C#**
```csharp
_playback.NodeWaiting += OnStep;
_playback.Finished += OnFinished;
_playback.Start(graph: GD.Load<FlowGraph>(path: "res://data/royal_sword.tres"));
_playback.AdvanceToExit(port: "done"); // The sword is found.
```
```csharp
private void OnStep(long nodeId, FlowNode node)
{
    var step = (QuestStep)node;
    GD.Print($"{step.Text} {string.Join(separator: ", ", value: step.Exits)}"); // Who gets the sword? king, thief
}

private void OnFinished(long endNodeId)
{
    GD.Print("The quest is over.");
}
```

Every quest that runs at the same time needs its own [[Class-FlowGraphPlayback]].

### Save the quest

The state is a resource. After loading, the quest waits at the same step:

**GDScript**
```gdscript
ResourceSaver.save(playback.get_state(), "user://royal_sword.tres")
playback.set_state(load("user://royal_sword.tres"))
playback.advance_to_exit("thief")
```

**C#**
```csharp
ResourceSaver.Save(resource: _playback.GetState(), path: "user://royal_sword.tres");
_playback.SetState(state: GD.Load<FlowGraphState>(path: "user://royal_sword.tres"));
_playback.AdvanceToExit(port: "thief");
```

## Crafting recipe

What do two swords take, down to the ore? Raw materials have an empty table:

```json
[
	{ "id": "ore", "materials": {} },
	{ "id": "wood", "materials": {} },
	{ "id": "iron", "materials": { "ore": 3 } },
	{ "id": "sword", "materials": { "iron": 2, "wood": 1 } }
]
```

![Sketch: a smithy with the way from ore to sword, and the raw materials for two swords](images/Skill-Trees-Quests-And-Recipes/recipe.png)

**GDScript**
```gdscript
# recipe.gd
class_name Recipe extends Resource

@export var id: String
@export var materials: Dictionary[String, int]


## How much of everything `id` takes. `recipes`: the id of an item -> its materials.
static func get_amounts(recipes: Dictionary, id: String, count: int = 1) -> Dictionary[String, int]:
	var amounts: Dictionary[String, int] = { id: count }
	var order := Needs.get_missing(recipes, id)
	order.reverse()
	for item in order:
		for material: String in recipes[item]:
			amounts[material] = amounts.get(material, 0) + amounts[item] * recipes[item][material]
	return amounts
```

**C#**
```csharp
// Recipe.cs
using System.Collections.Generic;
using System.Linq;
using Godot;

public partial class Recipe : Resource
{
    [Export] public string Id { get; set; } = "";
    [Export] public Godot.Collections.Dictionary<string, int> Materials { get; set; } = new();

    /// <summary>How much of everything the item takes. The keys of recipes are the ids of the items.</summary>
    public static Dictionary<string, int> GetAmounts(Dictionary<string, Recipe> recipes, string id, int count = 1)
    {
        var amounts = new Dictionary<string, int> { [id] = count };
        List<string> order = Needs.GetMissing(needs: GetNeeds(recipes: recipes), goal: id, done: []);
        order.Reverse();
        foreach (string item in order)
        {
            foreach ((string material, int amount) in recipes[item].Materials)
            {
                amounts[material] = amounts.GetValueOrDefault(key: material) + amounts[item] * amount;
            }
        }
        return amounts;
    }

    public static Dictionary<string, string[]> GetNeeds(Dictionary<string, Recipe> recipes)
    {
        return recipes.ToDictionary(keySelector: pair => pair.Key, elementSelector: pair => pair.Value.Materials.Keys.ToArray());
    }
}
```

A table of materials works as a table of needs, so `needs.gd` also finds the order of the work and the mistakes:

**GDScript**
```gdscript
var list: Array[Recipe] = []
JSONDeserializer.deserialize_from_file_into("res://data/recipes.json", list)
var recipes := {}
for recipe in list:
	recipes[recipe.id] = recipe.materials
print(Needs.find_mistake(recipes)) # An empty line, all is well.
print(Recipe.get_amounts(recipes, "sword", 2)) # { "sword": 2, "iron": 4, "wood": 2, "ore": 12 }
print(Needs.get_missing(recipes, "sword")) # ["ore", "iron", "wood", "sword"]
```

**C#**
```csharp
var list = new Godot.Collections.Array<Recipe>();
JsonDeserializer.DeserializeFromFileInto(path: "res://data/recipes.json", target: list);
Dictionary<string, Recipe> recipes = list.ToDictionary(keySelector: recipe => recipe.Id);
GD.Print(Needs.FindMistake(needs: Recipe.GetNeeds(recipes: recipes))); // An empty line, all is well.
foreach ((string item, int amount) in Recipe.GetAmounts(recipes: recipes, id: "sword", count: 2))
{
    GD.Print($"{item}: {amount}"); // sword: 2, iron: 4, wood: 2, ore: 12
}
```

One craft makes one item here. If a recipe makes four planks at once, divide the amount and round up in `get_amounts()`.

## Star map

Planets have no position that counts, only jumps and their fuel:

```json
[
	{ "from": "Sol", "to": "Vega", "fuel": 2.0 },
	{ "from": "Vega", "to": "Rigel", "fuel": 2.0 },
	{ "from": "Rigel", "to": "Deneb", "fuel": 2.0 },
	{ "from": "Sol", "to": "Altair", "fuel": 9.0 },
	{ "from": "Altair", "to": "Deneb", "fuel": 1.0 }
]
```

![Sketch: a star map with the cheapest way, and the way after a gate is closed](images/Skill-Trees-Quests-And-Recipes/star-map.png)

`AStar2D` finds the way if it gets the costs from you. Without the last two functions every jump would cost nothing, because all planets are at the same position. The way could then be too long.

**GDScript**
```gdscript
# jump.gd
class_name Jump extends Resource

@export var from: String
@export var to: String
@export var fuel: float
```
```gdscript
# star_map.gd
class_name StarMap extends AStar2D
## Planets without positions. Only the fuel of the jumps counts.

var _planets: Array[String] = []
var _fuel: Dictionary[Vector2i, float] = {}


func add_jump(from: String, to: String, fuel: float) -> void:
	var a := _get_or_add(from)
	var b := _get_or_add(to)
	connect_points(a, b)
	_fuel[Vector2i(a, b)] = fuel
	_fuel[Vector2i(b, a)] = fuel


func remove_jump(from: String, to: String) -> void:
	disconnect_points(_planets.find(from), _planets.find(to))


## The planets on the cheapest way. Empty if there is none.
func get_route(from: String, to: String) -> Array[String]:
	var route: Array[String] = []
	if from in _planets and to in _planets:
		for point in get_id_path(_planets.find(from), _planets.find(to)):
			route.append(_planets[point])
	return route


func _get_or_add(planet: String) -> int:
	if planet not in _planets:
		_planets.append(planet)
		add_point(_planets.size() - 1, Vector2.ZERO)
	return _planets.find(planet)


func _compute_cost(from_id: int, to_id: int) -> float:
	return _fuel[Vector2i(from_id, to_id)]


func _estimate_cost(_from_id: int, _end_id: int) -> float:
	return 0.0
```

**C#**
```csharp
// Jump.cs
using Godot;

public partial class Jump : Resource
{
    [Export] public string From { get; set; } = "";
    [Export] public string To { get; set; } = "";
    [Export] public float Fuel { get; set; }
}
```
```csharp
// StarMap.cs
using System.Collections.Generic;
using Godot;

/// <summary>Planets without positions. Only the fuel of the jumps counts.</summary>
public partial class StarMap : AStar2D
{
    private readonly List<string> _planets = [];
    private readonly Dictionary<(long, long), float> _fuel = [];

    public void AddJump(string from, string to, float fuel)
    {
        int a = GetOrAdd(planet: from);
        int b = GetOrAdd(planet: to);
        ConnectPoints(id: a, toId: b);
        _fuel[(a, b)] = fuel;
        _fuel[(b, a)] = fuel;
    }

    public void RemoveJump(string from, string to)
    {
        DisconnectPoints(id: _planets.IndexOf(item: from), toId: _planets.IndexOf(item: to));
    }

    /// <summary>The planets on the cheapest way. Empty if there is none.</summary>
    public List<string> GetRoute(string from, string to)
    {
        var route = new List<string>();
        if (_planets.Contains(item: from) && _planets.Contains(item: to))
        {
            foreach (long point in GetIdPath(fromId: _planets.IndexOf(item: from), toId: _planets.IndexOf(item: to)))
            {
                route.Add(item: _planets[(int)point]);
            }
        }
        return route;
    }

    private int GetOrAdd(string planet)
    {
        if (!_planets.Contains(item: planet))
        {
            _planets.Add(item: planet);
            AddPoint(id: _planets.Count - 1, position: Vector2.Zero);
        }
        return _planets.IndexOf(item: planet);
    }

    public override float _ComputeCost(long fromId, long toId)
    {
        return _fuel[(fromId, toId)];
    }

    public override float _EstimateCost(long fromId, long endId)
    {
        return 0.0f;
    }
}
```

**GDScript**
```gdscript
var jumps: Array[Jump] = []
JSONDeserializer.deserialize_from_file_into("res://data/jumps.json", jumps)
var map := StarMap.new()
for jump in jumps:
	map.add_jump(jump.from, jump.to, jump.fuel)
print(map.get_route("Sol", "Deneb")) # ["Sol", "Vega", "Rigel", "Deneb"]
map.remove_jump("Vega", "Rigel") # A closed gate, the file stays as it is.
print(map.get_route("Sol", "Deneb")) # ["Sol", "Altair", "Deneb"]
```

**C#**
```csharp
var jumps = new Godot.Collections.Array<Jump>();
JsonDeserializer.DeserializeFromFileInto(path: "res://data/jumps.json", target: jumps);
var map = new StarMap();
foreach (Jump jump in jumps)
{
    map.AddJump(from: jump.From, to: jump.To, fuel: jump.Fuel);
}
GD.Print(string.Join(separator: ", ", values: map.GetRoute(from: "Sol", to: "Deneb"))); // Sol, Vega, Rigel, Deneb
map.RemoveJump(from: "Vega", to: "Rigel"); // A closed gate, the file stays as it is.
GD.Print(string.Join(separator: ", ", values: map.GetRoute(from: "Sol", to: "Deneb"))); // Sol, Altair, Deneb
```

Only the number of jumps counts? Give every jump a fuel of 1.

## When something goes wrong

![Sketch: the three error texts in the Output panel](images/Skill-Trees-Quests-And-Recipes/mistakes.png)

**GDScript**
```gdscript
print(Needs.find_mistake({ "strike": ["charge"], "charge": ["strike"] })) # Circle: strike -> charge -> strike
print(Needs.find_mistake({ "fortress": ["chrage"] })) # fortress needs chrage, which does not exist.
```

**C#**
```csharp
GD.Print(Needs.FindMistake(needs: new() { ["strike"] = ["charge"], ["charge"] = ["strike"] })); // Circle: strike -> charge -> strike
GD.Print(Needs.FindMistake(needs: new() { ["fortress"] = ["chrage"] })); // fortress needs chrage, which does not exist.
```

| What happens | What to do |
|---|---|
| `Circle: strike -> charge -> strike` | Remove one of the needs. The text names every entry of the circle. |
| `fortress needs chrage, which does not exist.` | Correct the id in the file. |
| `... is more than 300 steps deep.` | Split the table. Very deep tables would crash the game. |
| `get_route()` is empty | There is no way, or a planet is not on the map. |

Call `find_mistake()` before the other functions, as `load_needs()` does. They expect a table without mistakes. A table that is too deep would crash the game in `get_missing()`.

## Example

To follow along, open the folder `skill-trees-quests-and-recipes/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/skill-trees-quests-and-recipes): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order and prints every result. `data/` holds the JSON files and both quest graphs.

The [checks](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/skill-trees-quests-and-recipes) call the same scripts with good and faulty files, in both languages.

## Further

- **Platforms:** the scripts only calculate, so they work on all platforms and on the web. The JSON files are part of the exported game.
- **Limit:** a chain of at most 300 needs, one behind the other.
- **Class pages:** [[Class-FlowGraph]], [[Class-FlowNode]], [[Class-FlowPort]], [[Class-FlowGraphPlayback]], [[Class-FlowGraphState]], [[Class-JSONDeserializer]], and [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html) of Godot.
- **Guides:** [Flow graph playback](Flow-Graph-Playback), [Dialogue graphs](Dialogue-Graphs), [Free paths in 2D](Free-Paths-In-2D).
- Issue: [#960](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/960)

## Measurements

Windows 11, Ryzen 9 9900X, editor build (Mono), without a window, GDScript, mean of 20 runs. Every entry needs two earlier ones. `measure/measure_needs.gd` of the checks prints the table.

| Case | Expected | Measured |
|---|---|---|
| `find_mistake()`, 100 entries | - | 0.24 ms |
| `find_mistake()`, 1,000 entries | at most 10 ms | 2.61 ms |
| `get_missing()`, 100 entries | - | 0.04 ms |
| `get_missing()`, 1,000 entries | - | 0.12 ms |
| `get_open()`, 100 entries | - | 0.07 ms |
| `get_open()`, 1,000 entries | - | 0.65 ms |

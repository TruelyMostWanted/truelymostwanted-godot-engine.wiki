# Flow graph playback

Run a [FlowGraph](Class-FlowGraph): [FlowGraphPlayback](Class-FlowGraphPlayback) walks the graph node by node, [FlowGraphPlayer](Class-FlowGraphPlayer) plays it in the scene tree. Dialogues, quests, tutorials and scripted sequences run, wait for input, offer choices, change variables and can be saved and restored. The data model (building and validating graphs) is in [Flow Graphs](Flow-Graphs), editing in the [Flow Graph Editor](Flow-Graph-Editor).

*Flow graph series:* [Flow Graphs](Flow-Graphs) > [Flow Graph Editor](Flow-Graph-Editor) > **Flow Graph Playback** > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

To follow along, open the folder `flow-graph-playback/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project): its Example scenes run the snippets of this page in order, with the node types of [Custom node types](#custom-node-types) in `scripts/`.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Start and play](#start-and-play)<br>
3\. [Signals](#signals)<br>
4\. [Choices and exits](#choices-and-exits)<br>
5\. [Waiting](#waiting)<br>
6\. [Travel](#travel)<br>
7\. [Variables and the blackboard](#variables-and-the-blackboard)<br>
8\. [Data inputs](#data-inputs)<br>
9\. [Subgraphs](#subgraphs)<br>
10\. [Custom node types](#custom-node-types)<br>
11\. [Save and restore](#save-and-restore)<br>
12\. [Player processing modes](#player-processing-modes)<br>
13\. [Guards and limits](#guards-and-limits)<br>
14\. [Further](#further)<br>
&emsp;14.1\. [Reference](#reference)<br>
&emsp;14.2\. [Platforms](#platforms)<br>
&emsp;14.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

The playback keeps a **current node**. It enters the start node, asks every node what to do (`_enter()`), and follows the flow connection of the exit the node chose. A node can **continue**, **wait** or **end** the graph. Waiting holds the playback until you call `advance()`, `choose()` or time runs out; then it goes on. Everything runs synchronously on the calling thread and reports through signals.

Classes: [FlowGraphPlayback](Class-FlowGraphPlayback) (the engine), [FlowGraphPlayer](Class-FlowGraphPlayer) (node), [FlowGraphState](Class-FlowGraphState) (savegame), [FlowExit](Class-FlowExit) (one entry of a choice menu). The runtime virtuals are on [FlowNode](Class-FlowNode).

## Start and play

**GDScript**
```gdscript
# In the scene tree: add a FlowGraphPlayer node, set its graph, then
player.play()                      # from the start node
player.play(12)                    # from node 12

# Without a scene tree:
var playback := FlowGraphPlayback.new()
var err := playback.start(graph)   # OK, or ERR_INVALID_DATA without a start node
playback.stop()
```

**C#**
```csharp
player.Play();
player.Play(12);

var playback = new FlowGraphPlayback();
Error err = playback.Start(graph);
playback.Stop();
```

**C++ (GDExtension)**
```cpp
player->play();
player->play(12);

Ref<FlowGraphPlayback> playback;
playback.instantiate();
Error err = playback->start(graph);
playback->stop();
```

`FlowGraphPlayer.autostart` plays the graph when the node is ready. `start()` runs until a node waits or the graph ends, so it returns after the whole synchronous part ran. The validation of the graph runs at the first `start()` per playback; issues are printed as warnings and the playback still starts.

## Signals

| Signal | When |
|---|---|
| `started`, `stopped` | `start()` was called / `stop()` was called or a guard stopped the playback. |
| `finished(end_node_id)` | The graph ended at a [FlowEndNode](Class-FlowEndNode), or at a flow output without connection (a dead end ends the graph, no error). |
| `node_entered(node_id, node)`, `node_exited(node_id, node)` | Around every node, also inside subgraphs. |
| `node_waiting(node_id, node)` | A node waits. Show your dialogue line or menu here. |
| `event_emitted(name, arguments)` | A [FlowEmitEventNode](Class-FlowEmitEventNode) (or `emit_event()`) tells the game something. |
| `variable_changed(name, value)` | A blackboard variable changed. |

Handlers may call `stop()`, `advance()`, `travel()` or `start()` again; the interrupted run notices this and ends quietly.

**Example: a player wired to a Label.** A graph with `Start -> Emit Event (say, ["Hello"]) -> Wait 2 s -> Emit Event (say, ["Bye"]) -> End`:

**GDScript**
```gdscript
extends Control

@onready var label: Label = $Label
@onready var player: FlowGraphPlayer = $FlowGraphPlayer

func _ready() -> void:
	player.event_emitted.connect(_on_event)
	player.finished.connect(func(_end_id): label.text = "")
	player.play()

func _on_event(name: StringName, arguments: Array) -> void:
	if name == &"say":
		label.text = arguments[0]
```

**C#**
```csharp
public partial class Dialogue : Control
{
    public override void _Ready()
    {
        var label = GetNode<Label>("Label");
        var player = GetNode<FlowGraphPlayer>("FlowGraphPlayer");
        player.EventEmitted += (name, arguments) =>
        {
            if (name == "say")
            {
                label.Text = (string)arguments[0];
            }
        };
        player.Finished += endId => label.Text = "";
        player.Play();
    }
}
```

**C++ (GDExtension)**
```cpp
void Dialogue::_ready() {
	player = get_node<FlowGraphPlayer>("FlowGraphPlayer");
	player->connect("event_emitted", Callable(this, "_on_event"));
	player->connect("finished", Callable(this, "_on_finished"));
	player->play();
}

void Dialogue::_on_event(const StringName &p_name, const Array &p_arguments) {
	if (p_name == StringName("say")) {
		label->set_text(p_arguments[0]);
	}
}

void Dialogue::_on_finished(int p_end_node_id) {
	label->set_text("");
}
```

## Choices and exits

A node that waits and has several flow outputs is a choice. `get_available_exits()` lists its exits as [FlowExit](Class-FlowExit)s (label, enabled, target node id); `choose(index)` takes one. `advance()` takes the node's default exit (its first flow output), `advance_to_exit(port)` a named one.

**GDScript**
```gdscript
func _on_node_waiting(node_id: int, node: FlowNode) -> void:
	var playback := player.get_playback()
	var exits := playback.get_available_exits()
	for i in exits.size():
		var button := Button.new()
		button.text = exits[i].label
		button.disabled = not exits[i].enabled
		button.pressed.connect(playback.choose.bind(i))
		menu.add_child(button)
```

**C#**
```csharp
private void OnNodeWaiting(long nodeId, FlowNode node)
{
    var playback = player.GetPlayback();
    var exits = playback.GetAvailableExits();
    for (int i = 0; i < exits.Count; i++)
    {
        int index = i;
        var button = new Button { Text = exits[i].Label, Disabled = !exits[i].Enabled };
        button.Pressed += () => playback.Choose(index);
        menu.AddChild(button);
    }
}
```

**C++ (GDExtension)**
```cpp
void Dialogue::_on_node_waiting(int p_node_id, const Ref<FlowNode> &p_node) {
	Ref<FlowGraphPlayback> playback = player->get_playback();
	TypedArray<FlowExit> exits = playback->get_available_exits();
	for (int i = 0; i < exits.size(); i++) {
		Ref<FlowExit> flow_exit = exits[i];
		Button *button = memnew(Button);
		button->set_text(flow_exit->get_label());
		button->set_disabled(!flow_exit->is_enabled());
		button->connect("pressed", Callable(playback.ptr(), "choose").bind(i));
		menu->add_child(button);
	}
}
```

The built-in nodes do not wait for choices; write a node type (see [Custom node types](#custom-node-types)) that returns `ENTER_RESULT_WAIT` and has one flow output per option. Override `_get_available_exits()` for labels from your own data or disabled options.

## Waiting

A node returns `ENTER_RESULT_WAIT` from `_enter()`. The playback then reports `is_waiting()` and emits `node_waiting`. It continues when

- you call `advance()`, `advance_to_exit(port)` or `choose(index)`,
- the node's `_process_waiting(playback, delta)` returns `true` (time-based waits; the [FlowWaitNode](Class-FlowWaitNode) works this way),
- or a signal arrives that the node connected to `playback.advance` in `_enter()`.

**GDScript** (wait for any signal, here a button)
```gdscript
class_name WaitForSignalNode
extends FlowNode

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("in")]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("out")]

func _enter(playback: FlowGraphPlayback) -> FlowGraphPlayback.EnterResult:
	var button: Button = Engine.get_main_loop().root.get_node("Main/ContinueButton")
	button.pressed.connect(playback.advance, CONNECT_ONE_SHOT)
	return FlowGraphPlayback.ENTER_RESULT_WAIT
```

**C#**
```csharp
[GlobalClass]
public partial class WaitForSignalNode : FlowNode
{
    public override Godot.Collections.Array<FlowPort> _GetInputPorts() => [FlowPort.CreateFlow("in")];
    public override Godot.Collections.Array<FlowPort> _GetOutputPorts() => [FlowPort.CreateFlow("out")];

    public override FlowGraphPlayback.EnterResult _Enter(FlowGraphPlayback playback)
    {
        var tree = (SceneTree)Engine.GetMainLoop();
        var button = tree.Root.GetNode<Button>("Main/ContinueButton");
        button.Connect(BaseButton.SignalName.Pressed,
            new Callable(playback, FlowGraphPlayback.MethodName.Advance),
            (uint)GodotObject.ConnectFlags.OneShot);
        return FlowGraphPlayback.EnterResult.Wait;
    }
}
```

**C++ (GDExtension)**
```cpp
FlowGraphPlayback::EnterResult WaitForSignalNode::_enter(const Ref<FlowGraphPlayback> &p_playback) const {
	SceneTree *tree = Object::cast_to<SceneTree>(Engine::get_singleton()->get_main_loop());
	Button *button = tree->get_root()->get_node<Button>("Main/ContinueButton");
	button->connect("pressed", Callable(p_playback.ptr(), "advance"), Object::CONNECT_ONE_SHOT);
	return FlowGraphPlayback::ENTER_RESULT_WAIT;
}
```

A signal-waiting playback needs no per-frame processing. A saved waiting playback does not remember the connection: after `set_state()`, connect again in a handler of `node_waiting`. If the playback was stopped or moved on before the signal fires, the late `advance()` prints an error and returns `ERR_UNAVAILABLE`; disconnect in `_exit()` or check `is_waiting()` if that matters.

## Travel

`travel(node_id, mode)` moves the playback to another node of the current graph, for example to jump to a quest stage or back to a dialogue topic. `TRAVEL_MODE_WALK` (default) follows the shortest flow path: every node on the way is entered and exited, so its variable writes and events happen; waits are skipped and subgraphs are not entered. `TRAVEL_MODE_TELEPORT` jumps straight to the node. `get_travel_path(id)` shows the path first; walking without a path returns `ERR_CANT_RESOLVE`.

**GDScript**
```gdscript
print(playback.get_travel_path(7))                    # [3, 4, 7]
playback.travel(7)                                    # walk
playback.travel(7, FlowGraphPlayback.TRAVEL_MODE_TELEPORT)
```

**C#**
```csharp
GD.Print(string.Join(", ", playback.GetTravelPath(7)));
playback.Travel(7);
playback.Travel(7, FlowGraphPlayback.TravelMode.Teleport);
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(playback->get_travel_path(7));
playback->travel(7);
playback->travel(7, FlowGraphPlayback::TRAVEL_MODE_TELEPORT);
```

## Variables and the blackboard

Values live in a [FlowBlackboard](Class-FlowBlackboard). A playback always has one (`playback.blackboard`); `start()` and subgraph entry add the variables the graph declares (`FlowGraph.variables`) with their default value, existing values are kept. Share one blackboard between players (`FlowGraphPlayer.blackboard`) to exchange state such as quest flags. [FlowSetVariableNode](Class-FlowSetVariableNode) writes (it warns if the variable is not declared in `FlowGraph.variables`), [FlowGetVariableNode](Class-FlowGetVariableNode) reads; the game uses `set_variable()` / `get_variable()`.

**GDScript**
```gdscript
playback.variable_changed.connect(func(name, value): print(name, " = ", value))
playback.start(graph)
playback.set_variable("gold", 120)
print(playback.get_variable("gold"), " ", playback.has_variable("gold")) # 120 true
```

**C#**
```csharp
playback.VariableChanged += (name, value) => GD.Print(name, " = ", value);
playback.Start(graph);
playback.SetVariable("gold", 120);
GD.Print(playback.GetVariable("gold"), " ", playback.HasVariable("gold"));
```

**C++ (GDExtension)**
```cpp
playback->connect("variable_changed", Callable(this, "_on_variable_changed"));
playback->start(graph);
playback->set_variable("gold", 120);
UtilityFunctions::print(playback->get_variable("gold"), " ", playback->has_variable("gold"));
```

## Data inputs

A data input gets its value when a node reads it: a connected input calls the source node's `_evaluate_output()` (on demand, each time), an unconnected input returns the default value of its port. Inputs of a [FlowExpressionNode](Class-FlowExpressionNode) are special: an unconnected input reads the blackboard variable of the same name if it exists (else `null`), so `gold >= 10` works without a Get Variable node. The expression is parsed once and cached, and runs without a base instance (inputs and global functions only).

**GDScript**
```gdscript
var check := FlowExpressionNode.new()
check.input_names = PackedStringArray(["gold"])
check.expression = "gold >= 10"          # input "gold" stays unconnected: reads the variable
var check_id := graph.add_node(check)
var branch_id := graph.add_node(FlowBranchNode.new())
graph.connect_nodes(check_id, "result", branch_id, "condition")
```

**C#**
```csharp
var check = new FlowExpressionNode { InputNames = ["gold"], Expression = "gold >= 10" };
int checkId = graph.AddNode(check);
int branchId = graph.AddNode(new FlowBranchNode());
graph.ConnectNodes(checkId, "result", branchId, "condition");
```

**C++ (GDExtension)**
```cpp
Ref<FlowExpressionNode> check;
check.instantiate();
check->set_input_names(PackedStringArray({ "gold" }));
check->set_expression("gold >= 10");
int check_id = graph->add_node(check);
Ref<FlowBranchNode> branch;
branch.instantiate();
int branch_id = graph->add_node(branch);
graph->connect_nodes(check_id, "result", branch_id, "condition");
```

A node reads its own inputs with `playback.get_input_value("port")` inside `_enter()`, `_choose_exit()`, `_process_waiting()` or `_evaluate_output()`. `playback.get_node_input_value(id, port)` does the same from outside, for a debug display.

## Subgraphs

A [FlowSubgraphNode](Class-FlowSubgraphNode) runs its `graph` from that graph's start node, with the same blackboard (declared variables of the inner graph are added). When the inner graph ends, the playback returns to the subgraph node. Add names to `exit_names` to give the node one extra flow output per name; if the inner graph ends at a [FlowEndNode](Class-FlowEndNode) whose `end_name` is one of them, the outer graph continues through that output, otherwise through `out`. `node_entered` is emitted for the nodes of the inner graph too; `get_graph_stack_depth()` and `get_current_graph()` tell where you are.

**GDScript**
```gdscript
var shop := FlowSubgraphNode.new()
shop.graph = preload("res://graphs/shop.tres")
shop.exit_names = PackedStringArray(["bought", "left"])   # inner End nodes named "bought" / "left"
var shop_id := graph.add_node(shop)
graph.connect_nodes(shop_id, "bought", thanks_id, "in")
graph.connect_nodes(shop_id, "left", farewell_id, "in")
```

**C#**
```csharp
var shop = new FlowSubgraphNode
{
    Graph = GD.Load<FlowGraph>("res://graphs/shop.tres"),
    ExitNames = ["bought", "left"],
};
int shopId = graph.AddNode(shop);
graph.ConnectNodes(shopId, "bought", thanksId, "in");
graph.ConnectNodes(shopId, "left", farewellId, "in");
```

**C++ (GDExtension)**
```cpp
Ref<FlowSubgraphNode> shop;
shop.instantiate();
shop->set_graph(ResourceLoader::get_singleton()->load("res://graphs/shop.tres"));
shop->set_exit_names(PackedStringArray({ "bought", "left" }));
int shop_id = graph->add_node(shop);
graph->connect_nodes(shop_id, "bought", thanks_id, "in");
graph->connect_nodes(shop_id, "left", farewell_id, "in");
```

## Custom node types

On top of the editor-facing virtuals from [Flow Graphs](Flow-Graphs), a node type overrides runtime virtuals. All take the playback and are `const`: a node resource is shared data, so per-run values go to `playback.set_node_memory()` / `get_node_memory()` (stored per graph level and saved in the [FlowGraphState](Class-FlowGraphState)).

| Virtual | Default | Purpose |
|---|---|---|
| `_enter(playback) -> EnterResult` | `ENTER_RESULT_CONTINUE` | Do the node's work. Return `CONTINUE`, `WAIT` or `END`. |
| `_choose_exit(playback) -> StringName` | first flow output | The flow output to leave through (after `CONTINUE` or `advance()`). |
| `_exit(playback)` | nothing | Clean up when the node is left. |
| `_get_available_exits(playback) -> Array[FlowExit]` | one per flow output | Labelled and enabled exits for `get_available_exits()` / `choose()`. |
| `_evaluate_output(playback, port) -> Variant` | default value of the port | The value of a data output, computed on each read. |
| `_process_waiting(playback, delta) -> bool` | not used | Return `true` when the wait is over. Defining it makes the player process. |

The enum is `FlowGraphPlayback.EnterResult` (`ENTER_RESULT_CONTINUE`, `ENTER_RESULT_WAIT`, `ENTER_RESULT_END`). A script override replaces the built-in behavior of the node type. `get_node_memory()` and `set_node_memory()` work only inside these virtuals. Unconnected data inputs give `null`, so a node like `AddNode` below needs both inputs connected.

**GDScript** (a data node, and a node that branches on a variable)
```gdscript
class_name AddNode
extends FlowNode

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_data("a", TYPE_INT), FlowPort.create_data("b", TYPE_INT)]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_data("sum", TYPE_INT)]

func _evaluate_output(playback: FlowGraphPlayback, port: StringName) -> Variant:
	return playback.get_input_value("a") + playback.get_input_value("b")
```
```gdscript
class_name ItemCheckNode
extends FlowNode

@export var item: StringName

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("in")]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("yes"), FlowPort.create_flow("no")]

func _choose_exit(playback: FlowGraphPlayback) -> StringName:
	return &"yes" if playback.get_variable("items").has(item) else &"no"
```

**C#**
```csharp
[GlobalClass]
public partial class AddNode : FlowNode
{
    public override Godot.Collections.Array<FlowPort> _GetInputPorts() => [
        FlowPort.CreateData("a", Variant.Type.Int),
        FlowPort.CreateData("b", Variant.Type.Int),
    ];

    public override Godot.Collections.Array<FlowPort> _GetOutputPorts() => [FlowPort.CreateData("sum", Variant.Type.Int)];

    public override Variant _EvaluateOutput(FlowGraphPlayback playback, StringName port)
    {
        return (long)playback.GetInputValue("a") + (long)playback.GetInputValue("b");
    }
}

[GlobalClass]
public partial class ItemCheckNode : FlowNode
{
    [Export] public StringName Item { get; set; }

    public override Godot.Collections.Array<FlowPort> _GetInputPorts() => [FlowPort.CreateFlow("in")];
    public override Godot.Collections.Array<FlowPort> _GetOutputPorts() => [FlowPort.CreateFlow("yes"), FlowPort.CreateFlow("no")];

    public override StringName _ChooseExit(FlowGraphPlayback playback)
    {
        var items = (Godot.Collections.Array)playback.GetVariable("items");
        return items.Contains(Item) ? "yes" : "no";
    }
}
```

**C++ (GDExtension)**
```cpp
class AddNode : public FlowNode {
	GDCLASS(AddNode, FlowNode);

protected:
	static void _bind_methods() {}

public:
	TypedArray<FlowPort> _get_input_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_data("a", Variant::INT));
		ports.push_back(FlowPort::create_data("b", Variant::INT));
		return ports;
	}

	TypedArray<FlowPort> _get_output_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_data("sum", Variant::INT));
		return ports;
	}

	Variant _evaluate_output(const Ref<FlowGraphPlayback> &p_playback, const StringName &p_port) const override {
		return int64_t(p_playback->get_input_value("a")) + int64_t(p_playback->get_input_value("b"));
	}
};
```

A node that waits for time:

**GDScript**
```gdscript
func _enter(playback: FlowGraphPlayback) -> FlowGraphPlayback.EnterResult:
	playback.set_node_memory(0.0)
	return FlowGraphPlayback.ENTER_RESULT_WAIT

func _process_waiting(playback: FlowGraphPlayback, delta: float) -> bool:
	var elapsed: float = playback.get_node_memory() + delta
	playback.set_node_memory(elapsed)
	return elapsed >= 3.0
```

**C#**
```csharp
public override FlowGraphPlayback.EnterResult _Enter(FlowGraphPlayback playback)
{
    playback.SetNodeMemory(0.0);
    return FlowGraphPlayback.EnterResult.Wait;
}

public override bool _ProcessWaiting(FlowGraphPlayback playback, double delta)
{
    double elapsed = (double)playback.GetNodeMemory() + delta;
    playback.SetNodeMemory(elapsed);
    return elapsed >= 3.0;
}
```

**C++ (GDExtension)**
```cpp
FlowGraphPlayback::EnterResult _enter(const Ref<FlowGraphPlayback> &p_playback) const override {
	p_playback->set_node_memory(0.0);
	return FlowGraphPlayback::ENTER_RESULT_WAIT;
}

bool _process_waiting(const Ref<FlowGraphPlayback> &p_playback, double p_delta) const override {
	double elapsed = double(p_playback->get_node_memory()) + p_delta;
	p_playback->set_node_memory(elapsed);
	return elapsed >= 3.0;
}
```

## Save and restore

`get_state()` returns a [FlowGraphState](Class-FlowGraphState) (a `Resource`): graph path, current node per graph level, node memory, history, variables and the waiting flag. `set_state()` loads the graph (from the saved path, a `uid://` when the graph has one, unless the playback already has it), restores the levels and waits again, or enters the current node again if the state was taken between two nodes. A wait keeps its elapsed time because it lives in the node memory. A graph built in code has no path: the state is restored onto the graph the playback already plays.

**GDScript**
```gdscript
ResourceSaver.save(playback.get_state(), "user://flow_state.tres")
# ...
playback.set_state(load("user://flow_state.tres"))
```

**C#**
```csharp
ResourceSaver.Save(playback.GetState(), "user://flow_state.tres");
// ...
playback.SetState(GD.Load<FlowGraphState>("user://flow_state.tres"));
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(playback->get_state(), "user://flow_state.tres");
// ...
playback->set_state(ResourceLoader::get_singleton()->load("user://flow_state.tres"));
```

`set_state()` returns `ERR_CANT_OPEN` if the graph can't be loaded, `ERR_INVALID_DATA` if the state names a node the graph no longer has, and `ERR_FILE_UNRECOGNIZED` for a state from a newer engine. Signal connections of a waiting node are not saved; reconnect them in a handler of `node_waiting`.

## Player processing modes

| `callback_mode_process` | Effect |
|---|---|
| `CALLBACK_MODE_PROCESS_IDLE` (default) | Time-based waits advance in the idle frame. |
| `CALLBACK_MODE_PROCESS_PHYSICS` | Time-based waits advance in the physics frame. |
| `CALLBACK_MODE_PROCESS_MANUAL` | Nothing runs by itself; call `get_playback().process(delta)`. Useful for cutscenes with their own clock or for tests. |

The player processes only while the current node waits through `_process_waiting()`; an idle, finished or signal-waiting player does no work per frame. Pausing follows `process_mode`. The player does not process in the editor.

## Guards and limits

| Property | Default | Stops |
|---|---|---|
| `max_steps_per_advance` | 1024 | A flow loop without a waiting node (nodes entered per call). |
| `max_data_depth` | 256 | Data pulls that nest too deep or loop (protects the stack on Web). |
| `max_subgraph_depth` | 64 | Subgraphs that contain themselves. |

Exceeding a limit prints an error, stops the playback (`stopped`) and returns `ERR_CYCLIC_LINK` from the call that caused it.

## Further

### Reference

| Call | Does |
|---|---|
| `start(graph, from_id)`, `stop()`, `process(delta)` | Run control. |
| `advance()`, `advance_to_exit(port)`, `get_available_exits()`, `choose(index)` | Leave a waiting node. |
| `travel(id, mode)`, `get_travel_path(id)` | Jump to a node. |
| `is_playing()`, `is_waiting()`, `get_current_node_id()`, `get_current_node()`, `get_current_graph()`, `get_graph_stack_depth()`, `get_history()` | Where the playback is. |
| `get_variable()`, `set_variable()`, `has_variable()`, `blackboard` | Variables. |
| `get_input_value()`, `get_node_input_value()`, `get_node_memory()`, `set_node_memory()`, `emit_event()` | For node implementations. |
| `get_state()`, `set_state()` | Savegames. |

### Platforms

Windows, Linux, macOS, Android, iOS and Web. The playback is synchronous, with no threads and no file access except `set_state()` loading the graph through `ResourceLoader`, so it works in single-threaded Web exports. Flow stepping is iterative (no recursion per node); only data pulls recurse, up to `max_data_depth`. An idle player costs nothing per frame.

### Limitations

- A playback and its nodes belong to one thread.
- Waiting nodes' signal connections are not saved (see above).
- `travel()` works inside the current graph level; it does not enter or leave subgraphs.
- A custom node that returns an exit port that does not exist (or has no connection) ends the graph like a dead end.

- Previous: [Flow Graph Editor](Flow-Graph-Editor) · Next: [Dialogue Graphs](Dialogue-Graphs)

Issue: #256

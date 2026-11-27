# Flow graphs

Describe dialogues, quests, tutorials and scripted sequences as data. A `FlowGraph` is a resource that holds nodes with typed ports and the connections between them. Flow connections carry the execution, data connections carry values. This guide is the data model: building, validating and saving graphs. Editing, running, dialogues, text formats and debugging are separate guides; the links in the series line above lead through them in that order.

*Flow graph series:* **Flow Graphs** > [Flow Graph Editor](Flow-Graph-Editor) > [Flow Graph Playback](Flow-Graph-Playback) > [Dialogue Graphs](Dialogue-Graphs) > [Flow Graph Formats](Flow-Graph-Formats) > [Flow Graph Debugger](Flow-Graph-Debugger)

To follow along, open the folder `flow-graphs/` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project): its scene `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/flow_graph.tres` is a saved graph with the custom node type of [Write your own node type](#write-your-own-node-type).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Inspector](#inspector)<br>
3\. [Build a graph in code](#build-a-graph-in-code)<br>
4\. [Ports and connections](#ports-and-connections)<br>
5\. [Data connections and variables](#data-connections-and-variables)<br>
6\. [Write your own node type](#write-your-own-node-type)<br>
7\. [Validate a graph](#validate-a-graph)<br>
8\. [Save, load and copy](#save-load-and-copy)<br>
9\. [Further](#further)<br>
&emsp;9.1\. [Reference](#reference)<br>
&emsp;9.2\. [Platforms](#platforms)<br>
&emsp;9.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A [FlowGraph](Class-FlowGraph) owns [FlowNode](Class-FlowNode) resources. Every node has input and output [FlowPort](Class-FlowPort)s, named and either `flow` or `data`. `add_node()` returns the **node id**; ids belong to the graph and are never reused, so a saved id stays valid. A node belongs to one graph at a time. The first [FlowStartNode](Class-FlowStartNode) you add becomes the start of the graph.

`connect_nodes()` joins an output port to an input port and refuses connections that can't work (see [Ports and connections](#ports-and-connections)). Built-in node types: [FlowStartNode](Class-FlowStartNode), [FlowEndNode](Class-FlowEndNode), [FlowBranchNode](Class-FlowBranchNode), [FlowExpressionNode](Class-FlowExpressionNode), [FlowGetVariableNode](Class-FlowGetVariableNode), [FlowSetVariableNode](Class-FlowSetVariableNode), [FlowEmitEventNode](Class-FlowEmitEventNode), [FlowSubgraphNode](Class-FlowSubgraphNode) and [FlowWaitNode](Class-FlowWaitNode). Other classes: [FlowConnection](Class-FlowConnection), [FlowFrame](Class-FlowFrame), [FlowVariable](Class-FlowVariable), [FlowBlackboard](Class-FlowBlackboard), [FlowGraphValidation](Class-FlowGraphValidation).

## Inspector

`variables` and `start_node_id` are shown in the Inspector. The storage of the graph (`node_ids`, `nodes`, `connections`, `frames`, `next_node_id`) is hidden: it is saved, but meant to be edited through the methods below or in the [graph editor](Flow-Graph-Editor). Nodes are resources with their own properties, for example the `seconds` of a `FlowWaitNode`.

Selecting a graph `.tres` shows the button **Open Graph Editor** above these two properties.

![Inspector of a FlowGraph: Open Graph Editor button, Variables with one FlowVariable and Start Node ID](images/Flow-Graphs/insp-flow-graph.png)

## Build a graph in code

**GDScript**
```gdscript
var graph := FlowGraph.new()
var start := graph.add_node(FlowStartNode.new(), Vector2(0, 0))

var wait := FlowWaitNode.new()
wait.seconds = 2.0
var wait_id := graph.add_node(wait, Vector2(200, 0))

var end := graph.add_node(FlowEndNode.new(), Vector2(400, 0))

graph.connect_nodes(start, "out", wait_id, "in")
graph.connect_nodes(wait_id, "out", end, "in")
print(graph.validate().is_valid()) # true
```

**C#**
```csharp
var graph = new FlowGraph();
int start = graph.AddNode(new FlowStartNode(), new Vector2(0, 0));

var wait = new FlowWaitNode { Seconds = 2.0 };
int waitId = graph.AddNode(wait, new Vector2(200, 0));

int end = graph.AddNode(new FlowEndNode(), new Vector2(400, 0));

graph.ConnectNodes(start, "out", waitId, "in");
graph.ConnectNodes(waitId, "out", end, "in");
GD.Print(graph.Validate().IsValid()); // True
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraph> graph;
graph.instantiate();

Ref<FlowStartNode> start_node;
start_node.instantiate();
int start = graph->add_node(start_node, Vector2(0, 0));

Ref<FlowWaitNode> wait;
wait.instantiate();
wait->set_seconds(2.0);
int wait_id = graph->add_node(wait, Vector2(200, 0));

Ref<FlowEndNode> end_node;
end_node.instantiate();
int end = graph->add_node(end_node, Vector2(400, 0));

graph->connect_nodes(start, "out", wait_id, "in");
graph->connect_nodes(wait_id, "out", end, "in");
UtilityFunctions::print(graph->validate()->is_valid()); // true
```

The position argument of `add_node()` is stored in `FlowNode.editor_position` and only matters for the editor. `remove_node()` removes the node with its connections and frees its id for good.

## Ports and connections

The built-in nodes use these ports:

| Node | Inputs | Outputs |
|---|---|---|
| `FlowStartNode` | | flow `out` |
| `FlowEndNode` | flow `in` | |
| `FlowBranchNode` | flow `in`, data `condition` (bool) | flow `true`, flow `false` |
| `FlowExpressionNode` | one data input per name in `input_names` | data `result` |
| `FlowGetVariableNode` | | data `value` |
| `FlowSetVariableNode` | flow `in`, data `value` | flow `out` |
| `FlowEmitEventNode` | flow `in` | flow `out` |
| `FlowSubgraphNode` | flow `in` | flow `out` |
| `FlowWaitNode` | flow `in` | flow `out` |

`connect_nodes(from_id, from_port, to_id, to_port)` returns an `Error`:

| Result | When |
|---|---|
| `OK` | The connection was made. |
| `ERR_DOES_NOT_EXIST` | A node id or a port name is unknown. |
| `ERR_INVALID_PARAMETER` | Both ends are the same node, a flow port meets a data port, or the data types don't fit (equal types, `Variant`-typed "any" ports, and `int` into `float` fit). |
| `ERR_ALREADY_IN_USE` | The flow output or the data input already has a connection (this includes connecting the same ports twice). |

`can_connect_nodes()` answers the same question without an error message. `get_connections()`, `get_output_connections(id)` and `get_input_connections(id)` return `FlowConnection` snapshots; `find_flow_path(from_id, to_id)` returns the ids along the shortest flow path.

**GDScript**
```gdscript
if graph.can_connect_nodes(a, "out", b, "in"):
	graph.connect_nodes(a, "out", b, "in")
for connection in graph.get_output_connections(a):
	print(connection.to_node_id, ".", connection.to_port)
```

**C#**
```csharp
if (graph.CanConnectNodes(a, "out", b, "in"))
{
    graph.ConnectNodes(a, "out", b, "in");
}
foreach (FlowConnection connection in graph.GetOutputConnections(a))
{
    GD.Print(connection.ToNodeId, ".", connection.ToPort);
}
```

**C++ (GDExtension)**
```cpp
if (graph->can_connect_nodes(a, "out", b, "in")) {
	graph->connect_nodes(a, "out", b, "in");
}
TypedArray<FlowConnection> connections = graph->get_output_connections(a);
for (int i = 0; i < connections.size(); i++) {
	Ref<FlowConnection> connection = connections[i];
	UtilityFunctions::print(connection->get_to_node_id(), ".", connection->get_to_port());
}
```

## Data connections and variables

A data output feeds data inputs. An input takes one connection, an output may feed many inputs. Declare the variables of a graph as `FlowVariable`s; `FlowGetVariableNode` and `FlowSetVariableNode` use their names, and a `FlowBlackboard` holds the values while a graph runs.

**GDScript**
```gdscript
var gold := FlowVariable.new()
gold.name = &"gold"
gold.type = TYPE_INT
gold.default_value = 50
graph.variables = [gold]

var get_gold := FlowGetVariableNode.new()
get_gold.variable_name = &"gold"
var get_id := graph.add_node(get_gold)

var check := FlowExpressionNode.new()
check.input_names = PackedStringArray(["gold"])
check.expression = "gold >= 100"
check.result_type = TYPE_BOOL
var check_id := graph.add_node(check)
graph.connect_nodes(get_id, "value", check_id, "gold")

var branch_id := graph.add_node(FlowBranchNode.new())
graph.connect_nodes(check_id, "result", branch_id, "condition")
```

**C#**
```csharp
var gold = new FlowVariable { Name = "gold", Type = Variant.Type.Int, DefaultValue = 50 };
graph.Variables = [gold];

var getGold = new FlowGetVariableNode { VariableName = "gold" };
int getId = graph.AddNode(getGold);

var check = new FlowExpressionNode
{
    InputNames = ["gold"],
    Expression = "gold >= 100",
    ResultType = Variant.Type.Bool,
};
int checkId = graph.AddNode(check);
graph.ConnectNodes(getId, "value", checkId, "gold");

int branchId = graph.AddNode(new FlowBranchNode());
graph.ConnectNodes(checkId, "result", branchId, "condition");
```

**C++ (GDExtension)**
```cpp
Ref<FlowVariable> gold;
gold.instantiate();
gold->set_variable_name("gold");
gold->set_variable_type(Variant::INT);
gold->set_default_value(50);
TypedArray<FlowVariable> variables;
variables.push_back(gold);
graph->set_variables(variables);

Ref<FlowGetVariableNode> get_gold;
get_gold.instantiate();
get_gold->set_variable_name("gold");
int get_id = graph->add_node(get_gold);

Ref<FlowExpressionNode> check;
check.instantiate();
check->set_input_names(PackedStringArray({ "gold" }));
check->set_expression("gold >= 100");
check->set_result_type(Variant::BOOL);
int check_id = graph->add_node(check);
graph->connect_nodes(get_id, "value", check_id, "gold");

Ref<FlowBranchNode> branch;
branch.instantiate();
int branch_id = graph->add_node(branch);
graph->connect_nodes(check_id, "result", branch_id, "condition");
```

Ports of type "any" (`TYPE_NIL`, the default `result_type` of an expression) fit every type; a typed port only takes its own type, and `int` fits into `float`.

## Write your own node type

Extend `FlowNode` and override the virtual methods you need: `_get_input_ports()`, `_get_output_ports()`, `_get_title()`, `_get_category()`, `_get_configuration_warnings()`, `_get_inline_properties()` and `_get_translatable_strings()`. Properties of your node are saved with the graph. Call `notify_ports_changed()` when a property changes the ports.

**GDScript**
```gdscript
@tool
class_name HasItemNode
extends FlowNode

@export var item: StringName:
	set(value):
		item = value
		notify_ports_changed()

func _get_input_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("in")]

func _get_output_ports() -> Array[FlowPort]:
	return [FlowPort.create_flow("yes"), FlowPort.create_flow("no")]

func _get_category() -> String:
	return "Inventory"

func _get_configuration_warnings() -> PackedStringArray:
	return PackedStringArray(["No item is set."]) if item.is_empty() else PackedStringArray()
```

**C#**
```csharp
[Tool, GlobalClass]
public partial class HasItemNode : FlowNode
{
    [Export] public StringName Item { get; set; }

    public override Godot.Collections.Array<FlowPort> _GetInputPorts()
    {
        return new Godot.Collections.Array<FlowPort> { FlowPort.CreateFlow("in") };
    }

    public override Godot.Collections.Array<FlowPort> _GetOutputPorts()
    {
        return new Godot.Collections.Array<FlowPort>
        {
            FlowPort.CreateFlow("yes"),
            FlowPort.CreateFlow("no"),
        };
    }

    public override string _GetCategory() => "Inventory";

    public override string[] _GetConfigurationWarnings()
    {
        return Item == null || Item.IsEmpty ? ["No item is set."] : [];
    }
}
```

**C++ (GDExtension)**
```cpp
class HasItemNode : public FlowNode {
	GDCLASS(HasItemNode, FlowNode);

	StringName item;

protected:
	static void _bind_methods() {
		ClassDB::bind_method(D_METHOD("set_item", "item"), &HasItemNode::set_item);
		ClassDB::bind_method(D_METHOD("get_item"), &HasItemNode::get_item);
		ADD_PROPERTY(PropertyInfo(Variant::STRING_NAME, "item"), "set_item", "get_item");
	}

public:
	void set_item(const StringName &p_item) { item = p_item; notify_ports_changed(); }
	StringName get_item() const { return item; }

	TypedArray<FlowPort> _get_input_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_flow("in"));
		return ports;
	}

	TypedArray<FlowPort> _get_output_ports() const override {
		TypedArray<FlowPort> ports;
		ports.push_back(FlowPort::create_flow("yes"));
		ports.push_back(FlowPort::create_flow("no"));
		return ports;
	}

	String _get_category() const override { return "Inventory"; }
};
```

Register the C++ class with `GDREGISTER_CLASS(HasItemNode)`. `@tool` and `[Tool]` let the [Flow Graph Editor](Flow-Graph-Editor#your-own-node-types-in-the-editor) show the ports of your node. A script that overrides `_get_input_ports()` replaces the ports of a built-in node type. Ports are cached per node, so return the same names every time unless you call `notify_ports_changed()`. Port names must be unique among the inputs and among the outputs of one node.

## Validate a graph

`validate()` returns a `FlowGraphValidation`. It reports a missing start node, unreachable nodes, unknown ports, type mismatches, flow outputs used twice, undeclared variables, cycles of data connections and the configuration warnings of nodes. `connect_nodes()` already refuses most of these, so they show up in files that were edited by hand or whose node types changed.

**GDScript**
```gdscript
var validation := graph.validate()
for i in validation.get_issue_count():
	var kind := validation.get_issue_kind(i)
	print(kind == FlowGraphValidation.ISSUE_KIND_UNREACHABLE_NODE, " ", validation.get_issue_message(i))
```

**C#**
```csharp
FlowGraphValidation validation = graph.Validate();
for (int i = 0; i < validation.GetIssueCount(); i++)
{
    var kind = validation.GetIssueKind(i);
    GD.Print(kind == FlowGraphValidation.IssueKind.UnreachableNode, " ", validation.GetIssueMessage(i));
}
```

**C++ (GDExtension)**
```cpp
Ref<FlowGraphValidation> validation = graph->validate();
for (int i = 0; i < validation->get_issue_count(); i++) {
	FlowGraphValidation::IssueKind kind = validation->get_issue_kind(i);
	UtilityFunctions::print(kind == FlowGraphValidation::ISSUE_KIND_UNREACHABLE_NODE, " ", validation->get_issue_message(i));
}
```

`get_issues_for_node(id)` lists the issues of one node, for example to color it in an editor.

## Save, load and copy

A graph is a resource: save it as `.tres` (text) or `.res` (binary) with `ResourceSaver`, or as JSON with `ResourceTextSerializer`. Node ids and the next free id are saved, so ids stay unique after loading.

**GDScript**
```gdscript
ResourceSaver.save(graph, "res://graphs/intro.tres")
var loaded := load("res://graphs/intro.tres") as FlowGraph

var json := ResourceTextSerializer.serialize(graph, ResourceTextSerializer.FORMAT_JSON)
var from_json := ResourceTextSerializer.deserialize(json, ResourceTextSerializer.FORMAT_JSON) as FlowGraph

var copy: FlowGraph = graph.duplicate(true)
```

**C#**
```csharp
ResourceSaver.Save(graph, "res://graphs/intro.tres");
var loaded = GD.Load<FlowGraph>("res://graphs/intro.tres");

string json = ResourceTextSerializer.Serialize(graph, ResourceTextSerializer.Format.Json);
var fromJson = ResourceTextSerializer.Deserialize(json, ResourceTextSerializer.Format.Json) as FlowGraph;

var copy = (FlowGraph)graph.Duplicate(true);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(graph, "res://graphs/intro.tres");
Ref<FlowGraph> loaded = ResourceLoader::get_singleton()->load("res://graphs/intro.tres");

String json = ResourceTextSerializer::get_singleton()->serialize(graph, ResourceTextSerializer::FORMAT_JSON);
Ref<FlowGraph> from_json = ResourceTextSerializer::get_singleton()->deserialize(json, ResourceTextSerializer::FORMAT_JSON);

Ref<FlowGraph> copy = graph->duplicate(true);
```

A shallow `duplicate()` shares the node objects with the original, so a change to a node shows in both graphs. Use `duplicate(true)` to copy a graph with its own nodes.

## Further

### Reference

| Call | Does |
|---|---|
| `add_node(node, position)` / `remove_node(id)` | Adds a node and returns its id (`NODE_ID_NONE` on failure) / removes it with its connections. |
| `get_node(id)`, `has_node(id)`, `find_node_id(node)`, `node_ids` | Look up nodes and ids. |
| `connect_nodes()`, `disconnect_nodes()`, `can_connect_nodes()`, `is_nodes_connected()` | Edit and test connections. |
| `get_connections()`, `get_output_connections(id)`, `get_input_connections(id)`, `find_flow_path()` | Read connections. |
| `validate()` | `FlowGraphValidation` with all issues. |
| `get_translatable_strings()` | Translatable texts of all nodes. |
| `node_added`, `node_removed`, `connections_changed` | Signals of the graph. |

### Platforms

All platforms: Windows, Linux, macOS, Android, iOS and Web. A graph is plain data, with no threads and no file access of its own, so it works in single-threaded Web exports and in the PCK like any resource. The module can be left out of a build with `module_flow_graph_enabled=no`.

### Limitations

- Graph edits belong to one thread; indexes are built lazily and dropped on every change.
- `connect_nodes()` allows data cycles; only `validate()` reports them.
- `start_node_id` is not checked when it is set; `validate()` reports an id that is not a node.
- Deleting or changing a port of a node does not remove the connections that use it; `validate()` reports them as unknown ports.

- Next: [Flow Graph Editor](Flow-Graph-Editor)

Issues: #255

# FlowConnection

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A read-only view of one connection of a [FlowGraph](Class-FlowGraph).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [from_node_id](#from_node_id)<br>
&emsp;3.2\. [from_port](#from_port)<br>
&emsp;3.3\. [kind](#kind)<br>
&emsp;3.4\. [to_node_id](#to_node_id)<br>
&emsp;3.5\. [to_port](#to_port)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowConnection` names the two ends of a connection: the output port of one node and the input port of another node. The graph creates these objects on demand in [`FlowGraph.get_connections()`](Class-FlowGraph#get_connections), [`FlowGraph.get_output_connections()`](Class-FlowGraph#get_output_connections) and [`FlowGraph.get_input_connections()`](Class-FlowGraph#get_input_connections). They are snapshots: changing one is not possible, and a later change of the graph is not reflected in an object you already hold.

Create connections with [`FlowGraph.connect_nodes()`](Class-FlowGraph#connect_nodes) and remove them with [`FlowGraph.disconnect_nodes()`](Class-FlowGraph#disconnect_nodes).

**C++ (GDExtension)**
```cpp
TypedArray<FlowConnection> connections = graph->get_output_connections(node_id);
for (int i = 0; i < connections.size(); i++) {
	Ref<FlowConnection> connection = connections[i];
	UtilityFunctions::print(connection->get_from_node_id(), ".", connection->get_from_port(), " -> ", connection->get_to_node_id(), ".", connection->get_to_port());
}
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [from_node_id](#from_node_id) | `-1` |
| 0.1.0 | `StringName` | [from_port](#from_port) | `&""` |
| 0.1.0 | `FlowPort.PortKind` | [kind](#kind) | `0` |
| 0.1.0 | `int` | [to_node_id](#to_node_id) | `-1` |
| 0.1.0 | `StringName` | [to_port](#to_port) | `&""` |

## Property Descriptions


### from_node_id
`int` **from_node_id** = `-1`
- `int get_from_node_id()`

The id of the node whose output port is the source of the connection.

### from_port
`StringName` **from_port** = `&""`
- `StringName get_from_port()`

The name of the output port on the source node.

### kind
`FlowPort.PortKind` **kind** = `0`
- `FlowPort.PortKind get_kind()`

Whether the connection carries the execution (`FlowPort.PORT_KIND_FLOW`) or a value (`FlowPort.PORT_KIND_DATA`). It is the kind of the source port.

### to_node_id
`int` **to_node_id** = `-1`
- `int get_to_node_id()`

The id of the node whose input port is the target of the connection.

### to_port
`StringName` **to_port** = `&""`
- `StringName get_to_port()`

The name of the input port on the target node.

## Example

**GDScript**
```gdscript
for connection in graph.get_output_connections(node_id):
	print("%d.%s -> %d.%s" % [connection.from_node_id, connection.from_port, connection.to_node_id, connection.to_port])
```

**C#**
```csharp
foreach (FlowConnection connection in graph.GetOutputConnections(nodeId))
{
    GD.Print($"{connection.FromNodeId}.{connection.FromPort} -> {connection.ToNodeId}.{connection.ToPort}");
}
```

## Guides

- [Guide: Flow Graphs](Flow-Graphs)

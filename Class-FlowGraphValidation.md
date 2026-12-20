# FlowGraphValidation

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#255](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/255)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The result of [`FlowGraph.validate()`](Class-FlowGraph#validate): a list of issues.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum IssueKind](#enum-issuekind)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [get_issue_count](#get_issue_count)<br>
&emsp;4.2\. [get_issue_kind](#get_issue_kind)<br>
&emsp;4.3\. [get_issue_message](#get_issue_message)<br>
&emsp;4.4\. [get_issue_node_id](#get_issue_node_id)<br>
&emsp;4.5\. [get_issues_for_node](#get_issues_for_node)<br>
&emsp;4.6\. [is_valid](#is_valid)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


A `FlowGraphValidation` lists the problems that [`FlowGraph.validate()`](Class-FlowGraph#validate) found. Each issue has a kind (`IssueKind`), the id of the node it is about and a message. Issues that are not about one node, such as a missing start node, use `FlowGraph.NODE_ID_NONE` as node id. The object is a snapshot and does not change when the graph changes.

`is_valid()` is `true` if there are no issues at all. Warnings of nodes (`ISSUE_KIND_NODE_WARNING`) count as issues too.

**C++ (GDExtension)**
```cpp
Ref<FlowGraphValidation> validation = graph->validate();
if (!validation->is_valid()) {
	for (int i = 0; i < validation->get_issue_count(); i++) {
		UtilityFunctions::print(validation->get_issue_node_id(i), ": ", validation->get_issue_message(i));
	}
}
```

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `int` | [get_issue_count](#get_issue_count)() const |
| 0.1.0 | `IssueKind` | [get_issue_kind](#get_issue_kind)(index: `int`) const |
| 0.1.0 | `String` | [get_issue_message](#get_issue_message)(index: `int`) const |
| 0.1.0 | `int` | [get_issue_node_id](#get_issue_node_id)(index: `int`) const |
| 0.1.0 | `PackedInt32Array` | [get_issues_for_node](#get_issues_for_node)(node_id: `int`) const |
| 0.1.0 | `bool` | [is_valid](#is_valid)() const |

## Enumerations


### enum IssueKind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `ISSUE_KIND_MISSING_START` | 0 | [`FlowGraph.start_node_id`](Class-FlowGraph#start_node_id) is not the id of a node of the graph. The node id of the issue is `FlowGraph.NODE_ID_NONE`. |
| 0.1.0 | `ISSUE_KIND_UNREACHABLE_NODE` | 1 | The node can't be reached from the start node: not by flow connections, and not as a data source of a reached node. Not reported when the start node is missing. |
| 0.1.0 | `ISSUE_KIND_TYPE_MISMATCH` | 2 | A connection joins a flow port and a data port, or two data ports whose types don't fit. The node id is the target node. [`FlowGraph.connect_nodes()`](Class-FlowGraph#connect_nodes) refuses such connections, so this only appears in hand-edited or damaged files. |
| 0.1.0 | `ISSUE_KIND_UNKNOWN_PORT` | 3 | A connection uses a node or port that does not exist, for example after a node type changed its ports. |
| 0.1.0 | `ISSUE_KIND_MULTIPLE_FLOW_OUTPUTS` | 4 | A flow output has more than one connection. [`FlowGraph.connect_nodes()`](Class-FlowGraph#connect_nodes) refuses this, so it only appears in hand-edited or damaged files. |
| 0.1.0 | `ISSUE_KIND_UNDECLARED_VARIABLE` | 5 | A [FlowVariableNode](Class-FlowVariableNode) names a variable that is not in [`FlowGraph.variables`](Class-FlowGraph#variables). Nodes without a variable name are reported by their own warning instead. |
| 0.1.0 | `ISSUE_KIND_DATA_CYCLE` | 6 | The node is part of a cycle of data connections, so its inputs can never be evaluated. Nodes that are only fed by a cycle are not reported. |
| 0.1.0 | `ISSUE_KIND_NODE_WARNING` | 7 | A node reports a configuration warning, see [`FlowNode.get_configuration_warnings()`](Class-FlowNode#get_configuration_warnings). |
| 0.1.0 | `ISSUE_KIND_MAX` | 8 | Represents the size of the `IssueKind` enum. |

## Method Descriptions


### get_issue_count
`int` **get_issue_count**() const

Returns the number of issues.

### get_issue_kind
`IssueKind` **get_issue_kind**(index: `int`) const

Returns the kind of the issue at `index`. Returns `ISSUE_KIND_MAX` and prints an error if `index` is out of range.

### get_issue_message
`String` **get_issue_message**(index: `int`) const

Returns the human-readable, translatable message of the issue at `index`. Returns an empty string and prints an error if `index` is out of range.

### get_issue_node_id
`int` **get_issue_node_id**(index: `int`) const

Returns the id of the node the issue at `index` is about, or `FlowGraph.NODE_ID_NONE` if it is about the graph. Prints an error and returns `FlowGraph.NODE_ID_NONE` if `index` is out of range.

### get_issues_for_node
`PackedInt32Array` **get_issues_for_node**(node_id: `int`) const

Returns the indices of all issues about the node `node_id`, to use with `get_issue_kind()` and `get_issue_message()`. Use it to mark a node in an editor.

### is_valid
`bool` **is_valid**() const

Returns `true` if there are no issues.

## Example

**GDScript**
```gdscript
var validation := graph.validate()
if not validation.is_valid():
	for i in validation.get_issue_count():
		print(validation.get_issue_node_id(i), ": ", validation.get_issue_message(i))
```

**C#**
```csharp
FlowGraphValidation validation = graph.Validate();
if (!validation.IsValid())
{
    for (int i = 0; i < validation.GetIssueCount(); i++)
    {
        GD.Print(validation.GetIssueNodeId(i), ": ", validation.GetIssueMessage(i));
    }
}
```

## Guides

- [Flow graph editor](Flow-Graph-Editor)
- [Guide: Flow Graphs](Flow-Graphs)

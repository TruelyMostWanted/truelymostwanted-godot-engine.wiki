# AudioStreamTransitionArea2D

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010)

**Inherits:** [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) < [CollisionObject2D](https://docs.godotengine.org/en/stable/classes/class_collisionobject2d.html) < [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

A 2D area that changes the streams of audio players when bodies walk in or out.

**Not to be confused with:**
- [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D): the same node for 3D. Its page holds the full text.
- [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) with `audio_bus_override`: sends the sound of the 2D players inside to another bus. It never changes a stream.
- [AudioStreamTransition](Class-AudioStreamTransition): the file that says how a change sounds. This node says where and when it starts.
- `transition_to()` of [AudioStreamPlayer](Class-AudioStreamPlayer#transition_to): the call that runs one change. This node makes that call for you.
- [AudioStreamInteractive](https://docs.godotengine.org/en/stable/classes/class_audiostreaminteractive.html): one stream that changes its clips on the beat, started by a script.
- [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D) ([#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)): changes the environment of a place, not its sound. It uses the same trigger.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Action](#enum-action)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [enter_change_count](#enter_change_count)<br>
&emsp;6.2\. [exit_change_count](#exit_change_count)<br>
&emsp;6.3\. [required_bodies](#required_bodies)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_enter_change_action](#get_enter_change_action)<br>
&emsp;7.2\. [get_enter_change_players](#get_enter_change_players)<br>
&emsp;7.3\. [get_enter_change_stream](#get_enter_change_stream)<br>
&emsp;7.4\. [get_enter_change_transition](#get_enter_change_transition)<br>
&emsp;7.5\. [get_exit_change_action](#get_exit_change_action)<br>
&emsp;7.6\. [get_exit_change_players](#get_exit_change_players)<br>
&emsp;7.7\. [get_exit_change_stream](#get_exit_change_stream)<br>
&emsp;7.8\. [get_exit_change_transition](#get_exit_change_transition)<br>
&emsp;7.9\. [has_enter_change](#has_enter_change)<br>
&emsp;7.10\. [has_exit_change](#has_exit_change)<br>
&emsp;7.11\. [remove_enter_change](#remove_enter_change)<br>
&emsp;7.12\. [remove_exit_change](#remove_exit_change)<br>
&emsp;7.13\. [set_enter_change](#set_enter_change)<br>
&emsp;7.14\. [set_enter_fade_out](#set_enter_fade_out)<br>
&emsp;7.15\. [set_exit_change](#set_exit_change)<br>
&emsp;7.16\. [set_exit_fade_out](#set_exit_fade_out)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** starts the changes of a 2D place on its audio players when enough bodies are inside, and others when they are no longer inside.
- **Does not:** the same as [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D#responsibility). For a 3D place, take that node.
- **Used by:** 2D level scenes, set in the inspector with no script, and the user's scripts.
- **Data model:** [#3010](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3010#issuecomment-8052976871), CONCEPT, section Data.

## Description

It works as [AudioStreamTransitionArea3D](Class-AudioStreamTransitionArea3D#description) does: the same rows, the same actions, the same trigger and the same cases. Every member below has the same name, type and default. This page only says what differs in 2D.

- **Base class:** an `Area2D`, so 2D bodies count, chosen by collision layer and mask.
- **Players:** a change may name an `AudioStreamPlayer`, `AudioStreamPlayer2D` or `AudioStreamPlayer3D`, as in 3D.
- **Engine:** it needs an engine with 2D physics, as `Area2D` does.

Two kinds of hollow shapes give a warning line in the editor. Both find a body only at their edges, not in the middle:

| Problem | The line names |
|---|---|
| A shape of the area is a `ConcavePolygonShape2D` | the node of the shape |
| A `CollisionPolygon2D` of the area has the build mode Segments | the polygon, and that Build Mode should be Solids |

- **No warning:** rectangles, circles and a `CollisionPolygon2D` in the build mode Solids.
- **The texts:** word for word in [#3014](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3014), block "Every text, as the user reads it".

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [enter_change_count](#enter_change_count) = `0` |
| 0.4.0 | `int` | [exit_change_count](#exit_change_count) = `0` |
| 0.4.0 | `int` | [required_bodies](#required_bodies) = `1` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Action` | [get_enter_change_action](#get_enter_change_action)(player: `NodePath`) const |
| 0.4.0 | `Array[NodePath]` | [get_enter_change_players](#get_enter_change_players)() const |
| 0.4.0 | `AudioStream` | [get_enter_change_stream](#get_enter_change_stream)(player: `NodePath`) const |
| 0.4.0 | `AudioStreamTransition` | [get_enter_change_transition](#get_enter_change_transition)(player: `NodePath`) const |
| 0.4.0 | `Action` | [get_exit_change_action](#get_exit_change_action)(player: `NodePath`) const |
| 0.4.0 | `Array[NodePath]` | [get_exit_change_players](#get_exit_change_players)() const |
| 0.4.0 | `AudioStream` | [get_exit_change_stream](#get_exit_change_stream)(player: `NodePath`) const |
| 0.4.0 | `AudioStreamTransition` | [get_exit_change_transition](#get_exit_change_transition)(player: `NodePath`) const |
| 0.4.0 | `bool` | [has_enter_change](#has_enter_change)(player: `NodePath`) const |
| 0.4.0 | `bool` | [has_exit_change](#has_exit_change)(player: `NodePath`) const |
| 0.4.0 | `void` | [remove_enter_change](#remove_enter_change)(player: `NodePath`) |
| 0.4.0 | `void` | [remove_exit_change](#remove_exit_change)(player: `NodePath`) |
| 0.4.0 | `void` | [set_enter_change](#set_enter_change)(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_enter_fade_out](#set_enter_fade_out)(player: `NodePath`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_exit_change](#set_exit_change)(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null) |
| 0.4.0 | `void` | [set_exit_fade_out](#set_exit_fade_out)(player: `NodePath`, transition: `AudioStreamTransition` = null) |

## Enumerations

### enum Action

The same values as [Action](Class-AudioStreamTransitionArea3D#enum-action) of the 3D node.

In C#: `AudioStreamTransitionArea2D.Action`. A C# script that extends this node writes `System.Action` for the delegate of .NET: the word `Action` alone means this enum there.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `ACTION_CHANGE_STREAM` | 0 | The player changes to the stream of the change. |
| 0.4.0 | `ACTION_FADE_OUT` | 1 | The player gets silent and stops. |

## Property Descriptions

### enter_change_count
`int` **enter_change_count** = `0`
- `void set_enter_change_count(value: int)`
- `int get_enter_change_count()`

As [enter_change_count](Class-AudioStreamTransitionArea3D#enter_change_count) of the 3D node.

On invalid input: the same as there.

### exit_change_count
`int` **exit_change_count** = `0`
- `void set_exit_change_count(value: int)`
- `int get_exit_change_count()`

As [exit_change_count](Class-AudioStreamTransitionArea3D#exit_change_count) of the 3D node.

On invalid input: the same as there.

### required_bodies
`int` **required_bodies** = `1`
- `void set_required_bodies(value: int)`
- `int get_required_bodies()`

As [required_bodies](Class-AudioStreamTransitionArea3D#required_bodies) of the 3D node.

On invalid input: the same as there.

## Method Descriptions

### get_enter_change_action

`Action` **get_enter_change_action**(player: `NodePath`) const

As [get_enter_change_action](Class-AudioStreamTransitionArea3D#get_enter_change_action) of the 3D node.

On invalid input: the same as there.

### get_enter_change_players

`Array[NodePath]` **get_enter_change_players**() const

As [get_enter_change_players](Class-AudioStreamTransitionArea3D#get_enter_change_players) of the 3D node.

On invalid input: the same as there.

### get_enter_change_stream

`AudioStream` **get_enter_change_stream**(player: `NodePath`) const

As [get_enter_change_stream](Class-AudioStreamTransitionArea3D#get_enter_change_stream) of the 3D node.

On invalid input: the same as there.

### get_enter_change_transition

`AudioStreamTransition` **get_enter_change_transition**(player: `NodePath`) const

As [get_enter_change_transition](Class-AudioStreamTransitionArea3D#get_enter_change_transition) of the 3D node.

On invalid input: the same as there.

### get_exit_change_action

`Action` **get_exit_change_action**(player: `NodePath`) const

As [get_exit_change_action](Class-AudioStreamTransitionArea3D#get_exit_change_action) of the 3D node.

On invalid input: the same as there.

### get_exit_change_players

`Array[NodePath]` **get_exit_change_players**() const

As [get_exit_change_players](Class-AudioStreamTransitionArea3D#get_exit_change_players) of the 3D node.

On invalid input: the same as there.

### get_exit_change_stream

`AudioStream` **get_exit_change_stream**(player: `NodePath`) const

As [get_exit_change_stream](Class-AudioStreamTransitionArea3D#get_exit_change_stream) of the 3D node.

On invalid input: the same as there.

### get_exit_change_transition

`AudioStreamTransition` **get_exit_change_transition**(player: `NodePath`) const

As [get_exit_change_transition](Class-AudioStreamTransitionArea3D#get_exit_change_transition) of the 3D node.

On invalid input: the same as there.

### has_enter_change

`bool` **has_enter_change**(player: `NodePath`) const

As [has_enter_change](Class-AudioStreamTransitionArea3D#has_enter_change) of the 3D node.

On invalid input: the same as there.

### has_exit_change

`bool` **has_exit_change**(player: `NodePath`) const

As [has_exit_change](Class-AudioStreamTransitionArea3D#has_exit_change) of the 3D node.

On invalid input: the same as there.

### remove_enter_change

`void` **remove_enter_change**(player: `NodePath`)

As [remove_enter_change](Class-AudioStreamTransitionArea3D#remove_enter_change) of the 3D node.

On invalid input: the same as there.

### remove_exit_change

`void` **remove_exit_change**(player: `NodePath`)

As [remove_exit_change](Class-AudioStreamTransitionArea3D#remove_exit_change) of the 3D node.

On invalid input: the same as there.

### set_enter_change

`void` **set_enter_change**(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null)

As [set_enter_change](Class-AudioStreamTransitionArea3D#set_enter_change) of the 3D node.

On invalid input: the same as there.

### set_enter_fade_out

`void` **set_enter_fade_out**(player: `NodePath`, transition: `AudioStreamTransition` = null)

As [set_enter_fade_out](Class-AudioStreamTransitionArea3D#set_enter_fade_out) of the 3D node.

On invalid input: the same as there.

### set_exit_change

`void` **set_exit_change**(player: `NodePath`, stream: `AudioStream`, transition: `AudioStreamTransition` = null)

As [set_exit_change](Class-AudioStreamTransitionArea3D#set_exit_change) of the 3D node.

On invalid input: the same as there.

### set_exit_fade_out

`void` **set_exit_fade_out**(player: `NodePath`, transition: `AudioStreamTransition` = null)

As [set_exit_fade_out](Class-AudioStreamTransitionArea3D#set_exit_fade_out) of the 3D node.

On invalid input: the same as there.

## Example

The city of the [3D example](Class-AudioStreamTransitionArea3D#example), with 2D nodes. Only the class name differs.

**GDScript**
```gdscript
@onready var city_area: AudioStreamTransitionArea2D = $CityArea

func _ready() -> void:
	city_area.set_enter_change(^"../Music", preload("res://music/city.ogg"))
	city_area.set_exit_fade_out(^"../Music")
```

**C#**
```csharp
public override void _Ready()
{
    var cityArea = GetNode<AudioStreamTransitionArea2D>(path: "CityArea");
    var city = GD.Load<AudioStream>(path: "res://music/city.ogg");

    cityArea.SetEnterChange(player: "../Music", stream: city);
    cityArea.SetExitFadeOut(player: "../Music");
}
```

## Guides

- [Stream transition areas](Stream-Transition-Areas)

# AudioStreamTransitionRule

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Says which transition is used from one stream to another.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [from_path](#from_path)<br>
&emsp;4.2\. [to_path](#to_path)<br>
&emsp;4.3\. [transition](#transition)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** names the old stream, the new stream and the transition between them.
- **Does not:** describe how the change sounds (that is [AudioStreamTransition](Class-AudioStreamTransition)), or choose between several rules (that is [AudioStreamTransitions](Class-AudioStreamTransitions)).
- **Used by:** [AudioStreamTransitions](Class-AudioStreamTransitions) and its rows in the inspector.
- **Data model:** [#1341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1341), `AudioStreamTransitionRule`

## Description

A rule is one row in the list of your game: from calm to fight with this transition. If one side is empty, it fits any stream.

- **Files, not streams:** the rule keeps the files of the streams and never loads them. So a list can name all the music of a game and stays small, also on the web.
- **Which file fits:** moved files, streams without a file and streams with streams inside: see [from_path](#from_path).
- **Skipped rules:** a rule with two empty sides or without a transition is never used. The inspector marks it.

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `String` | [from_path](#from_path) = `""` |
| 0.4.0 | `String` | [to_path](#to_path) = `""` |
| 0.4.0 | `AudioStreamTransition` | [transition](#transition) = `null` |

## Property Descriptions

### from_path
`String` **from_path** = `""`
- `void set_from_path(value: String)`
- `String get_from_path()`

File of the old stream, as `uid://` or `res://`. Empty means any stream.

- **Moved files:** the inspector saves a `uid://`. The rule still fits after you move the file in the FileSystem dock. A `res://` path from a script does not move along.
- **Streams without a file:** a stream made in a script fits only an empty side.
- **Streams with streams inside:** a randomizer, an interactive or a synchronized stream counts as its own file. For a playlist, see [`find_rule()`](Class-AudioStreamTransitions#find_rule).

On invalid input: a file that does not exist is kept, and the rule fits nothing. The inspector marks it.

### to_path
`String` **to_path** = `""`
- `void set_to_path(value: String)`
- `String get_to_path()`

File of the new stream, as `uid://` or `res://`. Empty means any stream. Which file fits: as [from_path](#from_path).

On invalid input: the same as `from_path`.

### transition
`AudioStreamTransition` **transition** = `null`
- `void set_transition(value: AudioStreamTransition)`
- `AudioStreamTransition get_transition()`

How the change sounds. Many rules can share one file. On invalid input: with `null`, the rule is skipped.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why paths and not streams? | The list of a game would load all its music into memory. (decided by the agent, 2026-12-20) | `from_path = "res://music/calm.ogg"` |
| Why is a rule with two empty sides skipped? | It would win over `default_transition`, and a new row is empty on both sides. (decided by the agent, 2026-12-20) | `default_transition` |
| What does a rule from a stream to itself do? | Nothing, because the same stream goes on. (decided by the agent, 2026-12-20) | `transition_to(calm)` while calm plays |

## Example

**GDScript**
```gdscript
var rule := AudioStreamTransitionRule.new()
rule.from_path = "res://music/calm.ogg"
rule.to_path = "res://music/fight.ogg"
rule.transition = preload("res://music/to_fight.tres")
```

**C#**
```csharp
var rule = new AudioStreamTransitionRule
{
    FromPath = "res://music/calm.ogg",
    ToPath = "res://music/fight.ogg",
    Transition = GD.Load<AudioStreamTransition>(path: "res://music/to_fight.tres"),
};
```

## Guides

- [Stream transitions](Stream-Transitions)

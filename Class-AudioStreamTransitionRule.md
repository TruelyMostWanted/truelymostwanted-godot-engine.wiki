# AudioStreamTransitionRule

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Says which transition is used from one stream to another.

**Not to be confused with:**
- [AudioStreamTransition](Class-AudioStreamTransition): how the change sounds, without any streams.
- [VideoStreamTransitionRule](Class-VideoStreamTransitionRule): the same for videos.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [from_path](#from_path)<br>
&emsp;4.2\. [to_path](#to_path)<br>
&emsp;4.3\. [transition](#transition)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** names the old stream, the new stream and the transition between them.
- **Does not:** describe how the change sounds (that is [AudioStreamTransition](Class-AudioStreamTransition)), or choose between several rules (that is [AudioStreamTransitions](Class-AudioStreamTransitions)).
- **Used by:** [AudioStreamTransitions](Class-AudioStreamTransitions) and its rows in the inspector.
- **Data model:** [#1341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1341), `AudioStreamTransitionRule`

## Description

One row of an [AudioStreamTransitions](Class-AudioStreamTransitions), for example from calm to fight. Made in a script: see its [example](Class-AudioStreamTransitions#example).

- **Files, not streams:** the rule never loads the streams. So a list can name all the music of a game and stays small, also on the web.
- **Never used:** a rule with two empty sides, without a transition, or from a stream to itself. For all streams without a rule, take [`default_transition`](Class-AudioStreamTransitions#default_transition).
- Use it on the main thread. It works the same on all platforms.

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

- **Moved files:** a `uid://`, as the inspector saves it, still fits after you move the file in the FileSystem dock. A `res://` path does not move along.
- **Streams without a file:** a stream made in a script fits only an empty side.
- **Streams with streams inside:** a randomizer, an interactive or a synchronized stream counts as its own file. For a playlist, see [`find_rule()`](Class-AudioStreamTransitions#find_rule).

On invalid input: a file that does not exist is kept, and the rule fits nothing. The inspector marks it.

### to_path
`String` **to_path** = `""`
- `void set_to_path(value: String)`
- `String get_to_path()`

File of the new stream. Everything else as [from_path](#from_path), also on invalid input.

### transition
`AudioStreamTransition` **transition** = `null`
- `void set_transition(value: AudioStreamTransition)`
- `AudioStreamTransition get_transition()`

How the change sounds. Many rules can share one file. On invalid input: with `null`, the rule is skipped, and the inspector marks it.

## Guides

- [Stream transitions](Stream-Transitions)

# VideoStreamTransitionRule

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Says which transition is used from one film to another.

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

- **Does:** names the old film, the new film and the transition between them.
- **Does not:** describe how the change looks (that is [VideoStreamTransition](Class-VideoStreamTransition)), or choose between several rules (that is [VideoStreamTransitions](Class-VideoStreamTransitions)).
- **Used by:** [VideoStreamTransitions](Class-VideoStreamTransitions) and its rows in the inspector.
- **Data model:** [#1520](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1520), `VideoStreamTransitionRule`

## Description

A rule is one row in the list of your game: from the studio film to the engine film with this transition. If one side is empty, it fits any film.

- **Files:** the rule keeps only the path of a film and never opens it.
- **Moved files:** the inspector saves a `uid://`. The rule still fits after you move the film in the FileSystem dock. A `res://` path from a script does not move along.
- **Films made in a script:** [`VideoStream.file`](Class-VideoStream#file) counts. A stream without a file fits only an empty side.
- **Skipped rules:** a rule with two empty sides or without a transition is never used. The inspector marks it.

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `String` | [from_path](#from_path) = `""` |
| 0.4.0 | `String` | [to_path](#to_path) = `""` |
| 0.4.0 | `VideoStreamTransition` | [transition](#transition) = `null` |

## Property Descriptions

### from_path
`String` **from_path** = `""`
- `void set_from_path(value: String)`
- `String get_from_path()`

File of the old film, as `uid://` or `res://`. Empty means any film. On invalid input: a file that does not exist is kept, and the rule fits nothing. The inspector marks it.

### to_path
`String` **to_path** = `""`
- `void set_to_path(value: String)`
- `String get_to_path()`

File of the new film, as `uid://` or `res://`. Empty means any film. On invalid input: the same as `from_path`.

### transition
`VideoStreamTransition` **transition** = `null`
- `void set_transition(value: VideoStreamTransition)`
- `VideoStreamTransition get_transition()`

How the change looks. Many rules can share one file. On invalid input: with `null`, the rule is skipped.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why paths and not streams? | The same form as in [AudioStreamTransitionRule](Class-AudioStreamTransitionRule), and formats of extensions may load the whole film. (decided by the agent, 2026-12-20) | `from_path = "res://films/studio.webm"` |
| Why is a rule with two empty sides skipped? | It would win over `default_transition`, and a new row is empty on both sides. (decided by the agent, 2026-12-20) | `default_transition` |
| What does a rule from a film to itself do? | Nothing, because the same film goes on. (decided by the agent, 2026-12-20) | `transition_to(news)` while the news play |

## Example
**GDScript**
```gdscript
var rule := VideoStreamTransitionRule.new()
rule.from_path = "res://films/studio.webm"
rule.to_path = "res://films/engine.webm"
rule.transition = preload("res://films/crossfade.tres")
```

**C#**
```csharp
var rule = new VideoStreamTransitionRule
{
    FromPath = "res://films/studio.webm",
    ToPath = "res://films/engine.webm",
    Transition = GD.Load<VideoStreamTransition>(path: "res://films/crossfade.tres"),
};
```

## Guides
- [Video transitions](Video-Transitions)

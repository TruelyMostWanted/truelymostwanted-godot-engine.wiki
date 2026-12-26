# AudioStreamTransitions

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#952](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/952)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

All transitions of a game or of one player, in one file.

**Not to be confused with:**
- [AudioStreamTransition](Class-AudioStreamTransition): one change, without any streams.
- [VideoStreamTransitions](Class-VideoStreamTransitions): the list for videos.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [default_transition](#default_transition)<br>
&emsp;6.2\. [rules](#rules)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_rule](#add_rule)<br>
&emsp;7.2\. [find_rule](#find_rule)<br>
&emsp;7.3\. [remove_rule](#remove_rule)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the rules and the general transition, and finds the rule for two streams.
- **Does not:** say which streams a rule is for (that is [AudioStreamTransitionRule](Class-AudioStreamTransitionRule)), or run the change (that is `transition_to()` of [AudioStreamPlayer](Class-AudioStreamPlayer#transition_to), [AudioStreamPlayer2D](Class-AudioStreamPlayer2D#transition_to) and [AudioStreamPlayer3D](Class-AudioStreamPlayer3D#transition_to)).
- **Used by:** the project setting, the three players and their playlists, the user's scripts.
- **Data model:** [#1341](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1341), `AudioStreamTransitions`

## Description

Make [one list for the whole game](Stream-Transitions#5-one-list-for-the-whole-game) and name it in the project setting `audio/transitions/default_list`. Every player then uses it, without a script.

- **One player needs something else:** give it its own list in [`transitions`](Class-AudioStreamPlayer#transitions). In which order both lists are asked: see [`transition_to()`](Class-AudioStreamPlayer#transition_to).
- **Edited while the game runs:** it counts for the next `transition_to()`. A playlist that plays reads the list at its next start.
- Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `AudioStreamTransition` | [default_transition](#default_transition) = `null` |
| 0.4.0 | `AudioStreamTransitionRule[]` | [rules](#rules) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_rule](#add_rule)(rule: `AudioStreamTransitionRule`) |
| 0.4.0 | `AudioStreamTransitionRule` | [find_rule](#find_rule)(from: `AudioStream`, to: `AudioStream`) const |
| 0.4.0 | `void` | [remove_rule](#remove_rule)(index: `int`) |

## What Applies When

The project setting `audio/transitions/default_list` holds a `.tres` or `.res` file.

| When | What applies |
|---|---|
| It is empty, the default | The project has no list. |
| The first change or playlist needs the list | It is loaded, without the music that it names. |
| The file is missing or is no `AudioStreamTransitions` | There is one error, and everything works as without a list. A broken file may give several: the loader names the broken line, then our own error follows. |
| The game is exported | The list is in every export, also in one of selected scenes or resources only. |
| You leave the file out yourself | It is missing in the export: with the exclude filter in every mode, or by removing the file in the modes "Export all resources in the project except resources checked below" and "Export as dedicated server". |

## Property Descriptions

### default_transition
`AudioStreamTransition` **default_transition** = `null`
- `void set_default_transition(value: AudioStreamTransition)`
- `AudioStreamTransition get_default_transition()`

The general transition, for two streams without a rule. On invalid input: `null` means that this list has none.

### rules
`AudioStreamTransitionRule[]` **rules** = `[]`
- `void set_rules(value: AudioStreamTransitionRule[])`
- `AudioStreamTransitionRule[] get_rules()`

All rules. The order counts only if two rules fit equally.

- **In a script:** you get a copy, so use `add_rule()` and `remove_rule()` to change the list.
- **In the inspector:** one row per rule. A yellow line marks a rule that is never used.

On invalid input: a `null` entry is kept and skipped.

## Method Descriptions

### add_rule
`void` **add_rule**(rule: `AudioStreamTransitionRule`)

Adds `rule` at the end. On invalid input: `null` gives an error and changes nothing.

### find_rule
`AudioStreamTransitionRule` **find_rule**(from: `AudioStream`, to: `AudioStream`) const

Returns the closest rule of this list, or `null` if none fits.

- **Closest:** both streams, then only the old one, then only the new one, as in `AudioStreamInteractive`. If two fit equally, the upper one is used. So "from boss to any" wins over "from any to victory". For another result, add the rule from boss to victory.
- **Not looked at:** `default_transition`, the list of the project and the stream that plays.
- **In a playlist:** while it plays, a player asks for the playlist and for its current track, and takes the closer rule.

On invalid input: `null` as a stream fits only an empty side.

### remove_rule
`void` **remove_rule**(index: `int`)

Removes the rule at `index`. On invalid input: an index outside the list gives an error and changes nothing.

## Example

**GDScript**
```gdscript
func _ready() -> void:
	var rule := AudioStreamTransitionRule.new()
	rule.to_path = "res://music/victory.ogg"
	rule.transition = preload("res://music/cut.tres")

	var radio_transitions := AudioStreamTransitions.new()
	radio_transitions.default_transition = preload("res://music/gentle.tres")
	radio_transitions.add_rule(rule)
	$Radio.transitions = radio_transitions
```

**C#**
```csharp
public override void _Ready()
{
    var rule = new AudioStreamTransitionRule
    {
        ToPath = "res://music/victory.ogg",
        Transition = GD.Load<AudioStreamTransition>(path: "res://music/cut.tres"),
    };

    var radioTransitions = new AudioStreamTransitions
    {
        DefaultTransition = GD.Load<AudioStreamTransition>(path: "res://music/gentle.tres"),
    };
    radioTransitions.AddRule(rule: rule);
    GetNode<AudioStreamPlayer>(path: "Radio").Transitions = radioTransitions;
}
```

## Guides

- [Stream transitions](Stream-Transitions)

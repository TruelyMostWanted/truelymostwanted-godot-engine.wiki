# VideoStreamTransitions

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

All transitions between the films of a game or of one player, in one file.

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

- **Does:** holds the rules and the general transition, and finds the rule for two films.
- **Does not:** say which films a rule is for (that is [VideoStreamTransitionRule](Class-VideoStreamTransitionRule)), or run the change (that is [VideoStreamPlayer](Class-VideoStreamPlayer#transitions)).
- **Used by:** the project setting, the player, the user's scripts.
- **Data model:** [#1520](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1520), `VideoStreamTransitions`

## Description

Make one list for your game and name it in the project setting `video/transitions/default_list`. Every video player then uses it, without a script. A player that needs something else gets its own list in `transitions`. Which one wins: [`transition_to()`](Class-VideoStreamPlayer#transition_to).

- **Closest rule:** both films, then only the old one, then only the new one. If two fit equally, the upper one is used.
- **In the inspector:** a yellow line marks a rule that is never used.
- **Edited while the game runs:** it counts from the next change on.

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `VideoStreamTransition` | [default_transition](#default_transition) = `null` |
| 0.4.0 | `VideoStreamTransitionRule[]` | [rules](#rules) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [add_rule](#add_rule)(rule: `VideoStreamTransitionRule`) |
| 0.4.0 | `VideoStreamTransitionRule` | [find_rule](#find_rule)(from: `VideoStream`, to: `VideoStream`) const |
| 0.4.0 | `void` | [remove_rule](#remove_rule)(index: `int`) |

## What Applies When

| `video/transitions/default_list` | What applies |
|---|---|
| empty, as at first | The project has no list. |
| a `.tres` or `.res` file | It is loaded when the first change needs it. Each export contains it. |
| missing, or no `VideoStreamTransitions` | One error, then everything works as without a list. |
| with a feature tag, such as `default_list.web` or `.mobile` | Another list for weak devices. With only `MODE_CUT` and `MODE_FADE_OUT_IN`, it never plays two films at once. |

## Property Descriptions

### default_transition
`VideoStreamTransition` **default_transition** = `null`
- `void set_default_transition(value: VideoStreamTransition)`
- `VideoStreamTransition get_default_transition()`

The general transition, for two films without a rule. With `null`, this list has none.

### rules
`VideoStreamTransitionRule[]` **rules** = `[]`
- `void set_rules(value: VideoStreamTransitionRule[])`
- `VideoStreamTransitionRule[] get_rules()`

All rules. In a script you get a copy, so use `add_rule()` and `remove_rule()` to change the list. On invalid input: a `null` entry is kept and skipped.

## Method Descriptions

### add_rule
`void` **add_rule**(rule: `VideoStreamTransitionRule`)

Adds `rule` at the end. On invalid input: `null` gives an error and changes nothing.

### find_rule
`VideoStreamTransitionRule` **find_rule**(from: `VideoStream`, to: `VideoStream`) const

Returns the [closest rule](#description) of this list, or `null` if none fits. It does not look at `default_transition`, the list of the project or the film that plays. On invalid input: `null` as a film fits only an empty side.

### remove_rule
`void` **remove_rule**(index: `int`)

Removes the rule at `index`. On invalid input: an index outside the list gives an error and changes nothing.

## Example
**GDScript**
```gdscript
func _ready() -> void:
	var rule := VideoStreamTransitionRule.new()
	rule.to_path = "res://films/news.webm"
	rule.transition = preload("res://films/cut.tres")

	var tv_channels := VideoStreamTransitions.new()
	tv_channels.default_transition = preload("res://films/wipe.tres")
	tv_channels.add_rule(rule)
	$Player.transitions = tv_channels
```

**C#**
```csharp
public override void _Ready()
{
    var rule = new VideoStreamTransitionRule
    {
        ToPath = "res://films/news.webm",
        Transition = GD.Load<VideoStreamTransition>(path: "res://films/cut.tres"),
    };

    var tvChannels = new VideoStreamTransitions
    {
        DefaultTransition = GD.Load<VideoStreamTransition>(path: "res://films/wipe.tres"),
    };
    tvChannels.AddRule(rule: rule);
    GetNode<VideoStreamPlayer>(path: "Player").Transitions = tvChannels;
}
```

## Guides
- [Video transitions](Video-Transitions)

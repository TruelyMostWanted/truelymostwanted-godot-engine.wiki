# VideoStreamTransitions

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

All transitions between the films of a game or of one player, in one file.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [default_transition](#default_transition)<br>
&emsp;6.2\. [rules](#rules)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [add_rule](#add_rule)<br>
&emsp;7.2\. [find_rule](#find_rule)<br>
&emsp;7.3\. [remove_rule](#remove_rule)<br>
8\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** holds the rules and the general transition, and finds the rule for two films.
- **Does not:** say which films a rule is for (that is [VideoStreamTransitionRule](Class-VideoStreamTransitionRule)), or run the change (that is [VideoStreamPlayer](Class-VideoStreamPlayer#transitions-and-playlists)).
- **Used by:** the project setting, the player and its playlist, the user's scripts.
- **Data model:** [#{{D06}}](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/{{D06}}), `VideoStreamTransitions`

## Description

Make one list for your game and name it in the project setting `video/transitions/default_list`. Every video player then uses it, without a script. A player that needs something else gets its own list in `transitions`.

- **Order:** the rule of the player, the rule of the project, the general transition of the player, the general transition of the project. Without all of them, the films of a playlist cut without an empty frame, and `transition_to()` is a crossfade of one second.
- **Closest rule:** both films, then only the old one, then only the new one. If two fit equally, the upper one is used.
- **In the inspector:** one row per rule. A yellow line marks a rule that is never used.
- **Edited while the game runs:** it counts from the next change between two films on.
- **Project setting:** a `.tres` or `.res` file, empty at first. It is loaded when the first change or playlist needs it. Each export contains it. If the file is missing or is no `VideoStreamTransitions`, there is one error, and everything works as without a list.
- **Another list for weak devices:** add an override with a feature tag, such as `video/transitions/default_list.web` or `.mobile`. A list that uses only `MODE_CUT` and `MODE_FADE_OUT_IN` never plays two films at once.

Use it on the main thread. It works the same on all platforms.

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

## Tutorials

- [Video transitions](Video-Transitions)

## Properties

| Type | Name | Default |
|---|---|---|
| `VideoStreamTransition` | [default_transition](#default_transition) | `null` |
| `VideoStreamTransitionRule[]` | [rules](#rules) | `[]` |

## Methods

| Return | Signature |
|---|---|
| `void` | [add_rule](#add_rule)(rule: `VideoStreamTransitionRule`) |
| `VideoStreamTransitionRule` | [find_rule](#find_rule)(from: `VideoStream`, to: `VideoStream`) const |
| `void` | [remove_rule](#remove_rule)(index: `int`) |

## Property Descriptions

### default_transition
`VideoStreamTransition` **default_transition** = `null`
- `void set_default_transition(value: VideoStreamTransition)`
- `VideoStreamTransition get_default_transition()`

The general transition, for two films without a rule. On invalid input: `null` means that this list has none.

### rules
`VideoStreamTransitionRule[]` **rules** = `[]`
- `void set_rules(value: VideoStreamTransitionRule[])`
- `VideoStreamTransitionRule[] get_rules()`

All rules. The order counts only if two rules fit equally. In a script you get a copy, so use `add_rule()` and `remove_rule()` to change the list. On invalid input: a `null` entry is kept and skipped.

## Method Descriptions

### add_rule
`void` **add_rule**(rule: `VideoStreamTransitionRule`)

Adds `rule` at the end. On invalid input: `null` gives an error and changes nothing.

### find_rule
`VideoStreamTransitionRule` **find_rule**(from: `VideoStream`, to: `VideoStream`) const

Returns the closest rule of this list, or `null` if none fits. It does not look at `default_transition`, the list of the project or the film that plays. While a playlist plays, a player asks for the playlist and for its current film, and takes the closer rule. On invalid input: `null` as a film fits only an empty side.

### remove_rule
`void` **remove_rule**(index: `int`)

Removes the rule at `index`. On invalid input: an index outside the list gives an error and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Do videos use the list of [AudioStreamTransitions](Class-AudioStreamTransitions)? | No. They get their own classes. (decided by me, 2026-12-20) | `VideoStreamTransitions` names only films |
| Why the same order as for sounds? | One order to learn. It was decided in #952. (decided by the agent, 2026-12-20) | `video/transitions/default_list` |
| Why does an edit count for the next film already, and not from the next start of a playlist as for sounds? | Sounds are mixed on another thread and need a copy. Films are not. (decided by the agent, 2026-12-20) | `tv_channels.add_rule(rule)` |
| Does the player switch to a cut by itself on a slow device? | No. The game would look different there, and nobody would know why. (decided by the agent, 2026-12-20) | `default_list.web` |

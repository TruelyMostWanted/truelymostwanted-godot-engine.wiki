# EnvironmentTransition

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURES:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Says how long and with which curve one `Environment` changes into another.

**Not to be confused with:**
- [Environment](https://docs.godotengine.org/en/stable/classes/class_environment.html): the look itself, with fog, light and sky. This class only holds the way from one look to the next.
- [AudioStreamTransition](Class-AudioStreamTransition), [VideoStreamTransition](Class-VideoStreamTransition): change a stream, with two times and a mode. Their `curve` is another list, `AudioMixerServer.FadeCurve` with 4 values.
- [Tween.TransitionType](https://docs.godotengine.org/en/stable/classes/class_tween.html#enum-tween-transitiontype): in a `Tween`, "transition" means the curve. Here it is the type of [curve](#curve).
- `LookAtModifier3D.transition_type`, `LookAtModifier3D.ease_type`: the same pair of lists under Godot's names. Here they are called [curve](#curve) and [ease](#ease).
- `AnimationNodeStateMachineTransition`: changes between two animation states. Its `xfade_curve` is a `Curve` drawn by hand.
- [TransitionScreen](Class-TransitionScreen): covers the picture while the scene changes.
- [ClockCycle](Class-ClockCycle): a time of day by animation.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [curve](#curve)<br>
&emsp;4.2\. [duration](#duration)<br>
&emsp;4.3\. [ease](#ease)<br>
5\. [Decisions](#decisions)<br>
&emsp;5.1\. [Why curve and ease, and not transition_type and ease_type?](#why-curve-and-ease-and-not-transition_type-and-ease_type)<br>
&emsp;5.2\. [Why the curves of Tween, and not a Curve resource?](#why-the-curves-of-tween-and-not-a-curve-resource)<br>
&emsp;5.3\. [Why is there no mode for a cut?](#why-is-there-no-mode-for-a-cut)<br>
&emsp;5.4\. [Why do Elastic, Back and Spring stay in the list?](#why-do-elastic-back-and-spring-stay-in-the-list)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the duration, the curve and the ease of one change of the look.
- **Does not:** know the two looks, or run the change (that is `transition_to()` of [WorldEnvironment](Class-WorldEnvironment#transition_to)). It does not start it on enter or exit either (that is [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D) and [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D)).
- **Used by:** the two areas, `WorldEnvironment.transition_to()`, the user's script.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentTransition`

## Description

Take it when the look of the world changes over time: 3 seconds into the city, 8 seconds back to the field. Save it as a file, set it in the inspector of an area, or give it to `transition_to()`.

- **Without one:** a change with no transition takes 1 second and is even. A file is only needed for another time or curve.
- **Shared:** it does not know how far a change is. Many areas can use the same file.
- **During a change:** the three values are read when the change starts. Later edits count from the next change on.
- **Threads and platforms:** main thread only. It works the same on all platforms and in the web export.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Tween.TransitionType` | [curve](#curve) = `0` |
| 0.4.0 | `float` | [duration](#duration) = `1.0` |
| 0.4.0 | `Tween.EaseType` | [ease](#ease) = `2` |

## Property Descriptions

**In the inspector:** Duration (in seconds), Curve, Ease.

![The inspector of an EnvironmentTransition: Duration, Curve, Ease](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/inspector-transition-v2.png)

### curve
`Tween.TransitionType` **curve** = `0`
- `void set_curve(value: Tween.TransitionType)`
- `Tween.TransitionType get_curve()`

How the weight moves from 0 to 1, one of the 12 curves of a `Tween`. The default `Tween.TRANS_LINEAR` is even: half of the time is half of the way.

- **The weight:** a number from 0 (the old look) to 1 (the new look). `curve` and [ease](#ease) bend the time, the values follow the weight. Which value mixes and which one switches: [WorldEnvironment](Class-WorldEnvironment#transition_to).
- With `Tween.TRANS_QUAD` and `Tween.EASE_IN` the weight is 0.25 at half of the time.
- `Tween.TRANS_ELASTIC`, `Tween.TRANS_BACK` and `Tween.TRANS_SPRING` leave the range of 0 to 1. The weight is held at 0 and 1, so no value goes past one of the two looks. They look like a change that starts late or stops early.

On invalid input: an unknown number gives an error and changes nothing.

### duration
`float` **duration** = `1.0`
- `void set_duration(value: float)`
- `float get_duration()`

Seconds from the old look to the new one. With `0.0` it is a cut: the new look shows in the same frame, with no error. On invalid input: a negative time or `NAN` gives one error line and changes nothing.

### ease
`Tween.EaseType` **ease** = `2`
- `void set_ease(value: Tween.EaseType)`
- `Tween.EaseType get_ease()`

Where the curve is slow: at the start, at the end, or both. The default `Tween.EASE_IN_OUT` is the default of a `Tween`. With `Tween.TRANS_LINEAR` it changes nothing. On invalid input: an unknown number gives an error and changes nothing.

## Decisions

### Why curve and ease, and not transition_type and ease_type?

In a class called Transition, "transition type" reads as a kind of transition. [AudioStreamTransition](Class-AudioStreamTransition#curve) calls its list `curve` too.

```gdscript
var in_3s := EnvironmentTransition.new()
in_3s.curve = Tween.TRANS_SINE # The curve, not a kind of transition.
in_3s.ease = Tween.EASE_OUT
```

### Why the curves of Tween, and not a Curve resource?

A list is one click in the inspector, and every Godot user knows the 12 curves of a `Tween`. A `Curve` drawn by hand can come later as one more field.

### Why is there no mode for a cut?

A duration of 0 seconds is the cut.

```gdscript
var cut := EnvironmentTransition.new()
cut.duration = 0.0 # The new look in the same frame.
```

### Why do Elastic, Back and Spring stay in the list?

The list is the one of `Tween`, with all 12 values. The weight is held at 0 and 1, so these three never show a look that neither side has.

## Example

**GDScript**
```gdscript
func enter_cave() -> void:
	var into_cave := EnvironmentTransition.new()
	into_cave.duration = 2.0
	into_cave.curve = Tween.TRANS_SINE
	into_cave.ease = Tween.EASE_OUT
	$WorldEnvironment.transition_to(preload("res://looks/cave.tres"), into_cave)
```

**C#**
```csharp
public void EnterCave()
{
    var intoCave = new EnvironmentTransition
    {
        Duration = 2.0f,
        Curve = Tween.TransitionType.Sine,
        Ease = Tween.EaseType.Out,
    };
    var cave = GD.Load<Godot.Environment>(path: "res://looks/cave.tres");
    GetNode<WorldEnvironment>(path: "WorldEnvironment").TransitionTo(environment: cave, transition: intoCave);
}
```

## Guides

- [Environment transition areas](Environment-Transition-Areas)

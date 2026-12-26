# ResponsiveContainer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

**Inherits:** [FlexContainer](Class-FlexContainer) < [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A container that chooses the layout of its children by the room it has: a row on a desktop, a column on a phone.

**Not to be confused with:**
- [FlexContainer](Class-FlexContainer): has one layout for every size.
- [SafeAreaContainer](Class-SafeAreaContainer): avoids the notch and chooses no layout.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [rules](#rules)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [find_rule](#find_rule)<br>
&emsp;8.2\. [get_active_rule](#get_active_rule)<br>
9\. [Signal Descriptions](#signal-descriptions)<br>
&emsp;9.1\. [rule_changed](#rule_changed)<br>
10\. [Decisions](#decisions)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** compares its rules with its size and uses the layout that applies.
- **Does not:** hold a layout (that is [ResponsiveRule](Class-ResponsiveRule)) or place the children in it (that is [FlexContainer](Class-FlexContainer)).
- **Used by:** menus, HUDs and dialogs.
- **Data model:** [#1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1340), `ResponsiveContainer`

## Description

Set its own values, such as `direction`, for the smallest screen. Then add [rules](#rules) for larger ones.

- **Change:** at once and without animation, at the end of the frame. The children stay the same nodes and keep the focus.
- **Size:** it can always get as narrow as its narrowest layout, also while a wide one is used. Its height follows the layout in use.
- **Room:** in another container it needs "Fill", in a row "Expand" too.
- **One inside another:** works in any order, also with [FlexContainer](Class-FlexContainer), see [the guide](Responsive-Layouts).
- Use it only on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Array[ResponsiveRule]` | [rules](#rules) = `[]` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `ResponsiveRule` | [find_rule](#find_rule)(width: `int`, aspect_ratio: `float`) const |
| 0.4.0 | `ResponsiveRule` | [get_active_rule](#get_active_rule)() const |

## Signals

| Version | Signal |
|---|---|
| 0.4.0 | [rule_changed](#rule_changed)(rule: `ResponsiveRule`) |

## What Applies When

| When | What applies |
|---|---|
| Both limits of a rule are reached and its content fits | this rule |
| Several rules fit | the largest `min_width`, then the largest `min_aspect_ratio`, then the upper one in the list |
| No rule fits | the own values of the container, also if their content does not fit. A rule never changes them |
| The content changes at the same size | the rules are checked again. A layout without room is always left, and one that was left is not taken again in the same frame |
| A scroll bar makes the width swing around a limit | the narrower layout stays until the container gets a third width |
| One container is inside another | the outer one decides first, then the inner one by the width it got, both in the same frame |
| A child has "Expand" or `flex_basis` | both work along the direction: a width in a row, a height in a column |

## Property Descriptions

### rules
`Array[ResponsiveRule]` **rules** = `[]`
- `void set_rules(value: Array[ResponsiveRule])`
- `Array[ResponsiveRule] get_rules()`

The layouts to choose from. Without rules it is a normal [FlexContainer](Class-FlexContainer). You get a copy, so set the list again after a change. A change inside a rule counts at once.

In the inspector, a picture of every layout stands below the rules, and a child is offered "Expand" for every direction that the container or a rule uses.

On invalid input: an empty entry is skipped. The scene dock warns about it, about two rules with the same limits, and about a container that has no "Fill" and so stays as narrow as its content.

## Method Descriptions

### find_rule
`ResponsiveRule` **find_rule**(width: `int`, aspect_ratio: `float`) const

Returns the rule that would apply to this width of the container and this [ratio of the visible picture](Class-ResponsiveRule#min_aspect_ratio), and `null` if none does. Nothing changes on the screen. Use it to [test sizes you do not have](Responsive-Layouts).

On invalid input: a negative width, or a ratio that is negative, `NAN` or `INF`, gives an error and returns `null`.

### get_active_rule
`ResponsiveRule` **get_active_rule**() const

Returns the rule that applies now, and `null` if the own values of the container count. In `_ready()` it is still `null`, because the container has no size before the end of the frame. Use [rule_changed](#rule_changed) there. It has no parameter that could be invalid.

## Signal Descriptions

### rule_changed
**rule_changed**(rule: `ResponsiveRule`)

Emitted when another rule applies, after the children have their new places. `rule` is `null` when the own values of the container count again. It also comes when a rule applies for the first time, and not while the container is hidden.

If your script changes children here, the container checks its rules again. A layout without room is always left. One that was left is not taken again in the same frame while the size stays the same, so a script cannot make it go on forever.

## Decisions

| Question | Decision |
|---|---|
| Why does it inherit from `FlexContainer`? | All layouts are there already, and its own values are the layout without a rule. |
| Why the largest limit and not the first in the list? | A wrong order cannot break a menu. |
| Why skip a layout that does not fit? | A longer translation would cut off a button. |
| Can it stand inside another one? | Yes, and each one measures its own width. |
| Can a rule hide a child? | Not yet. One line in [rule_changed](#rule_changed) does it. |
| Why no animation? | It would run on every step while a window is resized. Start a `Tween` in [rule_changed](#rule_changed). |

## Guides

- [Responsive layouts](Responsive-Layouts): the examples in GDScript, C# and C++

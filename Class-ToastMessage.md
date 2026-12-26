# ToastMessage

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

One short message for the player: text, look, time and priority.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Kind](#enum-kind)<br>
&emsp;4.2\. [enum Priority](#enum-priority)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [color](#color)<br>
&emsp;5.2\. [duration](#duration)<br>
&emsp;5.3\. [icon](#icon)<br>
&emsp;5.4\. [kind](#kind)<br>
&emsp;5.5\. [persistent](#persistent)<br>
&emsp;5.6\. [priority](#priority)<br>
&emsp;5.7\. [text](#text)<br>
&emsp;5.8\. [title](#title)<br>
6\. [Decisions](#decisions)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds what one toast says and how it wants to be shown.
- **Does not:** know if it waits or shows (that is [ToastServer](Class-ToastServer)), or draw itself (that is [ToastView](Class-ToastView)).
- **Used by:** the user's scripts, [ToastServer](Class-ToastServer), [ToastView](Class-ToastView).
- **Data model:** [#1245](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1245), `ToastMessage`

## Description

Use it if a toast needs more than one line of text. For a plain text, [ToastServer.push_text](Class-ToastServer#push_text) creates it for you.

- **As a file:** save it as `.tres` and send it from several scripts. All of them use the same object, so call `duplicate()` before you change one.
- **While it shows:** a change of text, title, icon, color or kind is visible at once. A new `duration` or `persistent` starts its time again. A new `priority` changes its place in the queue.
- **Translation:** `title` and `text` go through the translations of the game when they are shown, like the text of a `Label`. For a text with numbers, use `tr()` yourself.
- **Plain text:** markup is not read, so a player name with brackets does no harm.

Change a toast that shows on the main thread. From another thread, create a new one and send it. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Color` | [color](#color) = `Color(0, 0, 0, 0)` |
| 0.4.0 | `TimeSpan` | [duration](#duration) = `TimeSpan(0, 0, 0, 0, 0)` |
| 0.4.0 | `Texture2D` | [icon](#icon) = `null` |
| 0.4.0 | `Kind` | [kind](#kind) = `0` |
| 0.4.0 | `bool` | [persistent](#persistent) = `false` |
| 0.4.0 | `Priority` | [priority](#priority) = `1` |
| 0.4.0 | `String` | [text](#text) = `""` |
| 0.4.0 | `String` | [title](#title) = `""` |

## Enumerations

### enum Kind

In C#: `ToastMessage.KindEnum`, because the property has the same name.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `KIND_INFO` | 0 | Something happened, such as "Rain tomorrow". |
| 0.4.0 | `KIND_SUCCESS` | 1 | Something worked, such as "Game saved". |
| 0.4.0 | `KIND_WARNING` | 2 | Something may go wrong soon. |
| 0.4.0 | `KIND_ERROR` | 3 | Something went wrong. A screen reader says it at once. |
| 0.4.0 | `KIND_MAX` | 4 | Number of values. |

### enum Priority

In C#: `ToastMessage.PriorityEnum`.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `PRIORITY_LOW` | 0 | Comes last and is dropped first. |
| 0.4.0 | `PRIORITY_NORMAL` | 1 | The usual case. |
| 0.4.0 | `PRIORITY_HIGH` | 2 | Comes first. If all places are taken, a less important toast makes room. |
| 0.4.0 | `PRIORITY_MAX` | 3 | Number of values. |

## Property Descriptions

### color
`Color` **color** = `Color(0, 0, 0, 0)`
- `void set_color(value: Color)`
- `Color get_color()`

Color of the stripe and of the icon of the kind. A transparent color, as at the start, means the color of the kind in the theme. High contrast colors of the player win over it. No input is invalid.

### duration
`TimeSpan` **duration** = `TimeSpan(0, 0, 0, 0, 0)`
- `void set_duration(value: TimeSpan)`
- `TimeSpan get_duration()`

How long the toast is on the screen. 0 means [ToastServer.default_duration](Class-ToastServer#default_duration). On invalid input: a negative duration gives an error and changes nothing.

### icon
`Texture2D` **icon** = `null`
- `void set_icon(value: Texture2D)`
- `Texture2D get_icon()`

Picture in front of the text. It keeps its own colors. With `null`, the theme gives the icon of the kind. No input is invalid.

### kind
`Kind` **kind** = `0`
- `void set_kind(value: Kind)`
- `Kind get_kind()`

Sets color and icon, and how a screen reader speaks. It does not change the priority. On invalid input: an unknown number gives an error and changes nothing.

### persistent
`bool` **persistent** = `false`
- `void set_persistent(value: bool)`
- `bool is_persistent()`

If `true`, the toast stays until a script or the player closes it. `duration` does not count then. It takes a place all the time, so use it for one state such as "Connection lost". No input is invalid.

### priority
`Priority` **priority** = `1`
- `void set_priority(value: Priority)`
- `Priority get_priority()`

Who comes first, see [ToastServer](Class-ToastServer#description). On invalid input: an unknown number gives an error and changes nothing.

### text
`String` **text** = `""`
- `void set_text(value: String)`
- `String get_text()`

The message. It wraps and ends with dots after `max_text_lines` lines. On invalid input: empty is fine if there is a title. Without both, [ToastServer.push_toast](Class-ToastServer#push_toast) gives an error. If both become empty while it shows, the toast is closed.

### title
`String` **title** = `""`
- `void set_title(value: String)`
- `String get_title()`

A line above the text, or empty. It does not wrap and ends with dots if it is too long. On invalid input: see [text](#text).

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not `Toast`? | Projects with a class of their own called `Toast` would get an error. (decided by the agent, 2026-12-20) | `class_name Toast` goes on working. |
| Why `Kind` and not `Severity` as in the editor? | "Success" is not severe. (decided by the agent, 2026-12-20) | `ToastMessage.KIND_SUCCESS` |
| Does an error have a high priority by itself? | No. "Seed not found" can wait. (decided by the agent, 2026-12-20) | `toast.priority = ToastMessage.PRIORITY_HIGH` |
| Why a property `persistent`, when 0 could mean "stays"? | Someone who forgets the time would get a toast that never goes. (decided by the agent, 2026-12-20) | `toast.persistent = true` |
| Can `text` have BBCode? | No. Names of players come into it. Draw it with a scene of your own. (decided by the agent, 2026-12-20) | `_create_toast_control()` of `ToastView` |

## Example

**GDScript**
```gdscript
func warn_storage(places: int) -> void:
	var toast := ToastMessage.new()
	toast.title = "Storage almost full"
	toast.text = "Only %d of 100 places are free." % places
	toast.kind = ToastMessage.KIND_WARNING
	toast.duration = TimeSpan.from_seconds(6)
	ToastServer.push_toast(toast)
```

**C#**
```csharp
public void WarnStorage(int places)
{
    var toast = new ToastMessage
    {
        Title = "Storage almost full",
        Text = $"Only {places} of 100 places are free.",
        Kind = ToastMessage.KindEnum.Warning,
        Duration = Godot.TimeSpan.FromSeconds(seconds: 6),
    };
    ToastServer.PushToast(toast: toast);
}
```

## Guides

- [Toasts](Toasts)

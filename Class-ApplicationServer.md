# ApplicationServer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Says what happens to the whole game: focus lost and back, gone to the background and back.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [background_entered()](#background_entered)<br>
&emsp;4.2\. [background_exited()](#background_exited)<br>
&emsp;4.3\. [focus_entered()](#focus_entered)<br>
&emsp;4.4\. [focus_exited()](#focus_exited)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [is_application_in_background](#is_application_in_background)<br>
6\. [Decisions](#decisions)<br>
&emsp;6.1\. [Why a server and not `SceneTree`?](#why-a-server-and-not-scenetree)<br>
&emsp;6.2\. [Why not only Godot's notification?](#why-not-only-godots-notification)<br>
&emsp;6.3\. [Why "entered" and "exited"?](#why-entered-and-exited)<br>
&emsp;6.4\. [`Window` has `focus_entered` too. What is the difference?](#window-has-focus_entered-too-what-is-the-difference)<br>
&emsp;6.5\. [Is there a question for the focus?](#is-there-a-question-for-the-focus)<br>
&emsp;6.6\. [How does a script play it without a phone?](#how-does-a-script-play-it-without-a-phone)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** reports focus and background of the game, the same on every platform.
- **Does not:**
  - pause the game, stop the sound or save my data. The script that listens does that.
  - report a single window (that is [Window](Class-Window)).
  - send notifications of the device.
- **Used by:** scripts. [StatisticsServer](Class-StatisticsServer) and [AchievementsServer](Class-AchievementsServer) save right after its signals.
- **Data model:** [#1046](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1046), `ApplicationServer`

## Description

An engine singleton, ready in every script. No node and no setting is needed.

**In the background** means: the system has paused the game, or no window of it can be seen.

| Platform | In the background |
|---|---|
| Android | another app, home screen, locked screen, also behind a permission dialog |
| iOS | another app, home screen, locked screen |
| Web | another tab, minimized browser, closed tab |
| Windows, Linux (X11) | all windows minimized |
| macOS | all windows minimized, hidden or fully covered |
| Linux (Wayland) | the desktop reports that the window is not shown; not every desktop does |

Picture-in-picture is not the background, the game is still visible.

**In focus** means: the game gets the keyboard. A click into another program ends it, a click into another window of the same game does not. On the web it is the focus of the canvas, so a click beside the game ends it too.

A game in the background is never in focus. So the order is always the same:

1. The player leaves: `focus_exited`, then `background_entered`.
2. The player is back: `background_exited`, then `focus_entered`.

A game starts in focus and not in the background. So the first signal is always `focus_exited`. Each pair alternates, nothing comes twice in a row.

- **Never:** the editor, and a server without a window, report nothing.
- **Threads:** all signals come on the main thread. Ask and connect there too.
- **Own main loop:** a game with its own `MainLoop` instead of `SceneTree` gets no signals.
- **Web:** also sends `NOTIFICATION_APPLICATION_PAUSED` and `NOTIFICATION_APPLICATION_RESUMED` now. The desktop does not, because a minimized game runs on.

**GDScript**

The server lives longer than a scene. In C#, disconnect in `_ExitTree()` as above. In GDScript, connect a function of the node instead of a lambda.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [is_application_in_background](#is_application_in_background)() const |

## Signals

### background_entered()

Emitted once when the game goes to the background.

- Save here, directly in the function. Deferred calls still run. Code after an `await` runs when the player is back, or never.
- Be quick. iOS ends a game that needs more than about 5 seconds.
- Statistics and achievements save right after the signal, unless their auto-save is `Never`.
- Not emitted when the game closes. Use `NOTIFICATION_WM_CLOSE_REQUEST` for that.
- An error in one connected function does not stop the others.

### background_exited()

Emitted once when the player is back. It never comes without `background_entered` before it. If the system ended the game, the game starts anew and the signal does not come.

### focus_entered()

Emitted once when the game is in focus again. It never comes without `focus_exited` before it, so not at the start of the game.

### focus_exited()

Emitted once when the game loses the focus. On the desktop the game is often still visible then. Every `background_entered` has a `focus_exited` before it, at once or earlier.

## Method Descriptions

### is_application_in_background
`bool` **is_application_in_background**() const

Returns `true` from just before `background_entered` until just before `background_exited`. `false` at the start, in the editor and on a server without a window. No parameters, so there is no invalid input.

## Decisions

### Why a server and not `SceneTree`?

The system talks to the whole game, not to a scene. The names get short, and everything stands on one page.

```gdscript
ApplicationServer.focus_exited.connect(close_chat)
```

### Why not only Godot's notification?

A minimized desktop game is not paused. `PAUSED` would be wrong there and would stop old scripts.

```gdscript
func _notification(what: int) -> void:
	if what == NOTIFICATION_APPLICATION_PAUSED:
		print("Phone or web")  # never on the desktop
```

### Why "entered" and "exited"?

Godot names such pairs like this, as in `mouse_entered` and in `focus_entered` of `Window`.

### `Window` has `focus_entered` too. What is the difference?

`Window` speaks for one window. A click from the game into its own inventory window ends the focus of the first window, but not the focus of the game.

```gdscript
get_window().focus_exited.connect(close_tooltip)  # this window
ApplicationServer.focus_exited.connect(close_chat)  # the whole game
```

### Is there a question for the focus?

No. `get_window().has_focus()` answers it for a game with one window.

### How does a script play it without a phone?

With the button **Simulate Background** in the Game workspace, or by sending the notification:

```gdscript
get_tree().notification(NOTIFICATION_APPLICATION_PAUSED)
print(ApplicationServer.is_application_in_background())  # true
get_tree().notification(NOTIFICATION_APPLICATION_RESUMED)
```

## Example

```gdscript
func _ready() -> void:
	ApplicationServer.background_entered.connect(save_game)
	ApplicationServer.background_exited.connect(show_pause_menu)
```

**C#**
```csharp
public override void _Ready()
{
    ApplicationServer.BackgroundEntered += SaveGame;
    ApplicationServer.BackgroundExited += ShowPauseMenu;
}

public override void _ExitTree()
{
    ApplicationServer.BackgroundEntered -= SaveGame;
    ApplicationServer.BackgroundExited -= ShowPauseMenu;
}
```

## Guides

- [App in the background](App-In-Background)

# App in the background

> **Status:** 🟡 Planned · Docs: [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944) · Version: 0.4.0

A player gets a call, switches the browser tab or minimizes the window. Your game hears about it once, in time to save. This page adds it to a small platformer. Related: [[Class-SceneTree]], [[Statistics]], [[Achievements]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Save when the player leaves](#1-save-when-the-player-leaves)<br>
&emsp;3.2\. [2. Save when the player closes the window too](#2-save-when-the-player-closes-the-window-too)<br>
&emsp;3.3\. [3. Show the pause menu when the player is back](#3-show-the-pause-menu-when-the-player-is-back)<br>
&emsp;3.4\. [4. Mute the music of a minimized game](#4-mute-the-music-of-a-minimized-game)<br>
&emsp;3.5\. [5. How long was the player away?](#5-how-long-was-the-player-away)<br>
&emsp;3.6\. [6. Ask at any time](#6-ask-at-any-time)<br>
&emsp;3.7\. [7. Test it without a phone](#7-test-it-without-a-phone)<br>
&emsp;3.8\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.9\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the game: the player comes back and finds the pause menu.

![Phone with the running level, the home screen and the pause menu after the return](images/App-In-Background/game-phone.png)

In the editor: the button **Simulate Background** in the Game workspace.

![Toolbar of the Game workspace with the new button off, on and disabled](images/App-In-Background/game-workspace.png)

<!-- chapter 3: real screenshots instead of the sketches -->

## Data model and files

The engine stores nothing. The example saves one file, `user://savegame.cfg`:

```ini
[player]
level=3
coins=42
```

## Use it

### 1. Save when the player leaves

Put this into an autoload, so it works in every scene.

**GDScript**
```gdscript
extends Node

var level := 3
var coins := 42

func _ready() -> void:
	get_tree().application_background_entered.connect(save_game)

func save_game() -> void:
	var file := ConfigFile.new()
	file.set_value("player", "level", level)
	file.set_value("player", "coins", coins)
	file.save("user://savegame.cfg")
```

**C#**
```csharp
using Godot;

public partial class SaveGame : Node
{
    private int _level = 3;
    private int _coins = 42;

    public override void _Ready()
    {
        GetTree().ApplicationBackgroundEntered += Save;
    }

    public override void _ExitTree()
    {
        GetTree().ApplicationBackgroundEntered -= Save;
    }

    private void Save()
    {
        var file = new ConfigFile();
        file.SetValue("player", "level", _level);
        file.SetValue("player", "coins", _coins);
        file.Save("user://savegame.cfg");
    }
}
```

Save directly in the function. After an `await` it can be too late. [[Statistics]] and [[Achievements]] save by themselves.

### 2. Save when the player closes the window too

Closing is not the background. Call the same function:

```gdscript
func _notification(what: int) -> void:
	if what == NOTIFICATION_WM_CLOSE_REQUEST:
		save_game()
```

```csharp
public override void _Notification(int what)
{
    if (what == NotificationWMCloseRequest)
    {
        Save();
    }
}
```

### 3. Show the pause menu when the player is back

```gdscript
func _ready() -> void:
	get_tree().application_background_entered.connect(func(): get_tree().paused = true)
	get_tree().application_background_exited.connect($PauseMenu.show)
```

```csharp
public override void _Ready()
{
    GetTree().ApplicationBackgroundEntered += OnLeft;
    GetTree().ApplicationBackgroundExited += OnReturned;
}

public override void _ExitTree()
{
    GetTree().ApplicationBackgroundEntered -= OnLeft;
    GetTree().ApplicationBackgroundExited -= OnReturned;
}

private void OnLeft() => GetTree().Paused = true;

private void OnReturned() => GetNode<Control>("PauseMenu").Show();
```

A multiplayer game does not pause. Leave that line out.

### 4. Mute the music of a minimized game

A desktop game runs on, so its music does too.

```gdscript
func _ready() -> void:
	get_tree().application_background_entered.connect(func(): AudioServer.set_bus_mute(0, true))
	get_tree().application_background_exited.connect(func(): AudioServer.set_bus_mute(0, false))
```

```csharp
private void OnLeft() => AudioServer.SetBusMute(0, true);

private void OnReturned() => AudioServer.SetBusMute(0, false);
```

### 5. How long was the player away?

```gdscript
var left_at := 0.0

func on_left() -> void:
	left_at = Time.get_unix_time_from_system()

func on_returned() -> void:
	print("Away for %d seconds" % (Time.get_unix_time_from_system() - left_at))
```

```csharp
private double _leftAt;

private void OnLeft() => _leftAt = Time.GetUnixTimeFromSystem();

private void OnReturned() => GD.Print($"Away for {(int)(Time.GetUnixTimeFromSystem() - _leftAt)} seconds");
```

A player can change the clock of the device. Do not give rewards for this number alone.

### 6. Ask at any time

```gdscript
if not get_tree().is_application_in_background():
	show_hint("A friend is online")
```

```csharp
if (!GetTree().IsApplicationInBackground())
{
    ShowHint("A friend is online");
}
```

### 7. Test it without a phone

1. Start the game and open the Game workspace.
2. Press **Simulate Background**. The game gets the signal and saves.
3. Press it again. The pause menu opens.

The game runs on while the button is pressed. A phone would stop it: press **Suspend** as well to see that.

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| The signal does not come on a click into another window | The game is still visible. | Use `NOTIFICATION_APPLICATION_FOCUS_OUT`. |
| The save is missing after closing the browser tab at once | The browser ended the page too early. | Save important things when they happen, not only here. |
| The save is missing on a phone | The code waited with `await`. | Save directly in the function. |
| The signal comes behind a permission dialog | Android pauses the game there. | Nothing, the player is back right after it. |

### C++ (GDExtension)

<!-- chapter 3: example -->

## Example

<!-- chapter 3: embed the example of the test project -->

## Further

- What counts as background on each platform: [[Class-SceneTree]].
- Web: files must be in `user://`. The engine writes them to the browser right after the signal.
- Web, export with the game on its own thread (`proxy_to_pthread`): the signal comes one frame later, a save can be lost.
- Issue: [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

## Measurements

<!-- chapter 3: time per frame on the desktop, time to save on Android -->

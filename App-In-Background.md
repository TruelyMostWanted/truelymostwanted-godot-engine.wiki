# App in the background

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

A player gets a call, switches the browser tab or minimizes the window. Your game hears about it once, in time to save. This page adds it to a small platformer. Related: [[Class-ApplicationServer]], [[Class-Window]], [[Statistics]], [[Achievements]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Save when the player leaves](#1-save-when-the-player-leaves)<br>
&emsp;3.2\. [2. Save when the player closes the window too](#2-save-when-the-player-closes-the-window-too)<br>
&emsp;3.3\. [3. Show the pause menu when the player is back](#3-show-the-pause-menu-when-the-player-is-back)<br>
&emsp;3.4\. [4. Mute the music of a minimized game](#4-mute-the-music-of-a-minimized-game)<br>
&emsp;3.5\. [5. Turn the music down when the player clicks away](#5-turn-the-music-down-when-the-player-clicks-away)<br>
&emsp;3.6\. [6. Follow the window on the desktop](#6-follow-the-window-on-the-desktop)<br>
&emsp;3.7\. [7. How long was the player away?](#7-how-long-was-the-player-away)<br>
&emsp;3.8\. [8. Ask at any time](#8-ask-at-any-time)<br>
&emsp;3.9\. [9. Test it without a phone](#9-test-it-without-a-phone)<br>
&emsp;3.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;3.11\. [C++ (GDExtension)](#c-gdextension)<br>
4\. [Example](#example)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it

In the game: the player comes back and finds the pause menu.

![Phone with the running level, the home screen and the pause menu after the return](images/App-In-Background/game-phone.png)

On the desktop: what comes when the player minimizes, maximizes or clicks away.

![Four desktops with the game minimized, back, maximized and behind another window, each with its signals](images/App-In-Background/desktop-windows.png)

The pause menu in the example game on Windows, after the player is back:

![The example game on Windows with the pause menu after the return](images/App-In-Background/shot-game-back.png)

In the editor: the button **Simulate Background** in the Game workspace.

![Toolbar of the Game workspace with the new button off, on and disabled](images/App-In-Background/game-workspace.png)

![The button Simulate Background with its tooltip in the Game workspace](images/App-In-Background/shot-simulate-background.png)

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
	ApplicationServer.background_entered.connect(save_game)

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
        ApplicationServer.BackgroundEntered += Save;
    }

    public override void _ExitTree()
    {
        ApplicationServer.BackgroundEntered -= Save;
    }

    private void Save()
    {
        var file = new ConfigFile();
        file.SetValue(section: "player", key: "level", value: _level);
        file.SetValue(section: "player", key: "coins", value: _coins);
        file.Save(path: "user://savegame.cfg");
    }
}
```

Save directly in the function. After an `await` it can be too late. [[Statistics]] and [[Achievements]] save by themselves, unless their auto-save is `Never`.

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
	ApplicationServer.background_entered.connect(on_left)
	ApplicationServer.background_exited.connect(on_returned)

func on_left() -> void:
	get_tree().paused = true

func on_returned() -> void:
	$PauseMenu.show()
```

```csharp
public override void _Ready()
{
    ApplicationServer.BackgroundEntered += OnLeft;
    ApplicationServer.BackgroundExited += OnReturned;
}

public override void _ExitTree()
{
    ApplicationServer.BackgroundEntered -= OnLeft;
    ApplicationServer.BackgroundExited -= OnReturned;
}

private void OnLeft() => GetTree().Paused = true;

private void OnReturned() => GetNode<Control>(path: "PauseMenu").Show();
```

A multiplayer game does not pause. Leave that line out.

`ApplicationServer` lives longer than a scene. Connect a function of the node, as here. A lambda can stay connected when the scene is gone.

### 4. Mute the music of a minimized game

A desktop game runs on, so its music does too. Add one line to each of the two functions of step 3.

```gdscript
func on_left() -> void:
	get_tree().paused = true
	AudioServer.set_bus_mute(0, true)

func on_returned() -> void:
	$PauseMenu.show()
	AudioServer.set_bus_mute(0, false)
```

```csharp
private void OnLeft()
{
    GetTree().Paused = true;
    AudioServer.SetBusMute(busIdx: 0, enable: true);
}

private void OnReturned()
{
    GetNode<Control>(path: "PauseMenu").Show();
    AudioServer.SetBusMute(busIdx: 0, enable: false);
}
```

### 5. Turn the music down when the player clicks away

The game is still visible, but the player types in a chat window. That is the focus, not the background. A click into another window of the same game does not count.

```gdscript
func _ready() -> void:
	ApplicationServer.focus_exited.connect(on_focus_lost)
	ApplicationServer.focus_entered.connect(on_focus_back)

func on_focus_lost() -> void:
	AudioServer.set_bus_volume_db(0, -12.0)

func on_focus_back() -> void:
	AudioServer.set_bus_volume_db(0, 0.0)
```

```csharp
public override void _Ready()
{
    ApplicationServer.FocusExited += OnFocusLost;
    ApplicationServer.FocusEntered += OnFocusBack;
}

public override void _ExitTree()
{
    ApplicationServer.FocusExited -= OnFocusLost;
    ApplicationServer.FocusEntered -= OnFocusBack;
}

private void OnFocusLost() => AudioServer.SetBusVolumeDb(busIdx: 0, volumeDb: -12.0f);

private void OnFocusBack() => AudioServer.SetBusVolumeDb(busIdx: 0, volumeDb: 0.0f);
```

When the player leaves for good, both come: first `focus_exited`, then `background_entered`. On the way back it is the other way round.

### 6. Follow the window on the desktop

A game with its own title bar changes the icon of its button. The player can also maximize with a double click or a shortcut, so listen to the window.

```gdscript
func _ready() -> void:
	get_window().maximized.connect(on_maximized)
	get_window().restored.connect(on_restored)

func on_maximized() -> void:
	$TitleBar/Maximize.icon = preload("res://ui/restore.svg")

func on_restored() -> void:
	$TitleBar/Maximize.icon = preload("res://ui/maximize.svg")
```

```csharp
public override void _Ready()
{
    GetWindow().Maximized += OnMaximized;
    GetWindow().Restored += OnRestored;
}

public override void _ExitTree()
{
    GetWindow().Maximized -= OnMaximized;
    GetWindow().Restored -= OnRestored;
}

private void OnMaximized() => GetNode<Button>(path: "TitleBar/Maximize").Icon = GD.Load<Texture2D>(path: "res://ui/restore.svg");

private void OnRestored() => GetNode<Button>(path: "TitleBar/Maximize").Icon = GD.Load<Texture2D>(path: "res://ui/maximize.svg");
```

`minimized` is the third signal. Use it for one window, for example to stop a preview in a second window. To save, use `background_entered`: it works on every platform.

### 7. How long was the player away?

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

### 8. Ask at any time

```gdscript
if not ApplicationServer.is_application_in_background():
	show_hint("A friend is online")
```

```csharp
if (!ApplicationServer.IsApplicationInBackground())
{
    ShowHint(text: "A friend is online");
}
```

### 9. Test it without a phone

1. Start the game and open the Game workspace.
2. Press **Simulate Background**. The game gets `focus_exited` and `background_entered`, and saves.
3. Press it again. The game gets `background_exited` and `focus_entered`. The pause menu opens.

The game runs on while the button is pressed. A phone would stop it: press **Suspend** as well to see that.

The game inside the editor cannot be minimized. To test step 6, run it in its own window.

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| `background_entered` does not come on a click into another window | The game is still visible. | Use `focus_exited`. |
| `focus_entered` does not come at the start | The game starts in focus. | Call your function once in `_ready()`. |
| `minimized` does not come | On phones, on the web and inside the editor there is no such window. On Linux with Wayland the desktop does not tell. | Use `background_entered`. |
| The save is missing after closing the browser tab at once | The browser ended the page too early. | Save important things when they happen, not only here. |
| The save is missing on a phone | The code waited with `await`. | Save directly in the function. |
| The signal comes behind a permission dialog | Android pauses the game there. | Nothing, the player is back right after it. |

### C++ (GDExtension)

`ApplicationServer` is reached by its name, so godot-cpp needs no regenerated `extension_api.json`. Register `SaveGame` in your extension like any other class and bind nothing else: `callable_mp` is enough.

```cpp
#include <godot_cpp/classes/config_file.hpp>
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class SaveGame : public Node {
    GDCLASS(SaveGame, Node)

    int level = 3;
    int coins = 42;

    void save_game() {
        Ref<ConfigFile> file;
        file.instantiate();
        file->set_value("player", "level", level);
        file->set_value("player", "coins", coins);
        file->save("user://savegame.cfg");
    }

protected:
    static void _bind_methods() {}

public:
    void _ready() override {
        Object *server = Engine::get_singleton()->get_singleton("ApplicationServer");
        server->connect("background_entered", callable_mp(this, &SaveGame::save_game));
    }
};
```

## Example

The platformer of this page in GDScript and C#: [`minimal-test-projects/app-in-background`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/app-in-background)

## Further

- What counts as background on each platform: [[Class-ApplicationServer]].
- Web: files must be in `user://`. The engine writes them to the browser right after the signal.
- Web, export with the game on its own thread (`proxy_to_pthread`): the signal comes one frame later, a save can be lost.
- Issue: [#944](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/944)

## Measurements

| What | Expected | Measured |
|---|---|---|
| Time per frame on the desktop | no number planned | not measured |
| Time to save on Android | no number planned | not measured |

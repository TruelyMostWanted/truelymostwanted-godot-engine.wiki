# Toasts

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

A toast is a short message that goes away by itself, such as "Game saved". `ToastServer` keeps the messages in order, and a `ToastView` in your HUD shows them. This page adds them to a farm game. Every name is explained in [[Class-ToastServer]], [[Class-ToastMessage]] and [[Class-ToastView]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Add the place](#1-add-the-place)<br>
&emsp;4.2\. [2. Send a message](#2-send-a-message)<br>
&emsp;4.3\. [3. Say more](#3-say-more)<br>
&emsp;4.4\. [4. Let important messages through](#4-let-important-messages-through)<br>
&emsp;4.5\. [5. Change a message while it shows](#5-change-a-message-while-it-shows)<br>
&emsp;4.6\. [6. Hold messages in a cutscene](#6-hold-messages-in-a-cutscene)<br>
&emsp;4.7\. [7. Choose what a click does](#7-choose-what-a-click-does)<br>
&emsp;4.8\. [8. Play a sound, keep a list](#8-play-a-sound-keep-a-list)<br>
&emsp;4.9\. [9. Show achievements in the same queue](#9-show-achievements-in-the-same-queue)<br>
&emsp;4.10\. [10. Give it your look](#10-give-it-your-look)<br>
&emsp;4.11\. [11. Let the player decide](#11-let-the-player-decide)<br>
&emsp;4.12\. [12. Send from a thread](#12-send-from-a-thread)<br>
&emsp;4.13\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.14\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| A short message that the player may miss | A toast |
| A question, or a text the player has to read | A dialog, such as `ConfirmationDialog` |
| What a person says | [[Subtitles]] |
| A message inside the editor | `EditorToaster` |

## Where you see it

On the desktop the messages stand between the blocks of the HUD, on a phone below them. The example on the desktop:

![The farm game with four toasts between the blocks of the HUD](images/Toasts/shot-farm.png)

A message has one of four kinds. Each has its own icon and color:

![Toasts in high contrast, with long texts, with an own scene and as an achievement](images/Toasts/shot-states.png)

## Data model and files

Waiting messages are never saved. A message that several scripts send can be a file, here `res://toasts/storage_full.tres`:

```
[gd_resource type="ToastMessage" format=3]

[resource]
title = "Storage almost full"
text = "Only 8 of 100 places are free."
kind = 2
duration = TimeSpan(0, 0, 0, 6, 0)
```

## Use it

### 1. Add the place

1. Add a `ToastView` to your HUD, best in a `CanvasLayer`. Call it `Toasts`.
2. It fills its parent. Drag it to the free room between your blocks, or set its anchors.
3. Choose `Horizontal Alignment` and `Vertical Alignment`. The sample messages show place and look.

![The 2D editor with three sample toasts and the inspector of ToastView](images/Toasts/shot-editor.png)

Add one to every scene that has its own HUD. Messages survive the change of the scene.

### 2. Send a message

One line, from any script:

**GDScript**
```gdscript
# farm.gd
extends Node2D

func save() -> void:
	ToastServer.push_text("Game saved", ToastMessage.KIND_SUCCESS)

func harvest() -> void:
	ToastServer.push_text("Carrot harvested")
```

**C#**
```csharp
// Farm.cs
using Godot;

public partial class Farm : Node2D
{
    public void Save()
    {
        ToastServer.PushText(text: "Game saved", kind: ToastMessage.KindEnum.Success);
    }

    public void Harvest()
    {
        ToastServer.PushText(text: "Carrot harvested");
    }
}
```

Harvest 12 carrots quickly, and one message shows "x12".

### 3. Say more

Title, icon, color and time are in a `ToastMessage`:

```gdscript
@export var friend_icon: Texture2D

func greet(friend_name: String) -> void:
	var toast := ToastMessage.new()
	toast.text = "%s is online" % friend_name
	toast.icon = friend_icon
	toast.color = Color.ORCHID
	toast.duration = TimeSpan.from_seconds(6)
	ToastServer.push_toast(toast)
```

```csharp
[Export] public Texture2D FriendIcon { get; set; }

public void Greet(string friendName)
{
    var toast = new ToastMessage
    {
        Text = $"{friendName} is online",
        Icon = FriendIcon,
        Color = Colors.Orchid,
        Duration = Godot.TimeSpan.FromSeconds(seconds: 6),
    };
    ToastServer.PushToast(toast: toast);
}
```

Or send the file from above:

```gdscript
ToastServer.push_toast(preload("res://toasts/storage_full.tres"))
```

```csharp
ToastServer.PushToast(toast: GD.Load<ToastMessage>(path: "res://toasts/storage_full.tres"));
```

### 4. Let important messages through

Three messages show at once, the others wait. A message with a high priority does not wait: a less important one makes room and comes back later.

```gdscript
var _lost: ToastMessage

func _on_connection_lost() -> void:
	_lost = ToastMessage.new()
	_lost.title = "Connection lost"
	_lost.text = "Trying again..."
	_lost.kind = ToastMessage.KIND_ERROR
	_lost.priority = ToastMessage.PRIORITY_HIGH
	_lost.persistent = true
	ToastServer.push_toast(_lost)

func _on_connection_back() -> void:
	ToastServer.close_toast(_lost)
```

```csharp
private ToastMessage _lost;

private void OnConnectionLost()
{
    _lost = new ToastMessage
    {
        Title = "Connection lost",
        Text = "Trying again...",
        Kind = ToastMessage.KindEnum.Error,
        Priority = ToastMessage.PriorityEnum.High,
        Persistent = true,
    };
    ToastServer.PushToast(toast: _lost);
}

private void OnConnectionBack()
{
    ToastServer.CloseToast(toast: _lost);
}
```

`persistent` keeps the message until you close it. The player can click it away too.

![Three places taken, then an important message takes the place of the oldest](images/Toasts/shot-queue.png)

### 5. Change a message while it shows

```gdscript
var _progress: ToastMessage

func _on_download_started() -> void:
	_progress = ToastServer.push_text("Loading the map")
	_progress.persistent = true

func _on_download_progress(percent: int) -> void:
	_progress.text = "Loading the map, %d %%" % percent

func _on_download_finished() -> void:
	_progress.text = "The map is ready"
	_progress.kind = ToastMessage.KIND_SUCCESS
	_progress.persistent = false
```

```csharp
private ToastMessage _progress;

private void OnDownloadStarted()
{
    _progress = ToastServer.PushText(text: "Loading the map");
    _progress.Persistent = true;
}

private void OnDownloadProgress(int percent)
{
    _progress.Text = $"Loading the map, {percent} %";
}

private void OnDownloadFinished()
{
    _progress.Text = "The map is ready";
    _progress.Kind = ToastMessage.KindEnum.Success;
    _progress.Persistent = false;
}
```

With `persistent` off, the message goes after its normal time.

### 6. Hold messages in a cutscene

```gdscript
func play_cutscene() -> void:
	ToastServer.paused = true
	$AnimationPlayer.play(&"intro")
	await $AnimationPlayer.animation_finished
	ToastServer.paused = false
```

```csharp
public async void PlayCutscene()
{
    var player = GetNode<AnimationPlayer>(path: "AnimationPlayer");
    ToastServer.Paused = true;
    player.Play(name: "intro");
    await ToSignal(source: player, signal: AnimationPlayer.SignalName.AnimationFinished);
    ToastServer.Paused = false;
}
```

Back in the main menu, `ToastServer.close_all_toasts()` removes what is left of the game.

### 7. Choose what a click does

A click or tap closes a message, and the resting mouse stops the time. If the player has to click things behind it, switch that off in the inspector: `Closable`.

A gamepad has no pointer, and messages never take the focus. If players shall close them, use a button of your own:

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed(&"close_messages"):
		ToastServer.close_all_toasts()
```

```csharp
public override void _UnhandledInput(InputEvent @event)
{
    if (@event.IsActionPressed(action: "close_messages"))
    {
        ToastServer.CloseAllToasts();
    }
}
```

### 8. Play a sound, keep a list

```gdscript
var old_messages: Array[ToastMessage] = []

func _ready() -> void:
	ToastServer.toast_shown.connect(_on_toast_shown)
	ToastServer.toast_closed.connect(_on_toast_closed)

func _on_toast_shown(toast: ToastMessage) -> void:
	if toast.kind == ToastMessage.KIND_ERROR:
		$ErrorSound.play()

func _on_toast_closed(toast: ToastMessage, reason: ToastServer.CloseReason) -> void:
	old_messages.append(toast)
```

```csharp
private readonly System.Collections.Generic.List<ToastMessage> _oldMessages = new();

public override void _Ready()
{
    ToastServer.ToastShown += OnToastShown;
    ToastServer.ToastClosed += OnToastClosed;
}

public override void _ExitTree()
{
    ToastServer.ToastShown -= OnToastShown;
    ToastServer.ToastClosed -= OnToastClosed;
}

private void OnToastShown(ToastMessage toast)
{
    if (toast.Kind == ToastMessage.KindEnum.Error)
    {
        GetNode<AudioStreamPlayer>(path: "ErrorSound").Play();
    }
}

private void OnToastClosed(ToastMessage toast, ToastServer.CloseReason reason)
{
    _oldMessages.Add(item: toast);
}
```

### 9. Show achievements in the same queue

Switch on `Show As Toast` in your `AchievementPopup`. The popup stays hidden and sends each achievement as a message. See [[Achievements]].

![The inspector of AchievementPopup with Show As Toast on](images/Toasts/shot-achievement-popup.png)

### 10. Give it your look

- **Colors, fonts, background:** theme items of `ToastView`, for all in your project theme or for one view in `Theme Overrides`. With high contrast, the colors of the player win.
- **A scene of your own:** put a script on the `ToastView`, and one on your scene.

The `ToastView` says which messages get the scene:

```gdscript
# farm_toasts.gd
extends ToastView

const CARROT_TOAST = preload("res://ui/carrot_toast.tscn")

func _create_toast_control(toast: ToastMessage) -> Control:
	if toast.kind != ToastMessage.KIND_INFO:
		return null  # the usual look
	var control := CARROT_TOAST.instantiate()
	control.toast = toast
	return control
```

```csharp
// FarmToasts.cs
using Godot;

public partial class FarmToasts : ToastView
{
    private static readonly PackedScene CarrotScene = GD.Load<PackedScene>(path: "res://ui/carrot_toast.tscn");

    public override Control _CreateToastControl(ToastMessage toast)
    {
        if (toast.Kind != ToastMessage.KindEnum.Info)
        {
            return null;  // the usual look
        }
        var control = CarrotScene.Instantiate<CarrotToast>();
        control.Toast = toast;
        return control;
    }
}
```

The scene `carrot_toast.tscn` is a `PanelContainer` with a `Label` called `Text`. Its script shows the counter: harvest 12 carrots quickly, and "+12" stands below the text.

```gdscript
# carrot_toast.gd
extends PanelContainer

var toast: ToastMessage

func _ready() -> void:
	ToastServer.toast_repeated.connect(_on_toast_repeated)
	toast.changed.connect(_on_toast_changed, CONNECT_DEFERRED)  # A thread may change the text.
	_on_toast_changed()

func _on_toast_changed() -> void:
	_show_count(ToastServer.get_repeat_count(toast))

func _on_toast_repeated(repeated: ToastMessage, count: int) -> void:
	if repeated == toast:
		_show_count(count)

func _show_count(count: int) -> void:
	$Text.text = toast.text if count < 2 else "%s\n+%d" % [toast.text, count]
```

```csharp
// CarrotToast.cs
using Godot;

public partial class CarrotToast : PanelContainer
{
    public ToastMessage Toast { get; set; }

    private Callable _changed;

    public override void _Ready()
    {
        ToastServer.ToastRepeated += OnToastRepeated;
        _changed = Callable.From(OnToastChanged);
        Toast.Connect(signal: Resource.SignalName.Changed, callable: _changed, flags: (uint)ConnectFlags.Deferred);  // A thread may change the text.
        OnToastChanged();
    }

    public override void _ExitTree()
    {
        ToastServer.ToastRepeated -= OnToastRepeated;
        Toast.Disconnect(signal: Resource.SignalName.Changed, callable: _changed);
    }

    private void OnToastChanged()
    {
        ShowCount(count: ToastServer.GetRepeatCount(toast: Toast));
    }

    private void OnToastRepeated(ToastMessage toast, long count)
    {
        if (toast == Toast)
        {
            ShowCount(count: count);
        }
    }

    private void ShowCount(long count)
    {
        GetNode<Label>(path: "Text").Text = count < 2 ? Toast.Text : $"{Toast.Text}\n+{count}";
    }
}
```

### 11. Let the player decide

A screen reader reads messages without any work. If the player wants less motion, nothing slides. For everyone else, add two options to your menu:

```gdscript
func _ready() -> void:
	$HUD/SpeakToasts.toggled.connect(AccessibilitySettingsServer.set_speak_toasts)
	$HUD/SlowToasts.toggled.connect(_on_slow_toasts_toggled)

func _on_slow_toasts_toggled(on: bool) -> void:
	ToastServer.default_duration = TimeSpan.from_seconds(8 if on else 4)
```

```csharp
public override void _Ready()
{
    GetNode<CheckButton>(path: "HUD/SpeakToasts").Toggled += on => AccessibilitySettingsServer.SetSpeakToasts(enabled: on);
    GetNode<CheckButton>(path: "HUD/SlowToasts").Toggled += on => ToastServer.DefaultDuration = Godot.TimeSpan.FromSeconds(seconds: on ? 8 : 4);
}
```

The start values for the whole project are in Project Settings > GUI > Toasts. See [[Accessibility-Settings]] for saving the options of the player.

![The project settings of GUI > Toasts with Default Duration 4 s and Max Waiting Count 20](images/Toasts/shot-project-settings.png)

### 12. Send from a thread

`push_text()` and `push_toast()` work in every thread. The message shows at the end of the frame:

```gdscript
func _load_level() -> void:  # runs in a Thread
	var level := load("res://levels/winter.tscn")
	ToastServer.push_text("The winter level is ready", ToastMessage.KIND_SUCCESS)
```

```csharp
private void LoadLevel()  // runs in a thread
{
    var level = GD.Load<PackedScene>(path: "res://levels/winter.tscn");
    ToastServer.PushText(text: "The winter level is ready", kind: ToastMessage.KindEnum.Success);
}
```

### When something goes wrong

| What you see | Reason | What to do |
|---|---|---|
| Nothing shows, and after 3 seconds a warning names `ToastView` | No visible `ToastView` is in the scene tree | Add one to the HUD of this scene |
| Nothing shows, no warning | `ToastServer.paused` is on | Set it to `false` after the cutscene |
| "A toast needs a text or a title" | The text was empty | Check the text before you send it |
| Fewer messages than `max_visible_count` | The room is too small | Make the control higher |
| Some messages never come | More than 20 were waiting | Give them a higher priority, or raise `gui/toasts/max_waiting_count` |
| A click does not reach the game | A message is in front of it | Switch off `Closable` |

### C++ (GDExtension)

A GDExtension calls the same names. This block is not compiled by the test project.

```cpp
#include <godot_cpp/classes/toast_message.hpp>
#include <godot_cpp/classes/toast_server.hpp>

using namespace godot;

void save_game() {
    ToastServer::get_singleton()->push_text("Game saved", ToastMessage::KIND_SUCCESS);

    Ref<ToastMessage> toast;
    toast.instantiate();
    toast->set_title("Storage almost full");
    toast->set_text("Only 8 of 100 places are free.");
    toast->set_kind(ToastMessage::KIND_WARNING);
    ToastServer::get_singleton()->push_toast(toast);
}
```

## Example

The farm of this page is a scene in the test project, in GDScript and in C#: [minimal-test-projects/toasts](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/toasts).

## Further

- **Platforms:** Windows, Linux, macOS, Android, iOS and web, also without threads. On the web the browser does not report a notch, so leave room at the top of the control.
- **Split screen:** only one `ToastView` shows messages at a time.
- **Colors from tokens:** [#938](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/938) can fill the theme colors. Toasts do not need it.
- Related: [[Class-ToastServer]], [[Class-ToastMessage]], [[Class-ToastView]], [[Class-AchievementPopup]], [[Class-AccessibilitySettings]]
- Issue: [#939](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/939)

## Measurements

| Check | Expected | Measured |
|---|---|---|
| Frame time without messages | 0.310 ms, a build without toasts | 0.310 ms |
| 10,000 equal messages in one frame | less than 16.67 ms | 3.71 ms |
| 10,000 different messages in one frame | less than 16.67 ms | 8.23 ms |

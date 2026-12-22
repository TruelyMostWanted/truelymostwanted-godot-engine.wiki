# Device Notifications

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)

A device notification is a message of the phone or the desktop, such as "Your carrots are ripe". On phones it also comes while the game is closed. This page adds one to a farm game. Every name is explained in [[Class-DeviceNotificationServer]].

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Prepare the Android export](#1-prepare-the-android-export)<br>
&emsp;4.2\. [2. Ask and plan](#2-ask-and-plan)<br>
&emsp;4.3\. [3. Take it back](#3-take-it-back)<br>
&emsp;4.4\. [4. Go to the field after a tap](#4-go-to-the-field-after-a-tap)<br>
&emsp;4.5\. [5. Show a message now](#5-show-a-message-now)<br>
&emsp;4.6\. [6. Try it from the editor](#6-try-it-from-the-editor)<br>
&emsp;4.7\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.8\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## When to use it

| You want | Take |
|---|---|
| To tell a player who has left the game | A device notification |
| A short message inside the running game | [[Toasts]] |
| To save or pause when the player leaves | [[App-In-Background]] |
| To tell your nodes that night falls | [[Scene-Notifications]] |

## Where you see it

The game asks, the message comes, and a tap leads to the field:

![Sketch of a farm game on a phone: the question, the message on the lock screen, the field after the tap, and the game after a no](images/Device-Notifications/phone-flow.png)

On Windows it shows only while the game runs:

![Sketch of a Windows desktop: a message of the farm game over the browser](images/Device-Notifications/desktop-windows.png)

<!-- chapter 3: screenshots images/Device-Notifications/android.png, ios.png, windows.png -->

## Data model and files

A message is a name, a title and a text. You choose the name, best with the part of the game in front:

| Name | Title | Text |
|---|---|---|
| `farm/carrots` | Your carrots are ripe | 12 plants are waiting. |
| `farm/market` | The market opens | Sell your carrots for the next 10 minutes. |

The same name replaces the old message. You save nothing: the phone keeps planned messages until their time.

## Use it

### 1. Prepare the Android export

Open **Project > Export**, choose your Android preset and set:

1. **Permissions > Post Notifications:** on. Without it, the player is never asked.
2. **Permissions > Receive Boot Completed:** on. Then a message survives a restart of the phone.
3. **Launcher Icons > Adaptive Monochrome:** your icon in one color on a clear ground. It is the small icon of the message.

![Sketch of the Android export options with the icon and both permissions](images/Device-Notifications/export-android.png)

iOS and Windows need no setting.

### 2. Ask and plan

Ask when the player understands why, here after planting. The system asks only once or twice in the life of the game.

**GDScript**
```gdscript
# farm.gd
extends Node2D

func plant_carrots() -> void:
	if not DeviceNotificationServer.is_scheduling_supported():
		return

	if DeviceNotificationServer.get_permission_state() == DeviceNotificationServer.PERMISSION_STATE_NOT_ASKED:
		DeviceNotificationServer.request_permission()
		await DeviceNotificationServer.permission_answered

	var error := DeviceNotificationServer.schedule_notification(
			"farm/carrots", tr("Your carrots are ripe"), tr("12 plants are waiting."), TimeSpan.from_hours(4))
	if error == ERR_UNAUTHORIZED:
		$HUD/Hint.text = tr("Switch on messages in the settings of your phone.")
```

**C#**
```csharp
// Farm.cs
using Godot;

public partial class Farm : Node2D
{
    public async void PlantCarrots()
    {
        if (!DeviceNotificationServer.IsSchedulingSupported())
            return;

        if (DeviceNotificationServer.GetPermissionState() == DeviceNotificationServer.PermissionState.NotAsked)
        {
            DeviceNotificationServer.RequestPermission();
            await ToSignal(source: DeviceNotificationServer.Singleton, signal: DeviceNotificationServerInstance.SignalName.PermissionAnswered);
        }

        Error error = DeviceNotificationServer.ScheduleNotification(
            id: "farm/carrots",
            title: Tr(message: "Your carrots are ripe"),
            text: Tr(message: "12 plants are waiting."),
            delay: Godot.TimeSpan.FromHours(hours: 4));
        if (error == Error.Unauthorized)
            GetNode<Label>(path: "HUD/Hint").Text = Tr(message: "Switch on messages in the settings of your phone.");
    }
}
```

- The text is stored as it is. A player who changes the language later gets the old one.
- Do you save the time when the carrots are ripe? `ripe_at - DateTime.now()` is the `delay`.

### 3. Take it back

The player harvests early, so the message must not come. It works also after the game was closed and opened again.

**GDScript**
```gdscript
func harvest() -> void:
	DeviceNotificationServer.cancel_notification("farm/carrots")

func start_new_game() -> void:
	DeviceNotificationServer.cancel_all_notifications()
```

**C#**
```csharp
public void Harvest()
{
    DeviceNotificationServer.CancelNotification(id: "farm/carrots");
}

public void StartNewGame()
{
    DeviceNotificationServer.CancelAllNotifications();
}
```

To see what is planned, for example for a list in the options:

**GDScript**
```gdscript
for id in DeviceNotificationServer.get_scheduled_ids():
	print(id)  # farm/carrots
```

**C#**
```csharp
foreach (string id in DeviceNotificationServer.GetScheduledIds())
    GD.Print(id); // farm/carrots
```

### 4. Go to the field after a tap

Connect in `_ready()` of the main scene or an autoload. The signal also comes when the tap started the game.

**GDScript**
```gdscript
func _ready() -> void:
	DeviceNotificationServer.notification_opened.connect(_on_notification_opened)

func _on_notification_opened(id: String) -> void:
	if id == "farm/carrots":
		$Camera2D.position = $CarrotField.position
```

**C#**
```csharp
public override void _Ready()
{
    DeviceNotificationServer.NotificationOpened += OnNotificationOpened;
}

public override void _ExitTree()
{
    DeviceNotificationServer.NotificationOpened -= OnNotificationOpened;
}

private void OnNotificationOpened(string id)
{
    if (id == "farm/carrots")
        GetNode<Camera2D>(path: "Camera2D").Position = GetNode<Node2D>(path: "CarrotField").Position;
}
```

Does your farm load only after a menu? Then it was not there for the signal. Ask in its `_ready()`: `DeviceNotificationServer.get_last_opened_id()`.

### 5. Show a message now

The market opens while the player looks at another window. This also works on Windows:

**GDScript**
```gdscript
func open_market() -> void:
	if DeviceNotificationServer.is_supported() and not get_window().has_focus():
		DeviceNotificationServer.show_notification("farm/market", "The market opens", "Sell your carrots for the next 10 minutes.")
```

**C#**
```csharp
public void OpenMarket()
{
    if (DeviceNotificationServer.IsSupported() && !GetWindow().HasFocus())
        DeviceNotificationServer.ShowNotification(id: "farm/market", title: "The market opens", text: "Sell your carrots for the next 10 minutes.");
}
```

### 6. Try it from the editor

1. Run the project. It plays a phone: you have to ask first, and the answer is yes.
2. Plant. On Windows the message shows at once. On every system the Output has a line with the real time.
3. Harvest. The name is gone from `get_scheduled_ids()`.

![Sketch of a run from the editor: the game, the message on Windows and the line in the Output](images/Device-Notifications/editor-try.png)

Before a release, test on a real phone: close the game, wait for the message, tap it. With `TimeSpan.from_minutes(1)` you do not wait long. Android may still take its time.

### When something goes wrong

| You see | It means |
|---|---|
| `ERR_UNAVAILABLE` | This platform cannot do it. Ask `is_scheduling_supported()` first. |
| `ERR_UNAUTHORIZED` | The player was not asked yet or said no. |
| An error in the console | An empty name or title, a `delay` that is not longer than zero, or more than 64 planned messages. |
| Android never asks | "Post Notifications" is off in the export. The log says so. |
| A strange small icon | "Adaptive Monochrome" is empty in the export. |
| Android is late | The system collects messages to save battery. Until it shows, `cancel_notification()` still stops it. |
| Nothing comes on some phones | The battery settings of the phone hold the game back, or the player used "Force stop". |

![Sketch of a script with completion and of three mistakes in the debugger](images/Device-Notifications/script-and-errors.png)

### C++ (GDExtension)

`call()` reaches the server without a new `extension_api.json`:

```cpp
#include <godot_cpp/classes/engine.hpp>

Object *Farm::notifications() {
	return Engine::get_singleton()->get_singleton("DeviceNotificationServer");
}

void Farm::_ready() {
	notifications()->connect("notification_opened", callable_mp(this, &Farm::_on_notification_opened));
}

void Farm::open_market() {
	notifications()->call("show_notification", "farm/market", "The market opens", "Sell your carrots for the next 10 minutes.");
}

void Farm::harvest() {
	notifications()->call("cancel_notification", "farm/carrots");
}

void Farm::_on_notification_opened(const String &p_id) {
	if (p_id == "farm/carrots") {
		show_field();
	}
}
```

`schedule_notification()` needs a `TimeSpan`. It is a type of this engine, so regenerate `extension_api.json` with it first.

<!-- chapter 3: embed of the C++ example with schedule_notification() -->

## Example

<!-- chapter 3: link to the folder device-notifications in the test project -->

## Further

- **Android, iOS:** show and plan. **Windows:** show, while the game runs. **macOS, Linux:** as soon as Godot can show a message there. **Web:** not supported.
- One tap listener on iOS: a plugin that listens too can take the place of the engine.
- Pictures, buttons and repeating messages: the plugin [Notification Scheduler](https://github.com/godot-mobile-plugins/godot-notification-scheduler) has pictures and repeating ones on Android and iOS.
- Related: [[Toasts]], [[App-In-Background]], [[Scene-Notifications]], [[Class-DisplayServer]]
- Issue: [#1115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1115)

## Measurements

<!-- chapter 3: how late messages come on Android and iOS, Expected | Measured -->

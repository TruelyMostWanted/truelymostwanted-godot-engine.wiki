# EventPad

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1239](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1239)

**Inherits:** [Pad](Class-Pad) < [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A pad that sends events.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [events](#events)<br>
&emsp;5.2\. [events_when_off](#events_when_off)<br>
6\. [Open Names](#open-names)<br>
7\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** sends the events of a [NamedEvents](Class-NamedEvents) file when it is pressed, and others when it goes off.
- **Does not:** know keys and notes (that is [Pad](Class-Pad)), share the look with other pads (that is [PadConfig](Class-PadConfig)), hold the events (that is [NamedEvents](Class-NamedEvents)), bring them to the listeners (that is [EventServer](Class-EventServer)), or call one certain function (that is [CallablePad](Class-CallablePad)).
- **Used by:** scenes with a board of events and the user's scripts.
- **Data model:** [#1380](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1380), `EventPad`.

## Description

Use an `EventPad` if several objects should react to one press and the pad should know none of them. The pad "Dragon" sends `dragon/appears`. The roar and the spawner listen with `EventServer.add_listener()`. If exactly one function should run, take [CallablePad](Class-CallablePad). Text, color, key and MIDI note are set on the pad, or in a [PadConfig](Class-PadConfig).

- **One press (`toggle_mode` off):** every press sends `events`.
- **On and off (`toggle_mode` on):** `events` go out when the pad goes on, `events_when_off` when it goes off. The pad stays lit while it is on.
- **Only one (`button_group`):** the old pad goes off first and sends its `events_when_off`. Then the new one sends its `events`. A lit pad that stays lit sends nothing, also when it is pressed again.
- **Sender:** the pad itself. A listener can ask it for `get_press_velocity()`, or listen only to this pad.
- **Order with `toggle_mode` off:** `_pressed()` of your own script, the events, the signal `pressed`.
- **Order with `toggle_mode` on:** `_toggled()` of your own script, the events, the signal `toggled`. Then `_pressed()` and the signal `pressed`.
- **Several events:** they go out from top to bottom, each one to all its listeners before the next.
- **Look:** box, tint and text color come from [Pad](Class-Pad#theme-properties). A `panel` that a theme sets for `Pad` holds here too.
- **By script:** `press()` presses the pad. `button_pressed` switches it with its events, `set_pressed_no_signal()` without them.

What happens if something is wrong. The other events of the pad still go out in each case:

| Case | What happens |
|---|---|
| Nobody listens, or the listener was freed | Nothing, without an error. The tab "Events" of the debugger shows 0 listeners. |
| A listener wants another type of value | An error with the event and the function, the other listeners still hear it. |
| An event without a name | An error on each press, it is not sent. |
| A name that is not in the project's list | One warning per name with the closest name, the event is sent. |

Nothing is sent in the editor, and nothing while the pad is outside the scene tree. So a pad that is lit when the scene starts sends nothing, and neither does one that leaves the scene. A listener may give the pad other events or remove it with `queue_free()`: the events of this press still go out. It works the same on all platforms and on the web. Use it from the main thread.

**GDScript**
```gdscript
func _ready() -> void:
	EventServer.add_listener(&"dragon/appears", _on_dragon_appears)

	var dragon := NamedEvent.new()
	dragon.event_name = &"dragon/appears"
	dragon.payload = 2

	var pad := EventPad.new()
	pad.text = "Dragon"
	pad.color = Color.TOMATO
	pad.events = NamedEvents.new()
	pad.events.events = [dragon]
	add_child(pad)

func _on_dragon_appears(sender: Object, event: StringName, payload: int) -> void:
	print(payload, " dragons")
```

**C#**
```csharp
public override void _Ready()
{
    var listener = Callable.From<GodotObject, StringName, int>(action: OnDragonAppears);
    EventServer.AddListener(@event: "dragon/appears", listener: listener);

    var dragon = new NamedEvent { EventName = "dragon/appears", Payload = 2 };

    AddChild(node: new EventPad
    {
        Text = "Dragon",
        Color = Colors.Tomato,
        Events = new NamedEvents { Events = [dragon] },
    });
}

private void OnDragonAppears(GodotObject sender, StringName eventName, int payload)
{
    GD.Print($"{payload} dragons");
}
```

The inspector shows a warning at the node in these cases:

| Warning | Why |
|---|---|
| No events at all | Pressing the pad does nothing. |
| An event without a name | It cannot be sent. |
| A name that is not in `application/events/declared_names` | Often a typing mistake. Not checked while that list is empty. |
| `events_when_off` with `toggle_mode` off | These events are never sent. |

## Tutorials

- [Event-Boards](Event-Boards)

## Properties

| Type | Name | Default |
|---|---|---|
| `NamedEvents` | [events](#events) | `null` |
| `NamedEvents` | [events_when_off](#events_when_off) | `null` |

## Property Descriptions

### events
`NamedEvents` **events**

What the pad sends when it is pressed, or when it goes on with `toggle_mode`. Several pads can share the file. A change counts from the next press on.

On invalid input: `null`, or a file without events, sends nothing and gives no error.

### events_when_off
`NamedEvents` **events_when_off**

What the pad sends when it goes off: by a second press, by another pad of its `button_group`, or by a script. Only with `toggle_mode`. If it is `null`, the pad goes off and sends nothing.

On invalid input: the same as for `events`.

## Open Names

- `EventPad`: the name from #1239. One alternative: `EventServerPad`, longer, but nobody thinks of an `InputEvent`.
- `events_when_off`: the same form as `calls_when_off` of `CallablePad`. One alternative: `off_events`, shorter, but not found by typing `events`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why no warning if nobody listens? | That is normal for an event. The spawner may come with the next level. (decided by the agent, 2026-12-20) | Tab "Events": 0 listeners |
| Who is the sender? | The pad. So a listener can follow one pad or ask for its strength. (decided by the agent, 2026-12-20) | `EventServer.add_listener(&"dragon/appears", _on_dragon, pad)` |
| What if the event should come from somebody else? | Connect the press to the file and name the sender there. (decided by the agent, 2026-12-20) | `pad.pressed.connect(events.emit.bind(boss))` |
| Why does the second press not send `events` again? | A storm that starts twice never ends. `CallablePad` does the same. (decided by the agent, 2026-12-20) | `storm.events_when_off = storm_ended` |
| Why nothing for holding? | `Pad` does not know when a key or a MIDI note ends. For mouse and finger, the signals `button_down` and `button_up` work. (decided by the agent, 2026-12-20) | `pad.button_up.connect(stop.emit)` |

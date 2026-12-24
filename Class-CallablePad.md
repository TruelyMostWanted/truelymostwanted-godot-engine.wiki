# CallablePad

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#955](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/955)

**Inherits:** [Pad](Class-Pad) < [Button](https://docs.godotengine.org/en/stable/classes/class_button.html) < [BaseButton](https://docs.godotengine.org/en/stable/classes/class_basebutton.html) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A pad that calls functions by name.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [calls](#calls)<br>
&emsp;4.2\. [calls_when_off](#calls_when_off)<br>
5\. [Decisions](#decisions)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** runs the calls of a [NamedCalls](Class-NamedCalls) file when it is pressed, and others when it goes off.
- **Does not:** know keys and notes (that is [Pad](Class-Pad)), share the look with other pads (that is [PadConfig](Class-PadConfig)), hold the calls (that is [NamedCalls](Class-NamedCalls)), or find the functions (that is [CallableServer](Class-CallableServer)). For a plain button without color and MIDI, take [CallableButton](Class-CallableButton).
- **Used by:** scenes with a board of actions and the user's scripts.
- **Data model:** [#1369](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1369), `CallablePad`.

## Description

Use a `CallablePad` for a board of actions, such as "Next wave" or "Fog". The game registers its functions under a name in [CallableServer](Class-CallableServer). The pad calls them with the values from its file. It needs no script. Text, color, key and MIDI note are set on the pad, or in a [PadConfig](Class-PadConfig).

- **One action (`toggle_mode` off):** every press runs `calls`.
- **On and off (`toggle_mode` on):** `calls` run when the pad goes on, `calls_when_off` when it goes off. The pad stays lit while it is on.
- **Only one (`button_group`):** the old pad goes off first and runs its `calls_when_off`. Then the new one runs its `calls`. A lit pad that stays lit calls nothing, also when it is pressed again.
- **Order with `toggle_mode` off:** `_pressed()` of your own script, the calls, the signal `pressed`.
- **Order with `toggle_mode` on:** `_toggled()` of your own script, the calls, the signal `toggled`. Then `_pressed()` and the signal `pressed`.
- **Who was it:** turn on `append_source` of a call. The function then gets the pad as its last value and can ask `get_press_velocity()`.
- **Look:** box, tint and text color come from [Pad](Class-Pad#theme-properties). A `panel` that a theme sets for `Pad` holds here too.
- **By script:** `press()` presses the pad. `button_pressed` switches it with its calls, `set_pressed_no_signal()` without them.

What happens if something is wrong. The other calls of the pad still run in each case:

| Case | What happens |
|---|---|
| No function has the name, or its object was freed | One warning per name. Once a function is there, the next press calls it. |
| Too many, too few or wrong values | An error on each press, with the function and the reason. For a method of the engine only in the editor and in debug builds: a release game does not check the values, and too few can crash it. |
| A call without a name | An error on each press. |

Nothing is called in the editor, and nothing while the pad is outside the scene tree. So a pad that is lit when the scene starts calls nothing, and neither does one that leaves the scene. A function may give the pad other calls or remove it with `queue_free()`: the calls of this press still run to the end. It works the same on all platforms and on the web. Use it from the main thread.

The inspector shows a warning at the node in these cases:

| Warning | Why |
|---|---|
| No calls at all | Pressing the pad does nothing. |
| A call without a name | Nobody can be called. |
| A name that is not in `application/callables/declared_names` | Often a typing mistake. Not checked while that list is empty. |
| `calls_when_off` with `toggle_mode` off | These calls never run. |

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `NamedCalls` | [calls](#calls) = `null` |
| 0.4.0 | `NamedCalls` | [calls_when_off](#calls_when_off) = `null` |

## Property Descriptions

### calls
`NamedCalls` **calls**

Setter: `set_calls(calls: NamedCalls) -> void`. Getter: `get_calls() -> NamedCalls`.

What the pad calls when it is pressed, or when it goes on with `toggle_mode`. The calls run in their order. Several pads and buttons can share the file. A change counts from the next press on.

On invalid input: `null`, or a file without calls, calls nothing and gives no error. An empty entry in the file is left out.

### calls_when_off
`NamedCalls` **calls_when_off**

Setter: `set_calls_when_off(calls_when_off: NamedCalls) -> void`. Getter: `get_calls_when_off() -> NamedCalls`.

What the pad calls when it goes off: by a second press, by another pad of its `button_group`, or by a script. Only with `toggle_mode`. If it is `null`, the pad goes off and calls nothing. A disabled pad calls nothing, also when its group or a script switches it off.

On invalid input: the same as for `calls`.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why a class of its own, next to `CallableButton`? | A pad has color, MIDI and its settings in a file. Not every button should carry that. (decided by the agent, 2026-12-20) | `pad.midi_note = 36` |
| Why is a missing function only a warning? | That is how `CallableServer` does it for everyone. The function may come with the next level. (decided by the agent, 2026-12-20) | `CallableServer.has(&"arena/start_wave")` |
| Why does the second press not run `calls` again, as in `CallableButton`? | "Fog on" at the second press is never wanted. (decided by the agent, 2026-12-20) | `fog.calls_when_off = fog_off` |
| What if one function should do both? | It gets the pad and asks whether it is lit. Use the same file twice. (decided by the agent, 2026-12-20) | `set_fog(pad.button_pressed)` |
| Why nothing for holding? | `Pad` does not know when a key or a MIDI note ends. For mouse and finger, the signals `button_down` and `button_up` work. (decided by the agent, 2026-12-20) | `pad.button_up.connect(stop.run)` |
| How do I read what a function returns? | Not with a pad. A script asks the server. (decided by the agent, 2026-12-20) | `CallableServer.call_named(&"shop/buy", [7])` |

## Example

**GDScript**
```gdscript
func _ready() -> void:
	CallableServer.register_callable(&"shop/add_gold", _add_gold)

	var gold := NamedCall.new()
	gold.call_name = &"shop/add_gold"
	gold.arguments = [100]

	var pad := CallablePad.new()
	pad.text = "100 gold"
	pad.color = Color.GOLD
	pad.calls = NamedCalls.new()
	pad.calls.calls = [gold]
	add_child(pad)

func _add_gold(amount: int) -> void:
	print("Gold: ", amount)
```

**C#**
```csharp
public override void _Ready()
{
    CallableServer.RegisterCallable(name: "shop/add_gold", callable: Callable.From<int>(action: AddGold));

    var gold = new NamedCall { CallName = "shop/add_gold", Arguments = [100] };

    AddChild(node: new CallablePad
    {
        Text = "100 gold",
        Color = Colors.Gold,
        Calls = new NamedCalls { Calls = [gold] },
    });
}

private void AddGold(int amount)
{
    GD.Print($"Gold: {amount}");
}
```

## Guides

- [Action-Boards](Action-Boards)

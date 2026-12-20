# TTS Persona Settings

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#29](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/29) [!176](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/176)

The player's voice, speed and volume of your game's [text-to-speech](Text-to-Speech) personas, and the player's default persona, stored in `user://` and applied to `TTSServer` before the game speaks. `TTSPersonaSettingsServer` is the [settings server](Settings-Servers) for them.

To follow along, open the folder `tts-persona-settings/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/tts-persona-settings): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`guard_persona.tres`, `persona_list.tres`).

<!-- toc -->
**Contents**

1\. [The personas of the game](#the-personas-of-the-game)<br>
2\. [Project settings](#project-settings)<br>
3\. [The settings resource](#the-settings-resource)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A persona button](#a-persona-button)<br>
7\. [Further](#further)
<!-- /toc -->

## The personas of the game

Turn on **Project Settings > Audio > General > Text to Speech** and add your personas to `TTSServer` with `add_persona()` as usual. The player's version of a persona is a second layer on top: `TTSServer` uses it first, so your game code doesn't change.

![Project Settings, Audio > General with Text to Speech on](images/TTS-Persona-Settings/ps-audio-general.png)

## Project settings

**Project Settings > Settings > General** sets the folder and the default format of all settings files (see [Settings Servers](Settings-Servers)). Under **TTS Personas**, **File Name** and **Override Format** give the personas their own file name or format, for example CSV with one row per persona.

![Project Settings, Settings > TTS Personas](images/TTS-Persona-Settings/ps-settings-tts-personas.png)

## The settings resource

A `TTSPersonaSettings` holds one `TTSPersonaSetting` per persona the player changed or created: the values of a `TTSPersona`, and **Default** for the player's default persona. Removing a record brings the game's persona back. The defaults are empty, so only the player's changes are stored.

![Inspector of a TTSPersonaSetting record: narrator, language en, rate 1.5, Default on](images/TTS-Persona-Settings/insp-tts-persona-settings.png)

A stored voice that doesn't exist on the current device is kept; `TTSServer` picks a voice for the persona's language instead, and `get_missing_voice_personas()` names these personas for a hint in the menu.

## The file

After the [API example](#using-the-api) below, `user://settings/tts_personas.ini` holds the player's narrator, a copy of the game's narrator with the changed rate:

```ini
[root]
$type=TTSPersonaSettings
$format_version=1
metadata/settings_version=1
[root/personas/0]
persona_name=narrator
voice=
language=en
volume=50
pitch=1.0
rate=1.5
interrupt=false
default=true
```

Files written with the old type names `TTSPersonaListSettings` (with its personas `TTSPersonaSettings`) still load.

## Using the API

The examples assume the game added the personas `narrator` and `guard` with `TTSServer.add_persona()`, see [The personas of the game](#the-personas-of-the-game). Each change reaches `TTSServer` at once and is saved at the end of the frame; with `apply_mode = APPLY_MODE_MANUAL`, changes wait for `apply()`. In C#, `Apply()`, `Save()` and `Load()` of the base class go through `Singleton`. The C++ examples use `call()`, because godot-cpp only has classes for this engine's own types if you regenerate `extension_api.json` with it; they are not compiled for this page.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var personas := TTSPersonaSettingsServer

	# Set: the player's value of a game persona, and the player's default persona.
	personas.set_persona_value(&"narrator", &"rate", 1.5)
	personas.set_default_persona(&"narrator")

	# Get: the value the player hears, and the persona TTSServer uses.
	print(personas.get_persona_value(&"narrator", &"rate"))  # 1.5
	print(TTSServer.get_persona(&"narrator").rate)  # 1.5
	print(TTSServer.get_base_persona(&"narrator").rate)  # 1.0, the game's value
	print(personas.get_default_persona())  # narrator

	# In APPLY_MODE_MANUAL, changes wait for apply().
	personas.apply()
	# Autosave writes the file at the end of the frame; save() writes it now.
	personas.save()
	# load() reads the file into the pending values; apply() pushes them to the TTSServer.
	personas.load()
	personas.apply()
```
**C#**
```csharp
using Godot;

public partial class PersonaOptions : Node
{
    public override void _Ready()
    {
        // Set: the player's value of a game persona, and the player's default persona.
        TtsPersonaSettingsServer.SetPersonaValue("narrator", "rate", 1.5);
        TtsPersonaSettingsServer.SetDefaultPersona("narrator");

        // Get: the value the player hears, and the persona TtsServer uses.
        GD.Print(TtsPersonaSettingsServer.GetPersonaValue("narrator", "rate")); // 1.5
        GD.Print(TtsServer.GetPersona("narrator").Rate); // 1.5
        GD.Print(TtsServer.GetBasePersona("narrator").Rate); // 1, the game's value
        GD.Print(TtsPersonaSettingsServer.GetDefaultPersona()); // narrator

        // Methods of the base class SettingsServer go through Singleton.
        // In APPLY_MODE_MANUAL, changes wait for Apply().
        TtsPersonaSettingsServer.Singleton.Apply();
        // Autosave writes the file at the end of the frame; Save() writes it now.
        TtsPersonaSettingsServer.Singleton.Save();
        // Load() reads the file into the pending values; Apply() pushes them to the TtsServer.
        TtsPersonaSettingsServer.Singleton.Load();
        TtsPersonaSettingsServer.Singleton.Apply();
    }
}
```
**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/node.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

class PersonaOptions : public Node {
	GDCLASS(PersonaOptions, Node)

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		Object *personas = Engine::get_singleton()->get_singleton("TTSPersonaSettingsServer");
		Object *tts = Engine::get_singleton()->get_singleton("TTSServer");

		// Set: the player's value of a game persona, and the player's default persona.
		personas->call("set_persona_value", StringName("narrator"), StringName("rate"), 1.5);
		personas->call("set_default_persona", StringName("narrator"));

		// Get: the value the player hears, and the persona TTSServer uses.
		double rate = personas->call("get_persona_value", StringName("narrator"), StringName("rate"));
		Object *persona = tts->call("get_persona", StringName("narrator"));
		Object *base = tts->call("get_base_persona", StringName("narrator"));
		UtilityFunctions::print(rate, " ", persona->get("rate"), " ", base->get("rate")); // 1.5 1.5 1.0
		UtilityFunctions::print(personas->call("get_default_persona")); // narrator

		// In APPLY_MODE_MANUAL, changes wait for apply().
		personas->call("apply");
		// Autosave writes the file at the end of the frame; save() writes it now.
		personas->call("save");
		// load() reads the file into the pending values; apply() pushes them to the TTSServer.
		personas->call("load");
		personas->call("apply");
	}
};
```
Output (C# prints `1` for the game's value):

```text
1.5
1.5
1.0
narrator
```

`add_persona()` stores a persona only the player has, `remove_persona()` drops the player's version, and `reset_to_defaults()` brings back all personas of the game.

## A persona button

The button lists all personas, makes the player's pick the default persona, lets it speak and saves; it follows `settings_changed`, so it stays right after a reset.

1. Add an `OptionButton` to your options menu.
2. Attach the script below.

**GDScript**
```gdscript
class_name PersonaButton
extends OptionButton

func _ready() -> void:
	# All personas: the game's and the ones only the player has.
	for persona_name in TTSServer.get_persona_names():
		add_item(persona_name)
	_select_default()
	item_selected.connect(_on_item_selected)
	TTSPersonaSettingsServer.settings_changed.connect(_on_settings_changed)

func _on_item_selected(index: int) -> void:
	TTSPersonaSettingsServer.set_default_persona(get_item_text(index))
	if TTSServer.is_available():
		TTSServer.speak(get_item_text(index))  # Without a persona: the new default speaks.
	TTSPersonaSettingsServer.save()

func _on_settings_changed(_names: PackedStringArray) -> void:
	# Also called when a reset or a loaded file changed the personas.
	_select_default()

func _select_default() -> void:
	# The player's choice; nothing selected means the game's default persona.
	var default_name := String(TTSPersonaSettingsServer.get_default_persona())
	for i in item_count:
		if get_item_text(i) == default_name:
			select(i)  # select() doesn't emit item_selected: no loop
			return
	select(-1)
```
**C#**
```csharp
using Godot;

[GlobalClass]
public partial class PersonaButton : OptionButton
{
    public override void _Ready()
    {
        // All personas: the game's and the ones only the player has.
        foreach (string personaName in TtsServer.GetPersonaNames())
        {
            AddItem(personaName);
        }
        SelectDefault();
        ItemSelected += OnItemSelected;
        TtsPersonaSettingsServer.Singleton.SettingsChanged += OnSettingsChanged;
    }

    private void OnItemSelected(long index)
    {
        TtsPersonaSettingsServer.SetDefaultPersona(GetItemText((int)index));
        if (TtsServer.IsAvailable())
        {
            TtsServer.Speak(GetItemText((int)index)); // Without a persona: the new default speaks.
        }
        TtsPersonaSettingsServer.Singleton.Save();
    }

    private void OnSettingsChanged(string[] names)
    {
        // Also called when a reset or a loaded file changed the personas.
        SelectDefault();
    }

    private void SelectDefault()
    {
        // The player's choice; nothing selected means the game's default persona.
        string defaultName = TtsPersonaSettingsServer.GetDefaultPersona();
        for (int i = 0; i < ItemCount; i++)
        {
            if (GetItemText(i) == defaultName)
            {
                Select(i); // Select() doesn't emit ItemSelected: no loop
                return;
            }
        }
        Select(-1);
    }
}
```
**C++ (GDExtension)**

Register it with `GDREGISTER_RUNTIME_CLASS(PersonaButton);`, so that it runs in the game and not in the editor.

```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/classes/option_button.hpp>
#include <godot_cpp/variant/callable_method_pointer.hpp>

using namespace godot;

class PersonaButton : public OptionButton {
	GDCLASS(PersonaButton, OptionButton)

	Object *personas = nullptr;
	Object *tts = nullptr;

protected:
	static void _bind_methods() {}

public:
	void _ready() override {
		personas = Engine::get_singleton()->get_singleton("TTSPersonaSettingsServer");
		tts = Engine::get_singleton()->get_singleton("TTSServer");
		// All personas: the game's and the ones only the player has.
		TypedArray<StringName> names = tts->call("get_persona_names");
		for (int i = 0; i < names.size(); i++) {
			add_item(String(names[i]));
		}
		select_default();
		connect("item_selected", callable_mp(this, &PersonaButton::on_item_selected));
		personas->connect("settings_changed", callable_mp(this, &PersonaButton::on_settings_changed));
	}

	void on_item_selected(int64_t p_index) {
		personas->call("set_default_persona", StringName(get_item_text(p_index)));
		if (bool(tts->call("is_available"))) {
			tts->call("speak", get_item_text(p_index)); // Without a persona: the new default speaks.
		}
		personas->call("save");
	}

	void on_settings_changed(const PackedStringArray &p_names) {
		// Also called when a reset or a loaded file changed the personas.
		select_default();
	}

	void select_default() {
		// The player's choice; nothing selected means the game's default persona.
		String default_name = String(personas->call("get_default_persona"));
		for (int i = 0; i < get_item_count(); i++) {
			if (get_item_text(i) == default_name) {
				select(i); // select() doesn't emit item_selected: no loop
				return;
			}
		}
		select(-1);
	}
};
```

## Further

- [Settings Servers](Settings-Servers): [Apply and Cancel buttons](Settings-Servers#add-apply-and-cancel-buttons), [other file formats](Settings-Servers#choose-where-and-in-which-format-settings-are-stored), [failed loads](Settings-Servers#react-when-a-file-cant-be-loaded-or-saved).
- Class reference: [TTSPersonaSettingsServer](Class-TTSPersonaSettingsServer), [TTSPersonaSettings](Class-TTSPersonaSettings), [TTSPersonaSetting](Class-TTSPersonaSetting), [TTSPersona](Class-TTSPersona), [TTSServer](Class-TTSServer), [RecordSettingsServer](Class-RecordSettingsServer).
- [Text to Speech](Text-to-Speech): personas and speaking; [Accessibility Settings](Accessibility-Settings): spoken focus with a persona.
- Platforms: all. Linux needs Speech Dispatcher. Voice IDs differ per device; on the Web the browser loads its voices late, so ask `get_missing_voice_personas()` when the options menu opens.

Issue: #29

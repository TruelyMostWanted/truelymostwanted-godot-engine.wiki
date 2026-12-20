# Subtitle display

> [!IMPORTANT]
> **VERSION:** [0.2.2](Whats-New-0.2.2)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#323](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/323) [#324](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/324) [!430](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/430)

Show subtitles on screen with one node. `SubtitleLabel` shows the lines of a `SubtitlePlayer`, with speaker names and colors, and follows the player's accessibility settings (on or off, text size) by itself.

To follow along, open the folder `subtitle-display/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/subtitle-display): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Adding a SubtitleLabel](#adding-a-subtitlelabel)<br>
3\. [Speaker names and colors](#speaker-names-and-colors)<br>
4\. [Following the accessibility settings](#following-the-accessibility-settings)<br>
5\. [Captions](#captions)<br>
6\. [Visibility](#visibility)<br>
7\. [Preview in the editor](#preview-in-the-editor)<br>
8\. [Languages](#languages)<br>
9\. [Moving and removing](#moving-and-removing)<br>
10\. [Overlapping lines](#overlapping-lines)<br>
11\. [Platforms](#platforms)<br>
12\. [Further](#further)
<!-- /toc -->

## How it works

`SubtitleLabel` is a `RichTextLabel` that listens to a [SubtitlePlayer](Subtitle-Player). Whenever a segment starts or ends, it rebuilds its text from the segments visible now, one line each, in the order they started. Each line is the display text of the segment (translated, with brackets for sounds, notes for music, italics for narration), with the speaker's name and color for dialog.

![A SubtitleLabel in the Inspector: player, show speaker names, font size and Follow Accessibility Settings](images/Subtitle-Display/subtitle-label-inspector.png)

## Adding a SubtitleLabel

In the editor:

1. Add a `SubtitleLabel` node, for example under a `CanvasLayer` or a `Control` that covers the screen.
2. Set **Player** to the `SubtitlePlayer`. The player may come later in the scene.
3. Set the layout to **Anchor Preset > Bottom Wide**, move it up a little and set **Layout > Grow Direction > Vertical** to **Top**: long lines wrap and stay centered, more lines grow upwards.
4. Style it with the theme like any `RichTextLabel`: font and outline in **Theme Overrides > Fonts / Constants**, a background in the style box `normal`. Only the text size is a property: `font_size`.

In code:

**GDScript**
```gdscript
func _ready():
	var label := SubtitleLabel.new()
	add_child(label) # First: get_path_to() needs a common ancestor.
	label.player = label.get_path_to($SubtitlePlayer)
	label.font_size = 36
	label.set_anchors_and_offsets_preset(Control.PRESET_BOTTOM_WIDE, Control.PRESET_MODE_MINSIZE, 48)
	label.grow_vertical = Control.GROW_DIRECTION_BEGIN
```

**C#**
```csharp
public override void _Ready()
{
    var label = new SubtitleLabel();
    AddChild(label);
    label.Player = label.GetPathTo(GetNode("SubtitlePlayer"));
    label.FontSize = 36;
    label.SetAnchorsAndOffsetsPreset(Control.LayoutPreset.BottomWide, Control.LayoutPresetMode.Minsize, 48);
    label.GrowVertical = Control.GrowDirection.Begin;
}
```

**C++ (GDExtension)**
```cpp
void MyScene::_ready() {
    SubtitleLabel *label = memnew(SubtitleLabel);
    add_child(label);
    label->set_player(label->get_path_to(get_node<Node>("SubtitlePlayer")));
    label->set_font_size(36);
    label->set_anchors_and_offsets_preset(Control::PRESET_BOTTOM_WIDE, Control::PRESET_MODE_MINSIZE, 48);
    label->set_v_grow_direction(Control::GROW_DIRECTION_BEGIN);
}
```

## Speaker names and colors

A dialog line with a speaker starts with the name (`Anna: Hello`). Names and colors come from the project's speakers ([Dialogue speakers](Dialogue-Speakers)): a segment whose `speaker` is the id of a `DialogueSpeaker` in `SubtitleServer.speakers` (ignoring case) shows the speaker's translated `display_name` in its `color`. A color with alpha `0`, the default, and unknown speakers use the theme's text color, and so do closed captions. Set `show_speaker_names` to `false` to show colors only.

**GDScript**
```gdscript
var anna := DialogueSpeaker.new()
anna.id = &"Anna"
anna.color = Color.GOLD
SubtitleServer.speakers.add_speaker(anna)
label.show_speaker_names = false
```

**C#**
```csharp
var anna = new DialogueSpeaker();
anna.Id = "Anna";
anna.Color = Colors.Gold;
SubtitleServer.Speakers.AddSpeaker(anna);
label.ShowSpeakerNames = false;
```

**C++ (GDExtension)**
```cpp
Ref<DialogueSpeaker> anna;
anna.instantiate();
anna->set_id("Anna");
anna->set_color(Color(1, 0.84, 0));
SubtitleServer::get_singleton()->get_speakers()->add_speaker(anna);
label->set_show_speaker_names(false);
```

## Following the accessibility settings

With `follow_accessibility_settings` (the default), the label shows nothing while `AccessibilitySettings.subtitles_enabled` is off, drops closed captions while `AccessibilitySettings.captions_enabled` is off, and its text size is `font_size` scaled by `subtitle_scale` and `font_size_factor`. It reacts at once when the player changes these in the options menu. `get_display_font_size()` returns the size in use. Turn the option off for a line that must always show, for example a tutorial hint:

**GDScript**
```gdscript
print(label.get_display_font_size()) # font_size * subtitle scale * font size factor
label.follow_accessibility_settings = false # Always on, always font_size.
```

**C#**
```csharp
GD.Print(label.GetDisplayFontSize());
label.FollowAccessibilitySettings = false;
```

**C++ (GDExtension)**
```cpp
UtilityFunctions::print(label->get_display_font_size());
label->set_follow_accessibility_settings(false);
```

## Captions

Closed captions are sounds, reactions, music and lyrics. The player turns them off in the options menu with `AccessibilitySettings.captions_enabled`, which keeps speech. For the game itself, `SubtitleServer.captions_enabled = false` drops them on every track and `SubtitleServer.enabled = false` hides everything. The label updates at once on all three (signals `captions_enabled_changed` and `enabled_changed`). `get_subtitle_text()` returns the BBCode the label shows now.

**GDScript**
```gdscript
AccessibilitySettingsServer.set_captions_enabled(false) # The player's choice.
SubtitleServer.captions_enabled = false # The game's switch for all tracks.
print(label.get_subtitle_text())
```

**C#**
```csharp
AccessibilitySettingsServer.SetCaptionsEnabled(false);
SubtitleServer.CaptionsEnabled = false;
GD.Print(label.GetSubtitleText());
```

**C++ (GDExtension)**
```cpp
AccessibilitySettingsServer::get_singleton()->set_captions_enabled(false);
SubtitleServer::get_singleton()->set_captions_enabled(false);
UtilityFunctions::print(label->get_subtitle_text());
```

## Visibility

While the game runs, the label hides itself while no line is shown, so a background style box disappears with the text. To hide subtitles yourself, hide a parent node: the label's own `visible` is managed by the label. In the editor the label stays visible so you can place and style it.

## Preview in the editor

While you edit a scene, a `SubtitleLabel` shows a sample line, so you can place and style it without playing anything. Set it in the Inspector under **Preview**: `preview_speaker` (default `Speaker`, uses `show_speaker_names` and the color of the speaker with this id in [`SubtitleServer.speakers`](Class-SubtitleServer#speakers)) and `preview_text` (default `The subtitle line appears here.`). The preview shows only in the editor and only while no real line is visible; a running game never shows it.

![The Preview group of a SubtitleLabel in the Inspector](images/Subtitles/insp-subtitle-label-preview.png)

Here the preview line "Anna: Where did you put the map?" sits in the 2D editor, in the color of the speaker `Anna` (`DialogueSpeaker.color`).

![A SubtitleLabel in the 2D editor showing the preview line in the speaker's color](images/Subtitles/label-editor-preview.png)

**GDScript**
```gdscript
var label := SubtitleLabel.new()
label.preview_speaker = &"Anna"
label.preview_text = "Where are we?"
SubtitleServer.speakers.add_speaker(anna) # anna: DialogueSpeaker with id "Anna" and color Color.GOLD
```

**C#**
```csharp
var label = new SubtitleLabel();
label.PreviewSpeaker = "Anna";
label.PreviewText = "Where are we?";
SubtitleServer.Speakers.AddSpeaker(anna); // anna: DialogueSpeaker with id "Anna" and color Colors.Gold
```

**C++ (GDExtension)**
```cpp
SubtitleLabel *label = memnew(SubtitleLabel);
label->set_preview_speaker("Anna");
label->set_preview_text("Where are we?");
```

## Languages

The lines follow the locale of the `subtitles` channel when `Subtitle.auto_translate` is on (see [Subtitle languages](Subtitles#translating-subtitles)). A change of that locale updates the line on screen at once. Speaker names are translated too, in the same domain with the context `speaker` (see [speaker names](Subtitles#speaker-names)). The label translates only there: its `auto_translate_mode` is `Disabled` and read-only, so a line is never translated a second time in the interface domain.

## Moving and removing

The label resolves `player` again when it re-enters the tree (reparenting does not run `_ready()` again) and when the player leaves the tree. A player freed in the middle of a line clears the label at the next frame.

## Overlapping lines

Segments that overlap in time are shown together, one line each, the one that started first on top. The label grows with its lines (`fit_content`).

## Platforms

| Platform | SubtitleLabel |
|---|---|
| Windows | ✓ |
| Linux | ✓ |
| macOS | ✓ |
| Android | ✓ |
| iOS | ✓ |
| Web | ✓ |

**Limits**

- `SubtitleSegment.placement` is not applied: put the label where you want subtitles.
- The text is not saved with the scene and is read-only in the Inspector; the label writes it itself.
- Builds with `disable_advanced_gui=yes` have no `SubtitleLabel`, like `RichTextLabel`.

## Further

- Class reference: [SubtitleLabel](Class-SubtitleLabel), [SubtitlePlayer](Class-SubtitlePlayer), [SubtitleServer](Class-SubtitleServer), [AccessibilitySettingsServer](Class-AccessibilitySettingsServer).
- Guides: [Subtitles](Subtitles), [Subtitle player](Subtitle-Player), [Accessibility settings](Accessibility-Settings), [Subtitle languages](Subtitles#translating-subtitles).

Issues: #324, #445

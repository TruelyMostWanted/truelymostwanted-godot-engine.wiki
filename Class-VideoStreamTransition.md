# VideoStreamTransition

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Describes how a video player changes from one film to the next.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum Mode](#enum-mode)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [color](#color)<br>
&emsp;6.2\. [duration](#duration)<br>
&emsp;6.3\. [fade_in_duration](#fade_in_duration)<br>
&emsp;6.4\. [fade_out_duration](#fade_out_duration)<br>
&emsp;6.5\. [material](#material)<br>
&emsp;6.6\. [mode](#mode)<br>
7\. [Decisions](#decisions)
<!-- /toc -->

## Responsibility

- **Does:** holds the kind of the change, its times, its color or its shader.
- **Does not:** know the films (that is [VideoStreamTransitionRule](Class-VideoStreamTransitionRule)), run the change (that is `transition_to()` of [VideoStreamPlayer](Class-VideoStreamPlayer#transitions-and-playlists)), or change scenes (that is [TransitionScreen](Class-TransitionScreen)).
- **Used by:** the user's scripts, rules and lists, the player and its playlist.
- **Data model:** [#{{D06}}](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/{{D06}}), `VideoStreamTransition`

## Description

Use it if one film follows another, such as the films of an intro or the channels of a TV. Save it as a file, set it in the inspector, and give it to `transition_to()` or to a rule of a [VideoStreamTransitions](Class-VideoStreamTransitions).

- **In the inspector:** five small pictures above the values show the change. Values that the mode does not use are hidden. They stay saved.
- **Sound:** the sounds change in the same time as the pictures. In a crossfade, both together stay equally loud.
- **Shared:** it does not know how far a change is. Many players can use the same file at the same time.
- **During a change:** the player reads the values when the change starts. Later edits count from the next change on.
- **In a playlist:** the change ends exactly with the old film. A crossfade therefore starts the next film early. With `MODE_FADE_OUT_IN`, the fade out ends with the old film. Each time is at most half of the shorter film.
- **Work for the device:** `MODE_CROSSFADE` and `MODE_SHADER` decode two films at once. `MODE_CUT` and `MODE_FADE_OUT_IN` play one at a time, so take them for phones and the web.

Use it on the main thread. It works the same on all platforms.

**GDScript**
```gdscript
func show_story() -> void:
	var through_black := VideoStreamTransition.new()
	through_black.mode = VideoStreamTransition.MODE_FADE_OUT_IN
	through_black.fade_out_duration = 0.5
	through_black.fade_in_duration = 0.5
	$Player.transition_to(preload("res://films/story.ogv"), through_black)
```

**C#**
```csharp
public void ShowStory()
{
    var throughBlack = new VideoStreamTransition
    {
        Mode = VideoStreamTransition.ModeEnum.FadeOutIn,
        FadeOutDuration = 0.5f,
        FadeInDuration = 0.5f,
    };
    var story = GD.Load<VideoStream>(path: "res://films/story.ogv");
    GetNode<VideoStreamPlayer>(path: "Player").TransitionTo(stream: story, transition: throughBlack);
}
```

**Own shader:** it is a shader of the type `texture_blit`. The player gives it these three things. The hints of the pictures and the name `progress` are fixed. The names of the pictures are free.

| In the shader | What it is |
|---|---|
| `uniform sampler2D old_picture : hint_blit_source0;` | Picture of the old film. Transparent if nothing played before. |
| `uniform sampler2D new_picture : hint_blit_source1;` | Picture of the new film. |
| `uniform float progress;` | 0.0 at the start, 1.0 at the end. It counts down if the change is turned around. |

A wipe from left to right:

```glsl
shader_type texture_blit;
render_mode blend_disabled;

uniform sampler2D old_picture : hint_blit_source0;
uniform sampler2D new_picture : hint_blit_source1;
uniform float progress;

void blit() {
	COLOR0 = UV.x < progress ? texture(new_picture, UV) : texture(old_picture, UV);
}
```

- At 0.0 the shader should show only the old picture, at 1.0 only the new one. Otherwise the picture jumps there.
- Use `progress` and not `TIME`. `TIME` goes on in a paused game.
- Other uniforms are set in the material, such as a color or a noise texture.
- Each player makes its own copy when a change starts. So two players can share one material.

## Tutorials

- [Video transitions](Video-Transitions)

## Properties

| Type | Name | Default |
|---|---|---|
| `Color` | [color](#color) | `Color(0, 0, 0, 1)` |
| `float` | [duration](#duration) | `1.0` |
| `float` | [fade_in_duration](#fade_in_duration) | `1.0` |
| `float` | [fade_out_duration](#fade_out_duration) | `1.0` |
| `ShaderMaterial` | [material](#material) | `null` |
| `Mode` | [mode](#mode) | `1` |

## Enumerations

### enum Mode

In C#: `VideoStreamTransition.ModeEnum`, because the property has the same name.

| Constant | Value | Description |
|---|---|---|
| `MODE_CUT` | 0 | The first picture of the new film follows the last one of the old film. |
| `MODE_CROSSFADE` | 1 | The old picture turns into the new one while both films play. |
| `MODE_FADE_OUT_IN` | 2 | The old picture turns into `color`. Then the new film starts and comes out of it. |
| `MODE_SHADER` | 3 | `material` mixes both pictures while both films play. |
| `MODE_MAX` | 4 | Number of values. |

## Property Descriptions

### color
`Color` **color** = `Color(0, 0, 0, 1)`
- `void set_color(value: Color)`
- `Color get_color()`

The color between both films. Only used by `MODE_FADE_OUT_IN`. White with a short fade out is a flash. A transparent color shows what is behind the player. On invalid input: every color is valid.

### duration
`float` **duration** = `1.0`
- `void set_duration(value: float)`
- `float get_duration()`

Seconds in which the old film turns into the new one. Only used by `MODE_CROSSFADE` and `MODE_SHADER`. With 0 it is a cut. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### fade_in_duration
`float` **fade_in_duration** = `1.0`
- `void set_fade_in_duration(value: float)`
- `float get_fade_in_duration()`

Seconds until the new film has come out of the color and is at full volume. Only used by `MODE_FADE_OUT_IN`. With 0 it is there at once. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### fade_out_duration
`float` **fade_out_duration** = `1.0`
- `void set_fade_out_duration(value: float)`
- `float get_fade_out_duration()`

Seconds until only the color is visible and the old film is silent. Only used by `MODE_FADE_OUT_IN`. With 0 the color is there at once. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### material
`ShaderMaterial` **material** = `null`
- `void set_material(value: ShaderMaterial)`
- `ShaderMaterial get_material()`

The material with the own shader. Only used by `MODE_SHADER`. On invalid input: with `null`, or with a shader that is not of the type `texture_blit`, the player gives an error when the change starts and uses a crossfade. The inspector marks it before.

### mode
`Mode` **mode** = `1`
- `void set_mode(value: Mode)`
- `Mode get_mode()`

How one film turns into the next. On invalid input: an unknown number gives an error and changes nothing.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why one `duration` for a crossfade, when [AudioStreamTransition](Class-AudioStreamTransition) has two times? | Two pictures are mixed by one value. With two times, one picture would be gone before the other one is there. (decided by the agent, 2026-12-20) | `duration = 1.0` |
| Why is there no curve for the sound? | Two films have different sounds. The curve with equal loudness is right for them. (decided by the agent, 2026-12-20) | `MODE_CROSSFADE` |
| Why a `texture_blit` shader and not a `canvas_item` shader? | It works in the player and in `target_texture`, and it can read two pictures already. (decided by the agent, 2026-12-20) | `hint_blit_source1` |
| Why is `progress` not written into the material? | Two TVs with one material would disturb each other, and the file would change. The player writes it into its own copy. (decided by the agent, 2026-12-20) | `uniform float progress;` |
| Why the name `MODE_FADE_OUT_IN`? | `AudioStreamTransition` has the same one. (decided by the agent, 2026-12-20) | `AudioStreamTransition.MODE_FADE_OUT_IN` |

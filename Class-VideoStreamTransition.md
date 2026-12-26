# VideoStreamTransition

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1417)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

Describes how a video player changes from one film to the next.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum Mode](#enum-mode)<br>
5\. [What Applies When](#what-applies-when)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [color](#color)<br>
&emsp;6.2\. [duration](#duration)<br>
&emsp;6.3\. [fade_in_duration](#fade_in_duration)<br>
&emsp;6.4\. [fade_out_duration](#fade_out_duration)<br>
&emsp;6.5\. [material](#material)<br>
&emsp;6.6\. [mode](#mode)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** holds the kind of the change, its times, its color or its shader.
- **Does not:** know the films (that is [VideoStreamTransitionRule](Class-VideoStreamTransitionRule)), run the change (that is [`transition_to()`](Class-VideoStreamPlayer#transition_to) of the player), or change scenes (that is [TransitionScreen](Class-TransitionScreen)).
- **Used by:** the user's scripts, rules and lists, the player.
- **Data model:** [#1520](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1520), `VideoStreamTransition`

## Description

Use it if one film follows another, such as the channels of a TV or the films behind a menu. Save it as a file and give it to `transition_to()` or to a rule of a [VideoStreamTransitions](Class-VideoStreamTransitions).

- **Sound:** it changes in the same time as the picture. In a crossfade, both sounds together stay equally loud.
- **Shared:** many players can use the same file at the same time.
- **Edited during a change:** it counts from the next change on.
- **In the inspector:** five small pictures show the change. Values that the mode does not use are hidden, but stay saved.

Use it on the main thread. It works the same on all platforms.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `Color` | [color](#color) = `Color(0, 0, 0, 1)` |
| 0.4.0 | `float` | [duration](#duration) = `1.0` |
| 0.4.0 | `float` | [fade_in_duration](#fade_in_duration) = `1.0` |
| 0.4.0 | `float` | [fade_out_duration](#fade_out_duration) = `1.0` |
| 0.4.0 | `ShaderMaterial` | [material](#material) = `null` |
| 0.4.0 | `Mode` | [mode](#mode) = `1` |

## Enumerations

### enum Mode

In C#: `VideoStreamTransition.ModeEnum`, because the property has the same name.

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `MODE_CUT` | 0 | The first picture of the new film follows the last one of the old film. |
| 0.4.0 | `MODE_CROSSFADE` | 1 | The old picture turns into the new one while both films play. |
| 0.4.0 | `MODE_FADE_OUT_IN` | 2 | The old picture turns into `color`. Then the new film starts and comes out of it. |
| 0.4.0 | `MODE_SHADER` | 3 | `material` mixes both pictures while both films play. |
| 0.4.0 | `MODE_MAX` | 4 | Number of values. |

## What Applies When

| `mode` | Values it uses | Films decoded at once |
|---|---|---|
| `MODE_CUT` | none | one |
| `MODE_CROSSFADE` | `duration` | two |
| `MODE_FADE_OUT_IN` | `fade_out_duration`, `color`, `fade_in_duration` | one |
| `MODE_SHADER` | `duration`, `material` | two |

For phones and the web, take a mode that decodes one film.

## Property Descriptions

### color
`Color` **color** = `Color(0, 0, 0, 1)`
- `void set_color(value: Color)`
- `Color get_color()`

The color between both films. White with a short fade out is a flash. A transparent color shows what is behind the player.

### duration
`float` **duration** = `1.0`
- `void set_duration(value: float)`
- `float get_duration()`

Seconds in which the old film turns into the new one. With 0 it is a cut. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### fade_in_duration
`float` **fade_in_duration** = `1.0`
- `void set_fade_in_duration(value: float)`
- `float get_fade_in_duration()`

Seconds until the new film has come out of the color and is at full volume. With 0 it is there at once. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### fade_out_duration
`float` **fade_out_duration** = `1.0`
- `void set_fade_out_duration(value: float)`
- `float get_fade_out_duration()`

Seconds until only the color is visible and the old film is silent. With 0 the color is there at once. On invalid input: a negative time or `NAN` gives an error and changes nothing.

### material
`ShaderMaterial` **material** = `null`
- `void set_material(value: ShaderMaterial)`
- `ShaderMaterial get_material()`

The material with your own shader of the type `texture_blit`. Each player makes its own copy when a change starts, so many players can share one material. On invalid input: with `null` or a shader of another type, the player gives an error when the change starts and uses a crossfade. The inspector marks it before.

The player gives the shader these three uniforms. The hints and the name `progress` are fixed, the names of the pictures are free. All other uniforms are set in the material.

| In the shader | What it is |
|---|---|
| `uniform sampler2D old_picture : hint_blit_source0;` | Picture of the old film, also the last one of a film that has ended. Transparent if none is visible. |
| `uniform sampler2D new_picture : hint_blit_source1;` | Picture of the new film. |
| `uniform float progress;` | 0.0 at the start, 1.0 at the end. It counts down if the change is turned around. |

- Show only the old picture at 0.0 and only the new one at 1.0. Otherwise the picture jumps there.
- Use `progress` and not `TIME`, which goes on in a paused game.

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

### mode
`Mode` **mode** = `1`
- `void set_mode(value: Mode)`
- `Mode get_mode()`

How one film turns into the next. On invalid input: an unknown number gives an error and changes nothing.

## Example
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

## Guides
- [Video transitions](Video-Transitions)

# WorldEnvironment

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

**Inherits:** [Node](https://docs.godotengine.org/en/stable/classes/class_node.html)

Sets the look of a whole world: sky, fog, light and effects. This page lists only what this fork adds. For the other members, see the [Godot class reference](https://docs.godotengine.org/en/stable/classes/class_worldenvironment.html).

**Not to be confused with:**
- `transition_to()` of [AudioStreamPlayer](Class-AudioStreamPlayer#planned-changes): the same call for a stream. Here it changes the look.
- [`SceneTree.change_scene_with_transition()`](Class-SceneTree#change_scene_with_transition): covers the picture and changes the scene. Here the scene stays, and nothing is covered.
- `Camera3D.environment`: the look of one camera. It wins over this node, and no change of this node is seen through it.
- [`RenderingServer.sky_set_blend()`](Class-RenderingServer#sky_set_blend): mixes two sky materials. `transition_to()` uses it and mixes all other values too.

<!-- toc -->
**Contents**

1\. [Guides](#guides)<br>
2\. [Planned Changes](#planned-changes)<br>
&emsp;2.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Guides

- [Environment transition areas](Environment-Transition-Areas)

## Planned Changes

### Version 0.4.0

Features: [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `Environment` | [get_displayed_environment](#get_displayed_environment)() const |
| 0.4.0 | `bool` | [is_transitioning](#is_transitioning)() const |
| 0.4.0 | `void` | [transition_to](#transition_to)(environment: `Environment`, transition: `EnvironmentTransition` = null) |

#### Signals

| Version | Signal |
|---|---|
| 0.4.0 | [transition_finished](#transition_finishedenvironment-environment)(environment: `Environment`) |

#### Method Descriptions

##### get_displayed_environment

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`Environment` **get_displayed_environment**() const

Returns the `Environment` that is shown now: the private copy during a change, else `environment`. `null` if the node has no environment and no change runs. The copy is mixed in every frame, so a value written into it is lost. After the change it is no longer shown: do not keep it.

On invalid input: nothing can be wrong, it has no parameter.

##### is_transitioning

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`bool` **is_transitioning**() const

Returns `true` from a [transition_to](#transition_to) that started a change until that change has ended, also while the game is paused. After a change of 0 seconds it is `false` at once. Ask it before you wait for [transition_finished](#transition_finishedenvironment-environment): `false` right after the call means there is nothing to wait for.

On invalid input: nothing can be wrong, it has no parameter.

##### transition_to

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`void` **transition_to**(environment: `Environment`, transition: `EnvironmentTransition` = null)

Changes the look softly from what is shown now to `environment`. [EnvironmentTransition](Class-EnvironmentTransition) gives the duration, the curve and the ease. `null` as `transition`: evenly, within 1 second.

On invalid input: `null` as `environment`, or a node outside the scene tree, gives one error line. Nothing changes, and a running change goes on.

| Case | What happens |
|---|---|
| During the change | The node shows a private copy, mixed in every frame. The files of the user are never written. `environment` is the target from the call on. |
| The end | The node shows `environment` itself and emits [transition_finished](#transition_finishedenvironment-environment). |
| The node has no environment | The change starts at the fallback environment of the world (`rendering/environment/defaults/default_environment`), else at an empty `Environment`. |
| `environment` is shown or coming already | Nothing. A running change ends at its time. Looks are compared as resources: a duplicate is another look. |
| Another change runs | The new one starts at the values of that moment, with no jump. Only one runs at a time. |
| Several calls in one frame | Only the last one is seen. Soft changes start at the same look. A soft change after a cut of 0 seconds starts at the look of the cut. |
| A duration of 0 seconds | The new look shows in the same frame, with no error. The signal comes one frame later. |
| The transition is edited | It counts from the next call on. |
| The new look is edited during a change | The change follows it in the next frame. |
| The old look is edited during a change | Nothing moves: its values were copied at the call. Only its sky material is shared, an edit of it shows at once. |
| The node cannot process, as in a pause | The change stands still and goes on afterwards. |
| `environment` is set by hand during a change, also to the look that is coming | The change ends. The new environment shows in the same frame, and the signal comes inside that line. |
| The caller is freed | The change goes on: it belongs to this node. |
| The scene changes | The new scene shows its own look from its first frame. |

**How each value changes.** The weight goes from 0 (the old look) to 1 (the new look). "Switches" means once, at half of the time, not of the weight: with Quad and In, a change of 3 s switches at 1.5 s, at weight 0.25.

| Value of the `Environment` | During the change |
|---|---|
| `float`, `Color`, `ssr_max_steps` | Mixes by the weight. `ssr_max_steps` is rounded: 32 and 64 are 48 at half of the weight. |
| A list, any other on/off value, a texture: tonemapper, fog mode, background mode, reflections, color correction | Switches. |
| `sky_custom_fov`, `fog_depth_end` | Mix by the weight. If one look has 0, the 0 counts as the value of the current [Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) in every frame: its vertical field of view, its far distance. With no current camera, or for the field of view one whose projection is not Perspective (Orthogonal, Frustum), the value switches. |
| `background_camera_feed_id`, `background_canvas_max_layer` | Switch: they name something. |
| On/off of fog, volumetric fog, glow, SSAO, SSIL | Stays on while the strength moves to or from 0, see below. |
| Adjustments | As an effect: brightness, contrast and saturation move to or from 1.0. |
| On/off of SDFGI, and of glow in the blend mode Replace | Switches: strength 0 is black there, not off. With SDFGI on in one look only, `sdfgi_energy` is the one of that look all the time, but `sdfgi_bounce_feedback`, `sdfgi_normal_bias` and `sdfgi_probe_bias` still mix. |
| SDFGI: cascades, cell size, Y scale, occlusion | Switch. |
| Glow map | In one look only: it stays set while `glow_map_strength` moves to or from 0. One map to another: switches. |
| Sky rotation | Turns the short way: from 350 to 10 degrees over 0. |
| Sky | Fades, see below. |

**The strength of each effect**

| Effect | Moves to or from 0 |
|---|---|
| Fog | `fog_density`, `fog_height_density`, `fog_sky_affect` |
| Volumetric fog | `volumetric_fog_density` |
| Glow | `glow_intensity`, `glow_mix` |
| SSAO | `ssao_intensity` |
| SSIL | `ssil_intensity` |

- **On in one look only:** every other value of the effect is the one of that look all the time. These are the properties that start with `fog_`, `volumetric_fog_`, `glow_`, `ssao_`, `ssil_` or `adjustment_`; only the color correction switches.
- **On in both looks:** every value changes by its kind, as in the table above.
- **An effect switched off for the whole game** stays off, see [RenderEffectSettingsServer](Class-RenderEffectSettingsServer).
- **A renderer without an effect:** the value is set and changes nothing, with no error.

**The sky**

![The look before, half way and after a change](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/look-before-half-after-v2.png)

| The two looks | During the change |
|---|---|
| Two skies | Mix by the weight, in the background and in the light they give, in every renderer. Clouds keep moving, and skies drawn at half or quarter resolution fade as softly (Forward+ and Mobile, Compatibility has no such passes). |
| The same `Sky` | Nothing is mixed. |
| A plain color (Color, Clear Color) and a sky | Fade as two skies. The first frame differs by at most 2 of 255 per channel from the frame before. On the side of a plain color with the ambient source Background, `ambient_light_sky_contribution` counts as 1.0. |
| Color and Clear Color | The color mixes, with no sky. The default clear color of the `RenderingServer` is read in every frame. |
| Canvas, Keep or Camera Feed in one of them | The background switches, its sky too. |
| No sky as background, but both take their light from one | The light mixes. |
| A third sky comes during a change | The old pair jumps once to its nearer sky, its light too. No other value jumps, and the way back has no jump. |

- **The sky of the user** is never changed: the mix sits on a working sky of this node. Another world with the same `Sky` sees no mix.
- **Rotation, energy and field of view** are values of the look: both skies turn together.
- **Radiance size:** the one of the sky that comes.
- **A sky with no material** counts as black.

**What it costs.** Estimates, targets in [#3013](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3013).

| Case | Longer frames |
|---|---|
| The first change with a sky of this node | One, at its start. |
| A sky that was never shown before | One, when its change ends. |
| Skies that were shown before | None. |
| Another radiance size than the sky before | One more. Use one size in a level. |

The working sky stays as long as the node: about 35 MB in Forward+, 3 to 4 MB in Mobile and Compatibility (computed). With no change running, the node runs no code per frame.

**Limits**

- Reflection probes that update once, and baked light, keep the old sky.
- A `FogVolume` pops when volumetric fog comes or goes.
- A camera with its own `Environment` shows no change. Split screen: one look for all.
- `camera_attributes` and `compositor` are not changed. A running change is never saved.
- A plain color as background with a sky only for its light, against a look with a real sky: the light of the first one jumps, at its end of the change.
- Compatibility with a tonemapper other than Linear, no fog and no post effect: a plain color that fades to or from a sky may step by more than 2 of 255.
- Physical light units with fog: the light of a plain color takes the tint of the fog during the change.
- A color fades in, another color is set by hand, then it fades to a sky: the light may follow in steps, over about 8 frames.
- A `Sky` in the mode Realtime redraws its light in every frame it is shown itself. While two skies mix, the light follows over several frames, in any mode.

Main thread only. All platforms and the web export.

**GDScript**
```gdscript
@onready var world: WorldEnvironment = $WorldEnvironment

func start_storm() -> void:
	var in_8s := EnvironmentTransition.new()
	in_8s.duration = 8.0
	world.transition_to(preload("res://looks/storm.tres"), in_8s)

func end_storm() -> void:
	world.transition_to(preload("res://looks/field.tres")) # 1 second, even.
```

**C#**
```csharp
public void StartStorm()
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var in8s = new EnvironmentTransition { Duration = 8.0f };
    var storm = GD.Load<Godot.Environment>(path: "res://looks/storm.tres");
    world.TransitionTo(environment: storm, transition: in8s);
}

public void EndStorm()
{
    var world = GetNode<WorldEnvironment>(path: "WorldEnvironment");
    var field = GD.Load<Godot.Environment>(path: "res://looks/field.tres");
    world.TransitionTo(environment: field); // 1 second, even.
}
```

#### Signal Descriptions

##### transition_finished(environment: `Environment`)

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

Emitted once when a change has ended. `environment` is the look that is shown then, `null` when it was taken away by hand.

It is always the last step: the property `environment` is that look already, [is_transitioning](#is_transitioning) is `false`, and [get_displayed_environment](#get_displayed_environment) returns it.

| Case | The signal |
|---|---|
| A change has arrived | Once, in the frame the node shows `environment` itself again. |
| A change of 0 seconds | Once, one frame after the call. |
| `environment` is set by hand during a change | Once, with that environment, inside the line that sets it. |
| `environment` is set by hand after a change of 0 seconds, before its signal | Only the signal of that change, one frame after the call, with the environment that was set. |
| `environment` is set by hand while no change runs | Nothing. |
| Another change takes over, also in the same frame | Once, at the end of the last one. |
| `transition_to()` with the look that is shown or coming, or with `null` | Nothing for this call. A running change still emits at its end. |
| A pause during a change | Once, at the end of the change, after the pause. |
| The node is freed during a change | Nothing. A script that waits never goes on. |

- **To wait:** ask [is_transitioning](#is_transitioning) first, then compare the parameter with the look you asked for, not the property: another function may have started the next change. In GDScript and C#: [Without an area](Environment-Transition-Areas#without-an-area).
- **In a function that hears it:** `transition_to()` may be called, its own signal comes later. Setting `environment` there emits nothing.
- **Never both in one function:** `transition_to()` and then `environment` by hand calls that function again without end. Nothing guards against it.

#### Feature #3011

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

##### Responsibility
- **Does:** runs one soft change from the look that is shown to another `Environment`, and says when it has ended.
- **Does not:** say how long it takes (that is [EnvironmentTransition](Class-EnvironmentTransition)), or start it when a body walks in (that is [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D) and [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D)).
- **Used by:** the two areas, and the user's script, for example a cutscene.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentBlend`

##### Changed members

| Member | Before | After |
|---|---|---|
| `environment` | The look that is shown. | The same, and the target during a change. Setting it then ends the change, see [transition_to](#transition_to). |

# WorldEnvironment

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟡 Planned<br>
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

Features: [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011) (Planned). When a feature is released, its rows and texts move into the sections above.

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
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`Environment` **get_displayed_environment**() const

Returns the `Environment` that is shown now: the private copy during a change, else `environment`. Returns `null` if the node has no environment and no change runs.

- **Read it:** the copy is mixed in every frame of a change. A value written into it is lost in the next frame.
- **Do not keep it:** when the change ends, the node shows `environment` again, and the copy is no longer shown.

On invalid input: nothing can be wrong, it has no parameter.

```gdscript
world.transition_to(city, in_3s) # Fog density: from 0.08 to 0.01.
await get_tree().create_timer(1.5).timeout
print(world.environment == city) # true: the target.
print(world.get_displayed_environment().fog_density) # 0.045: half of the way.
```

##### is_transitioning

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`bool` **is_transitioning**() const

Returns `true` from a [transition_to](#transition_to) that started a change until that change has ended. It stays `true` while the game is paused during a change. After a change with a duration of 0 seconds it is `false` at once, and [transition_finished](#transition_finishedenvironment-environment) still comes one frame later. Both hold together: a script that asks first does not wait, a script that only waits gets its signal.

- **Wait for the end:** wait for [transition_finished](#transition_finishedenvironment-environment), not in a loop. The example stands there.
- **Ask it once before the wait:** `false` right after `transition_to()` means that no change runs: the look was shown already, the change was a cut, or the call was refused. There is nothing to wait for.
- **Why ask:** a call that starts nothing emits no signal. A script that waits anyway waits for the next change.

On invalid input: nothing can be wrong, it has no parameter.

##### transition_to

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

`void` **transition_to**(environment: `Environment`, transition: `EnvironmentTransition` = null)

Changes the look softly from what is shown now to `environment`. [EnvironmentTransition](Class-EnvironmentTransition) gives the duration, the curve and the ease. With `null` as `transition`, the look changes evenly within 1 second.

- **What is shown:** a private copy that is mixed in every frame. The files of the user are never written. At the end the node shows `environment` itself again.
- **The property `environment`:** it is the target from the call on. [get_displayed_environment](#get_displayed_environment) gives the copy.
- **The start:** the look that is shown at the call. If the node has no environment, that is the fallback environment of the world (the project setting `rendering/environment/defaults/default_environment`), else an empty `Environment`.
- **The same look again:** if `environment` is shown or coming already, nothing happens. A running change goes on and ends at its time. Looks are compared as resources: a duplicate counts as another look.
- **During another change:** the new change starts at the values of that moment, with no jump. Only one change runs at a time.
- **Several calls in one frame:** only the last one is seen. Each starts at the same look, so no value and no sky jumps.
- **A duration of 0 seconds:** the new look shows in the same frame, with no error. The signal comes one frame later.
- **The transition file:** duration, curve and ease are read at the call. Later edits count from the next call on.
- **The file of the new look is edited during a change:** the change follows it in the next frame, and the end shows the file with no jump.
- **The file of the old look is edited during a change:** nothing moves. The change starts from a copy of its values, taken at the call. The edit shows the next time that look is the target or is set by hand. Its sky material is not copied: an edit of that material shows at once.
- **Paused:** the change stands still while the node cannot process, and goes on from the same values afterwards.
- **`environment` is set by hand during a change:** the change ends and emits [transition_finished](#transition_finishedenvironment-environment) inside that line. The new environment shows in the same frame, and no value of the old target comes later. The look that is coming too: set by hand, it ends its own change and shows in the same frame. Only `transition_to()` with that look does nothing.
- **The caller is freed:** the change goes on to its end. It belongs to this node, not to the area or the script that started it.
- **The scene changes:** the new scene has its own node and shows its own look from its first frame.
- **Signals:** [transition_finished](#transition_finishedenvironment-environment), once, when the change has ended. None at the start, and none for a call that starts nothing.

On invalid input: `null` as `environment`, or a node outside the scene tree, gives one error line. Nothing changes, and a running change goes on.

**How each value changes.** The weight goes from 0 (the old look) to 1 (the new look). "Mixes" is what Godot's animations call continuous, "switches" is discrete.

| Value of the `Environment` | During the change |
|---|---|
| `float`, `Color`, and the whole number `ssr_max_steps` | Mixes evenly by the weight. `ssr_max_steps` is rounded to the nearest whole number: 32 and 64 are 48 at half of the weight. |
| A list, an on/off value, a texture: tonemapper, fog mode, background mode, reflections, color correction | Switches once, at half of the time. It is always one of the two. Of the time, not of the weight: with the curve Quad and the ease In, a change of 3 s switches at 1.5 s, at weight 0.25. |
| On/off of an effect with a strength: fog, volumetric fog, glow, SSAO, SSIL | Stays on while its strength moves to or from 0, see the strengths below. An effect that comes is on at once with strength 0. One that goes is off at the end. |
| On/off of SDFGI, and of glow in the blend mode Replace | Switches once, at half of the time. Neither has a strength that equals off, see below. |
| Adjustments | As an effect: brightness, contrast and saturation move to or from their neutral value 1.0. |
| Glow map | One that comes is set at the start, while `glow_map_strength` rises from 0. One that goes stays until its strength is 0. One map to another: switches at half of the time. |
| SDFGI: cascades, cell size, Y scale, occlusion | Switch once, at half of the time. A mix would rebuild SDFGI in every frame. |
| Sky rotation | Turns the short way: from 350 to 10 degrees it is 0 at half of the time, and 20 degrees in all. |
| Sky | Fades, see below. |
| The two numbers that name something: `background_camera_feed_id`, `background_canvas_max_layer` | Switch once, at half of the time: 50 % the old number, 50 % the new one. From camera feed 1 to 3 it is 1, then 3, never 2. |

**The strength of each effect.** These values move to or from 0 while an effect comes or goes.

| Effect | Its strength |
|---|---|
| Fog | `fog_density`, `fog_height_density` and `fog_sky_affect`: all three. Height fog and the fog on the sky do not follow the density. |
| Volumetric fog | `volumetric_fog_density` |
| Glow | `glow_intensity` and `glow_mix`: both. The blend mode Mix reads `glow_mix`, the others `glow_intensity`. |
| SSAO | `ssao_intensity` |
| SSIL | `ssil_intensity` |

- **On in one look only:** every other value of the effect is the one of that look, from the first frame to the last, for example the fog mode, the fog color and the blend mode of glow. Mixed with the look that has it off, a fog would change its mode at half strength.
- **Which values:** the properties with the prefix of the effect: `fog_`, `volumetric_fog_`, `glow_`, `ssao_`, `ssil_`, `adjustment_`.
- **On in both looks:** every value changes by its kind, as in the table above.
- **SDFGI:** `sdfgi_energy` 0 is not off. SDFGI replaces the ambient light of the scene, so at 0 the shadows would be black. On in both looks, `sdfgi_energy` mixes evenly.
- **Glow in the blend mode Replace:** at strength 0 the screen would be black. The mode is the one of the look that has glow on.
- **An effect switched off for the whole game:** it stays off during and after a change, see [RenderEffectSettingsServer](Class-RenderEffectSettingsServer).
- **A renderer without an effect:** the value is set and changes nothing, with no error. Web and Compatibility too.

**The sky.**

![The look before, half way and after a change](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Environment-Transition-Areas/look-before-half-after-v2.png)

- **Two skies:** the old sky and the new one are mixed by the weight, in the background and in the light that comes from the sky. So the light on the houses follows. In Forward+, Mobile, Compatibility and on the web.
- **A plain color to a sky:** the background modes Color and Clear Color fade as a sky of one color. The first frame differs by at most 2 of 255 per channel from the frame before.
- **Color and Clear Color in the two looks:** no sky is used. The background color mixes evenly between the two. The color of Clear Color is the default clear color of the `RenderingServer`: the project setting `rendering/environment/defaults/default_clear_color`, or what `RenderingServer.set_default_clear_color()` set. It is read in every frame of a change. It is no value of a look, so no copy holds it: a script that sets it during a change is followed, whichever of the two looks uses Clear Color.
- **Canvas, Keep, Camera Feed:** the background switches at half of the time.
- **The same `Sky` in both looks:** nothing is mixed, and the change costs as one with no sky.
- **A third sky during a change:** the old pair jumps once to its nearer sky, its light too. Then one pair fades, and at the end only the new sky is left. All other values never jump. In and out at one place has no jump.
- **The sky of the user:** it keeps its material and its values. The mix sits on a working sky that this node owns, so another world that shows the same `Sky` sees no mix.
- **Rotation, energy and field of view of the sky:** they are single values of the look. Both skies turn together.
- **A sky that moves:** clouds keep moving and the sun stays, in both skies.
- **Skies drawn at half or quarter resolution:** two such sky shaders fade as softly, in the background and in the light of the sky: no black or doubled sky. In Forward+ and Mobile; Compatibility has no such passes.
- **Radiance size:** the working sky takes the size of the sky that comes. A size is a list value and is never mixed.

**What it costs.** The targets are estimates until the build has measured them: REQUIREMENTS [#3013](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3013), section Playtests (UI/UX and In-Game Experience).

| Case | Longer frames |
|---|---|
| The first change with a sky of this node | One, at its start: the working sky is built. |
| A sky that was never shown before | One, when its change ends: Godot builds its light. |
| Skies that were shown before | None. |
| Another radiance size than the sky before | One more. Use one size in a level. |

- **Memory:** the working sky stays as long as the node lives after its first change with a sky. It holds one more map of sky light: about 35 MB in Forward+, 3 to 4 MB in Mobile and Compatibility (computed, not measured).
- **Idle:** a node with no change running runs no code per frame.

**Limits.**

- Reflection probes that update once, and baked light, keep the old sky, as at every sky switch in Godot. Probes that update always follow the change.
- A `FogVolume` has its own density: it pops when volumetric fog comes or goes.
- A camera with its own `Environment` shows no change. Split screen: one look for all.
- `camera_attributes` and `compositor` are not changed.
- A running change is never saved with the scene.

Use it on the main thread. It works on all platforms and in the web export: no thread, no file.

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
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

Emitted once when a change has ended. `environment` is the look that is shown then. It is `null` when the look was taken away by hand. Nothing is emitted when a change starts.

The signal is always the last step: when it is emitted, the property `environment` is the look it brings, [is_transitioning](#is_transitioning) is `false` and [get_displayed_environment](#get_displayed_environment) returns that look.

| Case | The signal |
|---|---|
| A change started by [transition_to](#transition_to) has arrived | Once, with the look that arrived, in the frame the node shows `environment` itself again. |
| A change with a duration of 0 seconds | Once, one frame after the call. The look shows in the frame of the call already, and [is_transitioning](#is_transitioning) is `false` by then. |
| `environment` is set by hand during a change | Once, with the environment that was set, inside the line that sets it. So a script that waits is not stuck. |
| Another change takes over a running one | Nothing for the change that was taken over. Once, at the end of the last one. |
| Several calls of `transition_to()` in one frame | Once, for the last one. A change with a duration of 0 seconds that another call takes over in its frame emits nothing. |
| `transition_to()` with the look that is shown or coming | Nothing for this call. A change that runs still emits at its end. |
| `transition_to()` with `null` as `environment` | Nothing for this call, only its error line. A change that runs still emits at its end. |
| `environment` is set by hand while no change runs | Nothing. |
| `environment` is set by hand in the frame of a change with a duration of 0 seconds, before its signal | Nothing of its own. The signal of that change comes one frame after the call, with the environment that was set. |
| The game is paused during a change | Nothing while the change stands still. Once at its end, after the pause. |
| The node is freed during a change | Nothing: a freed node sends no signal. A script that waits for it never goes on. |

- **Ask before the wait:** if the look is shown already, `transition_to()` starts nothing and no signal comes. So ask [is_transitioning](#is_transitioning) once, as below.
- **Test the look after the wait:** test the look the signal brings. After another change took over, or after `environment` was set by hand, it is that look, not the one the script asked for. Test the parameter, not the property `environment`: a function connected earlier may have started the next change.
- **No timer:** a timer of 3 seconds is wrong after a pause or after another change took over. The signal comes at the right time in both.
- **In a function that hears the signal:** `transition_to()` may be called. The next change starts at the look that has just arrived. Its own signal comes later, never inside that function. Setting `environment` there emits nothing, since no change runs then.
- **Several functions hear it:** they are called in the order they were connected, each with the same `environment`.
- **Never both in one function:** a function that hears the signal, starts a change and then sets `environment` by hand gets the signal again inside itself, without end. Nothing guards against it.

**GDScript**
```gdscript
world.transition_to(city, in_3s)
var shown: Environment = world.environment
if world.is_transitioning(): # false: nothing to wait for.
	shown = await world.transition_finished
if shown == city: # false: another look arrived.
	open_gate() # Your own function.
```

**C#**
```csharp
world.TransitionTo(environment: city, transition: in3s);
Godot.Environment shown = world.Environment;
if (world.IsTransitioning()) // false: nothing to wait for.
{
    Variant[] values = await ToSignal(source: world, signal: WorldEnvironment.SignalName.TransitionFinished);
    shown = values[0].As<Godot.Environment>(); // The look the signal brings.
}
if (shown == city) // false: another look arrived.
{
    OpenGate(); // Your own method.
}
```

The whole cutscene: [Environment transition areas](Environment-Transition-Areas#without-an-area).

#### Feature #3011

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011)

##### Responsibility
- **Does:** runs one soft change from the look that is shown to another `Environment`, and says when it has ended.
- **Does not:** say how long it takes (that is [EnvironmentTransition](Class-EnvironmentTransition)), or start it when a body walks in (that is [EnvironmentTransitionArea3D](Class-EnvironmentTransitionArea3D) and [EnvironmentTransitionArea2D](Class-EnvironmentTransitionArea2D)).
- **Used by:** the two areas, and the user's script, for example a cutscene.
- **Data model:** [#3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8069057069), `EnvironmentBlend`

##### Changed members

| Member | Before | After |
|---|---|---|
| `environment` | The look that is shown. | The same, and the target during a change. Setting it during a change ends the change, also with the look that is coming, and emits [transition_finished](#transition_finishedenvironment-environment) inside the setter, as its last step. |

##### Decisions

###### Why does the change run in this node, and not in the area?

The look belongs to the world, so a script can start a change with no area. An area that is freed does not stop it either. The audio players do it the same way with their `transition_to()`.

###### Why a private copy, and not the Environment of the user?

The files of the user are never changed. A mixed file would show in every scene and viewport that uses it, and would no longer be the look the user made.

###### Why does environment name the target at once?

So a script and the next call can tell where the world is going. The same target again then does nothing.

```gdscript
world.transition_to(city)
print(world.environment == city) # true
print(world.is_transitioning()) # true
```

###### Why is there a signal for the end, and none for the start?

A cutscene waits for the end: the gate opens when the city look has arrived. One signal does that in one line, and it is right after a pause, where a timer is wrong. The audio players emit `fade_finished` for the same wait, see [AudioStreamPlayer](Class-AudioStreamPlayer#fade_finished).

No scene of the plan needs the start: who starts a change knows it. The price is one more member that stays for good. And the script still tests which look has arrived, see [transition_finished](#transition_finishedenvironment-environment).

###### Why does the signal come inside the setter?

A script sets `environment` by hand during a change. The signal comes inside that line, as the last step of the setter, and not at the end of the frame.

- **Why:** Godot's setters send their signals themselves, for example `value_changed` of a `Range`. At the end of the frame, a `transition_to()` in between would have to swallow the signal, or it would come during the next change.
- **A change of 0 seconds stays different:** its signal comes one frame after the call, so a script that cuts and then waits is not stuck.
- **What follows:** the signal is the last step everywhere, so a function that hears it may start the next change. Dusk, then night: two calls, two signals.
- **The price of the setter:** the function that hears the signal runs in the middle of the script that set the look. If it starts a change, `environment` is another look in the next line of that script.
- **The price of the next change:** the order in which the functions were connected gets a meaning, and the wait is two lines longer. Nothing stops the loop named at [transition_finished](#transition_finishedenvironment-environment).

Both are in [the decisions of #3011](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/3011#issuecomment-8052976276): "When does transition_finished come when the environment is set by hand during a change?" and "May a function that hears transition_finished start the next change?".

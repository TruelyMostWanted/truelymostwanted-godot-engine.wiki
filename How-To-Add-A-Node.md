# How to add a Node

A **Node** is the thin link between a feature and the scene tree. It holds a Resource, drives it while it is in the tree and tells the game through signals. This page copies [`CutscenePlayer`](Class-CutscenePlayer) (issue #486) and `FlowGraphPlayer`. First check the kind: [How to choose a class kind](How-To-Nodes-And-Resources).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [When yes, when no](#when-yes-when-no)<br>
3\. [Choose the base](#choose-the-base)<br>
4\. [Step 1: Write the header](#step-1-write-the-header)<br>
5\. [Step 2: React with notifications](#step-2-react-with-notifications)<br>
6\. [Step 3: Process only while needed](#step-3-process-only-while-needed)<br>
7\. [Step 4: Point at other nodes with NodePaths](#step-4-point-at-other-nodes-with-nodepaths)<br>
8\. [Step 5: Signals](#step-5-signals)<br>
9\. [Step 6: Configuration warnings](#step-6-configuration-warnings)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Check that it really lives in the scene (list below).
2. Pick the base: `Node`, `Node2D` / `Node3D` or `Control`.
3. Hold the data as a Resource property; keep the logic in the Resource or a playback.
4. React in `_notification()`; process with the `INTERNAL` variants, only while needed.
5. Point at other nodes with `NodePath` properties; report through signals and configuration warnings.
6. Do the [common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind): register, icon, docs, test, build.

## When yes, when no
Use a Node when the feature needs …
- a lifetime in the tree: start on `ready`, stop on `exit_tree`.
- `_process` or `_physics_process`.
- a transform (2D or 3D position) or a place on screen.
- placement in the editor: drag it into a scene, set paths to sibling nodes.
- input events (`unhandled_input`).

Don't use a Node when …
- it is only data → [Resource](How-To-Add-A-Resource).
- it is the state of one run → [RefCounted](How-To-Add-A-RefCounted) playback; the node only owns it.
- it is shared global state → [server](How-To-Add-A-Server). No "manager" autoload node.
- the logic must run without a scene (tests, tools, servers). Then the logic lives elsewhere and the node forwards.

## Choose the base
| Base | When | Folder |
|---|---|---|
| `Node` | No position: players, controllers, observers | [`scene/main/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/main) |
| `Node2D` / `Node3D` | Has a transform in the world | [`scene/2d/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/2d), [`scene/3d/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/3d) |
| `Control` | UI: layout, theme, focus | [`scene/gui/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/scene/gui) → [How to add a GUI Control](How-To-Add-A-GUI-Control) |

- A node of a module goes in [`modules/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules) `<name>/` ([How to add a module](How-To-Add-A-Module)).

## Step 1: Write the header
- Data as `Ref<Resource>`, other nodes as `NodePath`, live nodes only as `ObjectID`.

<!-- embed: scene/main/cutscene_player.h#L43-L51 -->
```cpp
class CutscenePlayer : public Node {
    GDCLASS(CutscenePlayer, Node);

    Ref<Cutscene> cutscene;
    NodePath animation_player;
    NodePath video_player;
    NodePath subtitle_player;
    NodePath scene_parent;
    StringName skip_action = StringName("ui_cancel");
```
<sub>[`scene/main/cutscene_player.h`, lines 43–51](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.h#L43-L51)</sub>
<!-- /embed -->

- A played feature owns its playback and creates it in the constructor. The node forwards the playback's signals:

<!-- embed: modules/flow_graph/flow_graph_player.cpp#L372-L381 -->
```cpp
FlowGraphPlayer::FlowGraphPlayer() {
    playback.instantiate();
    for (const char *signal_name : { "started", "stopped" }) {
        playback->connect(signal_name, callable_mp(this, &FlowGraphPlayer::_forward_0).bind(StringName(signal_name)));
    }
    playback->connect(SNAME("finished"), callable_mp(this, &FlowGraphPlayer::_forward_1).bind(SNAME("finished")));
    for (const char *signal_name : { "node_entered", "node_exited", "node_waiting", "event_emitted", "variable_changed" }) {
        playback->connect(signal_name, callable_mp(this, &FlowGraphPlayer::_forward_2).bind(StringName(signal_name)));
    }
}
```
<sub>[`modules/flow_graph/flow_graph_player.cpp`, lines 372–381](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/flow_graph/flow_graph_player.cpp#L372-L381)</sub>
<!-- /embed -->

## Step 2: React with notifications
- `_notification()` replaces `_ready()`, `_process()` and `_exit_tree()` in engine code.
- Use the `INTERNAL_` process notifications (`set_process_internal(true)`), so a user script that overrides `_process` cannot switch your logic off.
- The node only forwards: the playback does the work.

<!-- embed: modules/flow_graph/flow_graph_player.cpp#L254-L272 -->
```cpp
void FlowGraphPlayer::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_READY: {
            if (autostart && graph.is_valid() && !Engine::get_singleton()->is_editor_hint()) {
                play();
            }
        } break;
        case NOTIFICATION_EXIT_TREE: {
            _stop_voice();
            _stop_media();
        } break;
        case NOTIFICATION_INTERNAL_PROCESS: {
            process(get_process_delta_time());
        } break;
        case NOTIFICATION_INTERNAL_PHYSICS_PROCESS: {
            process(get_physics_process_delta_time());
        } break;
    }
}
```
<sub>[`modules/flow_graph/flow_graph_player.cpp`, lines 254–272](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/flow_graph/flow_graph_player.cpp#L254-L272)</sub>
<!-- /embed -->

## Step 3: Process only while needed
- Switch processing on when there is work and off when it is done. An idle node costs nothing.

<!-- embed: scene/main/cutscene_player.cpp#L323-L331 -->
```cpp
void CutscenePlayer::_set_holding(bool p_holding) {
    if (holding == p_holding) {
        return;
    }
    holding = p_holding;
    hold_time = 0.0;
    set_process_internal(holding);
    emit_signal(SNAME("skip_progress"), 0.0);
}
```
<sub>[`scene/main/cutscene_player.cpp`, lines 323–331](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.cpp#L323-L331)</sub>
<!-- /embed -->

<!-- embed: scene/main/cutscene_player.cpp#L349-L366 -->
```cpp
void CutscenePlayer::_notification(int p_what) {
    switch (p_what) {
        case NOTIFICATION_INTERNAL_PROCESS: {
            if (!holding || (!playing && !play_queued)) {
                return;
            }
            hold_time += get_process_delta_time();
            const double ratio = MIN(hold_time / _get_current()->get_skip_hold_time(), 1.0);
            emit_signal(SNAME("skip_progress"), ratio);
            if (ratio >= 1.0) {
                skip();
            }
        } break;
        case NOTIFICATION_EXIT_TREE: {
            stop();
        } break;
    }
}
```
<sub>[`scene/main/cutscene_player.cpp`, lines 349–366](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.cpp#L349-L366)</sub>
<!-- /embed -->

## Step 4: Point at other nodes with NodePaths
- `NodePath` properties, never pointers. The picker is limited to the type in the hint.

<!-- embed: scene/main/cutscene_player.cpp#L393-L394 -->
```cpp
ADD_PROPERTY(PropertyInfo(Variant::NODE_PATH, "animation_player", PROPERTY_HINT_NODE_PATH_VALID_TYPES, "AnimationPlayer"), "set_animation_player", "get_animation_player");
ADD_PROPERTY(PropertyInfo(Variant::NODE_PATH, "video_player", PROPERTY_HINT_NODE_PATH_VALID_TYPES, "VideoStreamPlayer"), "set_video_player", "get_video_player");
```
<sub>[`scene/main/cutscene_player.cpp`, lines 393–394](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.cpp#L393-L394)</sub>
<!-- /embed -->

- Resolve the path when you need the node, and check the type:

<!-- embed: scene/main/cutscene_player.cpp#L181 -->
```cpp
player = Object::cast_to<AnimationPlayer>(get_node_or_null(animation_player));
```
<sub>[`scene/main/cutscene_player.cpp`, line 181](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.cpp#L181)</sub>
<!-- /embed -->

## Step 5: Signals
- Signals let the game react. Fire with `emit_signal(SNAME("finished"))`.

<!-- embed: scene/main/cutscene_player.cpp#L399-L402 -->
```cpp
ADD_SIGNAL(MethodInfo("started"));
ADD_SIGNAL(MethodInfo("skip_progress", PropertyInfo(Variant::FLOAT, "ratio")));
ADD_SIGNAL(MethodInfo("skipped"));
ADD_SIGNAL(MethodInfo("finished"));
```
<sub>[`scene/main/cutscene_player.cpp`, lines 399–402](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/cutscene_player.cpp#L399-L402)</sub>
<!-- /embed -->

## Step 6: Configuration warnings
- Show a warning icon in the Scene dock when the setup is wrong (missing target, wrong type).
- Override `get_configuration_warnings()` and start with the parent's warnings:

<!-- embed: scene/main/load_request_observer.cpp#L329-L334 -->
```cpp
PackedStringArray LoadRequestObserver::get_configuration_warnings() const {
    PackedStringArray warnings = Node::get_configuration_warnings();
    const Node *node = get_target_node();
    if (!node) {
        warnings.push_back(RTR("The target is not found. Set \"target\", or add the observer as a child of the node that shows the request."));
        return warnings;
```
<sub>[`scene/main/load_request_observer.cpp`, lines 329–334](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/load_request_observer.cpp#L329-L334)</sub>
<!-- /embed -->

- Call `update_configuration_warnings()` in every setter the warning depends on:

<!-- embed: scene/main/load_request_observer.cpp#L394-L400 -->
```cpp
void LoadRequestObserver::set_target(const NodePath &p_target) {
    target = p_target;
    jump = true;
    _restore();
    _update();
    update_configuration_warnings();
}
```
<sub>[`scene/main/load_request_observer.cpp`, lines 394–400](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/main/load_request_observer.cpp#L394-L400)</sub>
<!-- /embed -->

## Watch out
- *Logic stops when a user script adds `_process`* → used `set_process(true)` instead of `set_process_internal(true)`.
- *Node costs CPU while idle* → processing never switched off.
- *Crash after a sibling was freed* → stored a raw `Node *`. Store `NodePath` or `ObjectID` and resolve it.
- *Two nodes with the same Resource disturb each other* → run state stored in the Resource, not in a playback.
- *It plays inside the editor* → check `Engine::get_singleton()->is_editor_hint()` before autostart.
- Logic in the node cannot be tested without a scene. Keep it in the Resource or the playback.

## From GDScript, C# or GDExtension?
- **GDScript:** `class_name MyPlayer extends Node`; `@export var cutscene: Cutscene`, `@export_node_path("AnimationPlayer") var animation_player`; `_get_configuration_warnings()` for warnings.
- **C#:** `[GlobalClass] public partial class MyPlayer : Node`, `[Export]`; override `_GetConfigurationWarnings()`.
- **GDExtension:** same C++ as above, includes from `godot_cpp/`.

## Checklist
- [ ] It lives in the scene: tree lifetime, process, transform, editor placement or input.
- [ ] Right base: `Node`, `Node2D` / `Node3D` or `Control`.
- [ ] Data in a Resource, run state in a playback; the node forwards.
- [ ] `_notification()` with `INTERNAL` process, on only while needed; stops on `EXIT_TREE`.
- [ ] Other nodes as `NodePath` with type hint; no stored raw pointers.
- [ ] Signals for every event the game needs; configuration warnings for wrong setups.
- [ ] [Common steps](How-To-Nodes-And-Resources#common-steps-for-every-kind) done: registered, icon, docs, test, glue.

See also: [How to add a Resource](How-To-Add-A-Resource), [How to add a RefCounted](How-To-Add-A-RefCounted), [How to add a GUI Control](How-To-Add-A-GUI-Control).

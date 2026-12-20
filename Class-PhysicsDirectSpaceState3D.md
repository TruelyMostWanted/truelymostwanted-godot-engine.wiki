# PhysicsDirectSpaceState3D

> [!IMPORTANT]
> **EXTENDED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/669) [!697](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/697) [!707](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/707)

**Inherits:** Object

Direct access to a physics space. This page lists only what this fork adds: `intersect_rays_into()`. For the other members, see the Godot class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method descriptions](#method-descriptions)<br>
4\. [Example](#example)<br>
5\. [Measurements](#measurements)
<!-- /toc -->

## Description
`intersect_rays_into()` casts many rays with one call and writes the results into a reusable [[Class-PhysicsIntersectRaysResult3D]]. Guide: [[Physics-Intersect-Rays]]. Related: [[Class-PhysicsRayQueryParameters3D]].

## Methods
| Return | Method |
|---|---|
| int | `intersect_rays_into(parameters: PhysicsRayQueryParameters3D, from: PackedVector3Array, to: PackedVector3Array, result: PhysicsIntersectRaysResult3D, exclude_per_ray: RID[] = [])` |

## Method descriptions
- **intersect_rays_into(parameters, from, to, result, exclude_per_ray = [])**: ray `i` goes from entry `i` of `from` to entry `i` of `to`. The mask, the shared exclude set and the flags come from `parameters`; its `from` and `to` are ignored.
  - Returns the number of rays that hit a shape. Every array of `result` has one entry per ray. Each ray gives the same result as `intersect_ray_into()` with the same parameters.
  - Zero rays: the arrays are emptied and the method returns `0`.
  - `exclude_per_ray` is empty or has one `RID` per ray. Entry `i` is excluded for ray `i` on top of `parameters.exclude`. An invalid `RID` excludes nothing.
  - `from` and `to` differ in size, or `exclude_per_ray` is neither empty nor of the same size: an error is printed, the arrays of `result` are emptied and the method returns `0`.
  - Read path: in GDScript, assign the arrays to local variables once. In C#, the array properties copy every array on each access (13,048 bytes for 1,000 rays); use the indexed methods `IsHit()` and `GetPosition()` in code that runs every frame.
  - The batch runs on the calling thread, as a loop over `intersect_ray()` in the base class; backends are not changed.

## Example
<!-- embed: minimal-test-projects/physics-intersect-rays/scripts/gd/Example.gd#L9-L30 -->
```gdscript
var shape := CollisionShape3D.new()
shape.shape = BoxShape3D.new()
body.add_child(shape)
add_child(body)
await get_tree().physics_frame

var space: PhysicsDirectSpaceState3D = get_viewport().world_3d.direct_space_state
var parameters := PhysicsRayQueryParameters3D.create(Vector3.ZERO, Vector3.UP)
var from := PackedVector3Array([Vector3(0, 5, 0), Vector3(0.4, 5, 0), Vector3(3, 5, 0), Vector3(-0.4, 5, 0), Vector3(9, 5, 0)])
var to := PackedVector3Array([Vector3(0, -5, 0), Vector3(0.4, -5, 0), Vector3(3, -5, 0), Vector3(-0.4, -5, 0), Vector3(9, -5, 0)])
var result := PhysicsIntersectRaysResult3D.new()
var hit_count: int = space.intersect_rays_into(parameters, from, to, result, [])
print("Hits: ", hit_count)

var hits := result.hits
var positions := result.positions
for i in from.size():
    if hits[i]:
        print("Ray %d hit at %s" % [i, positions[i]])
    else:
        print("Ray %d missed" % i)
get_tree().quit()
```
<sub>[`minimal-test-projects/physics-intersect-rays/scripts/gd/Example.gd`, lines 9–30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/physics-intersect-rays/scripts/gd/Example.gd#L9-L30)</sub>
<!-- /embed -->

<!-- embed: minimal-test-projects/physics-intersect-rays/scripts/cs/Example.cs#L10-L36 -->
```csharp
{
    // One box on the floor, five rays straight down: three hit it, two miss.
    var body = new StaticBody3D();
    body.AddChild(new CollisionShape3D { Shape = new BoxShape3D() });
    AddChild(body);
    await ToSignal(GetTree(), SceneTree.SignalName.PhysicsFrame);

    PhysicsDirectSpaceState3D space = GetViewport().World3D.DirectSpaceState;
    var parameters = PhysicsRayQueryParameters3D.Create(Vector3.Zero, Vector3.Up);
    var from = new Vector3[] { new(0, 5, 0), new(0.4f, 5, 0), new(3, 5, 0), new(-0.4f, 5, 0), new(9, 5, 0) };
    var to = new Vector3[] { new(0, -5, 0), new(0.4f, -5, 0), new(3, -5, 0), new(-0.4f, -5, 0), new(9, -5, 0) };
    var result = new PhysicsIntersectRaysResult3D();
    int hitCount = space.IntersectRaysInto(parameters, from, to, result, new Godot.Collections.Array<Rid>());
    GD.Print("Hits: ", hitCount);

    for (int i = 0; i < from.Length; i++)
    {
        if (result.IsHit(i))
        {
            GD.Print($"Ray {i} hit at {result.GetPosition(i)}");
        }
        else
        {
            GD.Print($"Ray {i} missed");
        }
    }
    GetTree().Quit();
```
<sub>[`minimal-test-projects/physics-intersect-rays/scripts/cs/Example.cs`, lines 10–36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/blob/main/minimal-test-projects/physics-intersect-rays/scripts/cs/Example.cs#L10-L36)</sub>
<!-- /embed -->

(The example uses the 3D classes; the 2D call has the same shape with `Vector2`.)

## Measurements
See the [Measurements of Physics-Intersect-Rays](Physics-Intersect-Rays#measurements): 1.6 to 11 times faster than 1,000 `intersect_ray()` calls (machine and build type there).

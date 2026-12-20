# Physics intersect rays

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/669) [!697](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/697) [!707](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/707)

Cast many rays with one call to `intersect_rays_into()` on `PhysicsDirectSpaceState3D` or `PhysicsDirectSpaceState2D`. Related: [[Class-PhysicsIntersectRaysResult3D]], [[Class-PhysicsIntersectRaysResult2D]]; [[Class-PhysicsDirectSpaceState3D]], [[Class-PhysicsDirectSpaceState2D]], [[Class-PhysicsRayQueryParameters3D]], [[Class-PhysicsRayQueryParameters2D]].

<!-- toc -->
**Contents**

1\. [Why a batch](#why-a-batch)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Result layout](#result-layout)<br>
4\. [Errors and edge cases](#errors-and-edge-cases)<br>
5\. [Use it](#use-it)<br>
&emsp;5.1\. [GDScript](#gdscript)<br>
&emsp;5.2\. [C#](#c)<br>
&emsp;5.3\. [C++ (GDExtension)](#c-gdextension)<br>
6\. [Example](#example)<br>
7\. [Further](#further)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Why a batch
- One call instead of one `intersect_ray_into()` per ray, with the setters and getters paid once per batch.
- Results come back as packed arrays, one entry per ray; no Dictionary per hit.
- Each ray gives the same result as `intersect_ray_into()` with the same parameters.

## Data model and files
- Input: `PhysicsRayQueryParameters3D` (or `2D`) for the mask, the shared exclude set and the flags; two packed arrays, `from` and `to`, one entry per ray.
- `from` and `to` of the parameters object are ignored by the batch.
- Output: one `PhysicsIntersectRaysResult3D` (or `2D`), created once and reused.
- Per-ray exclusion: an optional `RID[]` with one entry per ray, or empty. An invalid `RID` excludes nothing.

## Result layout
- Every array has one entry per ray. Entry `i` belongs to ray `i`.
- `hits`: one byte per ray, `1` for a hit, `0` for a miss.
- `positions`, `normals`: global coordinates; `Vector3(0, 0, 0)` for a miss.
- `collider_ids`, `collider_shapes`: `0` for a miss.
- `collider_face_indices` (3D only): `-1` for a miss; a valid number only for `ConcavePolygonShape3D`.
- `hit_count`: number of rays that hit in the last call.
- Read a single ray with `is_hit(i)`, `get_position(i)`, `get_collider_rid(i)`. An index out of range prints an error.

## Errors and edge cases
- Zero rays: the arrays are emptied and the method returns `0`.
- `from` and `to` differ in size, or `exclude_per_ray` is neither empty nor of the same size: an error is printed, every result array is emptied and the method returns `0`.
- Reuse the result object: every call rewrites all entries and resizes the arrays to the new ray count.
- Do not keep the arrays across calls; read them after the call.
- Faster read path, GDScript: assign the arrays (`hits`, `positions`) to local variables once; this is 1 to 3 % faster than `is_hit()` and `get_position()` per ray.
- Faster read path, C#: the array properties allocate a new managed array per access (13,048 bytes per call in 3D, 9,048 bytes in 2D); `IsHit()` and `GetPosition()` allocate 0 bytes and take the same time within 2 % in GodotPhysics and 10 % in Jolt. Use the methods in code that runs every frame.

## Use it
### GDScript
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

### C#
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

### C++ (GDExtension)
Same five rays, through godot-cpp. Not built or run yet: the test project has no GDExtension example for this feature.
```cpp
// godot-cpp: space is the PhysicsDirectSpaceState3D of the viewport's World3D.
Ref<PhysicsRayQueryParameters3D> parameters = PhysicsRayQueryParameters3D::create(Vector3(), Vector3(0, 1, 0));
PackedVector3Array from = { Vector3(0, 5, 0), Vector3(0.4, 5, 0), Vector3(3, 5, 0), Vector3(-0.4, 5, 0), Vector3(9, 5, 0) };
PackedVector3Array to = { Vector3(0, -5, 0), Vector3(0.4, -5, 0), Vector3(3, -5, 0), Vector3(-0.4, -5, 0), Vector3(9, -5, 0) };
Ref<PhysicsIntersectRaysResult3D> result;
result.instantiate();
int hit_count = space->intersect_rays_into(parameters, from, to, result, TypedArray<RID>());
UtilityFunctions::print("Hits: ", hit_count);
for (int i = 0; i < from.size(); i++) {
	if (result->is_hit(i)) {
		UtilityFunctions::print("Ray ", i, " hit at ", result->get_position(i));
	} else {
		UtilityFunctions::print("Ray ", i, " missed");
	}
}
```

## Example
One box on the floor, five rays straight down: three hit it, two miss. The GDScript and C# files in `minimal-test-projects/physics-intersect-rays` (`scenes/example_gd.tscn`, `scenes/example_cs.tscn`) run this snippet; `scripts/gd/Test.gd` and `scripts/cs/Test.cs` check it.

![Editor Output panel: Hits 3; rays 0, 1 and 3 hit, rays 2 and 4 missed](images/Physics-Intersect-Rays/output-rays.png)

## Further
- Limits and platforms: Windows, Linux, macOS, Android, iOS, Web. One thread only; the batch runs on the calling thread.
- Backends (GodotPhysics 2D and 3D, Jolt, extension servers) are not changed: the batch is a loop over `intersect_ray()` in the base class.
- Not in this version: a backend-side batch, shape batches, point batches, `cast_motions_into`, a C# packed view for the result class.
- Issue: #684 (parent #678, requires #683, measured in #685).

## Measurements
Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11, editor build (Mono). Correctness run in the test project.

| Check | Expected | Measured |
|---|---|---|
| 1,000 batch rays vs 1,000 single `intersect_ray_into()` calls | 0 mismatches | 0 mismatches |
| Hits in the 1,000-ray batch | same count as the 1,000 single calls | 857 hits, 857 single-call hits |
| `exclude_per_ray`, 100 bodies, own body per ray | 0 self-hits | 0 self-hits (100 without) |

Timings (#685). Test project: `unit-test-projects/physics-intersect-rays` (`Benchmark.gd`, `Benchmark.cs`, scenes `bench_gd.tscn`, `bench_cs.tscn`). 1,000 rays, 500 hit (every other ray misses), 100 static bodies, 60 warm-up and 600 measured frames, median usec per frame, median of 5 runs. Hit count and position sum are equal in every row (500 hits); 0 errors.

Machine and build: AMD Ryzen 9 9900X, 24 cores, 62 GB RAM, Windows 11 (10.0.26200). Editor build, Mono, `dev_build=no`, `optimize=speed_trace`; the game assembly built with `dotnet build -p:Optimize=true`. Run with `--headless`. Not an export template. Windows only.

| Case (usec per frame) | GodotPhysics 3D GDScript | GodotPhysics 3D C# | Jolt 3D GDScript | Jolt 3D C# | GodotPhysics 2D GDScript | GodotPhysics 2D C# |
|---|---|---|---|---|---|---|
| 1. `intersect_ray()` x 1,000 | 1,350 | 1,909 | 1,023 | 1,572 | 1,757 | 2,055 |
| 2. `intersect_ray_into()` x 1,000 | 747 (55 % of row 1) | 455 (24 %) | 447 (44 %) | 184 (12 %) | 1,216 (69 %) | 949 (46 %) |
| 3. `intersect_rays_into()` x 1, arrays in locals | 597 (44 % / 80 % of row 2) | 432 (23 % / 95 %) | 306 (30 % / 69 %) | 144 (9 % / 78 %) | 1,077 (61 % / 89 %) | 926 (45 % / 98 %) |
| 4. Row 3 through indexed getters | 606 (81 % of row 2) | 445 (98 %) | 317 (71 %) | 159 (86 %) | 1,090 (90 %) | 929 (98 %) |
| Batch call only, no reading | 426 | 428 | 141 | 142 | 923 | 912 |

| Case | Expected | Measured |
|---|---|---|
| 2, all | max 90 % of row 1 | 55 / 24 / 44 / 12 / 69 / 46 % (columns as above): met |
| 2, C# managed bytes | 0 | 0 in 3D and 2D |
| 3, GDScript | max 50 % of row 1 | 44 % GodotPhysics 3D, 30 % Jolt: met. 61 % GodotPhysics 2D: not met |
| 3, C# | max 80 % of row 2, about 13 KB | 95 % GodotPhysics 3D, 98 % 2D: not met. 78 % Jolt: met. 13,048 bytes 3D, 9,048 bytes 2D |
| 4, C# | max 80 % of row 2, 0 managed bytes | 98 % GodotPhysics 3D, 98 % 2D, 86 % Jolt: not met. 0 bytes: met |
| 5, C# | at least 90 % inside the backend | 99 % GodotPhysics 3D, 100 % GodotPhysics 2D, 97 % Jolt 3D |
| Row 1, C# managed bytes (extra) | not estimated | 152,000 bytes per frame (a Dictionary and `Variant` per hit) |

- Row 5: a `std::chrono::steady_clock` timer around `intersect_ray()` in the loop, summed over 600 calls, 2 runs per language; the timer cost (17 ns per window, 34 ns per ray) is subtracted. Reverted afterwards. The time of the engine call: GodotPhysics 3D 463 usec (459 usec = 99 % in the backend), GodotPhysics 2D 934 usec (930 usec = 100 %), Jolt 3D 147 usec (143 usec = 97 %). Without the correction the shares are 96 %, 98 % and 88 %.
- Outside the backend's `intersect_ray` the loop spends at most 12 % (Jolt, uncorrected), 1 to 3 % corrected. So the batch is a loop in the base class and has no backend virtual.
- One batch against `intersect_ray()`: 1.6 to 11 times faster (GDScript 1.6 to 3.3 times, C# 2.2 to 10.9 times). Against `intersect_ray_into()`: 2 to 5 % faster in C# with GodotPhysics, 22 % in Jolt C#, 11 to 31 % in GDScript.
- Not measured: Linux, macOS, Android, iOS, Web; export templates.

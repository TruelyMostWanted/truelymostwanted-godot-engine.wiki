# Physics intersect rays

Cast many rays with one call to `intersect_rays_into()` on `PhysicsDirectSpaceState3D` or `PhysicsDirectSpaceState2D`. Related: [[Class-PhysicsIntersectRaysResult3D]], [[Class-PhysicsIntersectRaysResult2D]]; `PhysicsRayQueryParameters3D` and `2D` (class pages missing, see report).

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

## Use it
### GDScript
<!-- embed: godot-project/physics-intersect-rays/scripts/gd/Example.gd#L9-L30 -->
<!-- /embed -->

### C#
<!-- embed: godot-project/physics-intersect-rays/scripts/cs/Example.cs#L10-L36 -->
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
One box on the floor, five rays straight down: three hit it, two miss. The GDScript and C# files in `godot-project/physics-intersect-rays/` (`scenes/example_gd.tscn`, `scenes/example_cs.tscn`) run this snippet; `scripts/gd/Test.gd` and `scripts/cs/Test.cs` check it.

## Further
- Limits and platforms: Windows, Linux, macOS, Android, iOS, Web. One thread only; the batch runs on the calling thread.
- Backends (GodotPhysics 2D and 3D, Jolt, extension servers) are not changed: the batch is a loop over `intersect_ray()` in the base class.
- Not in this version: a backend-side batch, shape batches, point batches, `cast_motions_into`.
- Issue: #684 (parent #678, requires #683, measured in #685).

## Measurements
Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11, editor build (Mono). Correctness run in the test project.

| Check | Expected | Measured |
|---|---|---|
| 1,000 batch rays vs 1,000 single `intersect_ray_into()` calls | 0 mismatches | 0 mismatches |
| Hits in the 1,000-ray batch | same count as the 1,000 single calls | 857 hits, 857 single-call hits |
| `exclude_per_ray`, 100 bodies, own body per ray | 0 self-hits | 0 self-hits (100 without) |

Timings are not measured here; they come from #685 (1,000 rays, batch against single calls, GDScript and C#).

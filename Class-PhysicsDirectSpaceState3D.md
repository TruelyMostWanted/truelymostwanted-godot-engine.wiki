# PhysicsDirectSpaceState3D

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
<!-- embed: guides/physics-intersect-rays/scripts/gd/Example.gd#L9-L30 -->
<!-- /embed -->

<!-- embed: guides/physics-intersect-rays/scripts/cs/Example.cs#L10-L36 -->
<!-- /embed -->

(The example uses the 3D classes; the 2D call has the same shape with `Vector2`.)

## Measurements
See the [Measurements of Physics-Intersect-Rays](Physics-Intersect-Rays#measurements): 1.6 to 11 times faster than 1,000 `intersect_ray()` calls (machine and build type there).

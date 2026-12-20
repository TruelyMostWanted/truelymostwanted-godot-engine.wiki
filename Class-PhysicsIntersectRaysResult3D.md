# PhysicsIntersectRaysResult3D

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/669)

**Inherits:** RefCounted < Object

Stores the results of a batch of ray intersection queries.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
5\. [Method Descriptions](#method-descriptions)<br>
6\. [Measurements](#measurements)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

This class contains the intersection information produced by `PhysicsDirectSpaceState3D.intersect_rays_into()`. Entry `i` of every array belongs to ray `i`. Rays that hit nothing hold the miss value given in each property description. The `RID` of the colliding object is only available through `get_collider_rid()`.

Guide: [[Physics-Intersect-Rays]]. For a single ray, see `PhysicsIntersectRayResult3D`.

- Create this object once and reuse it. Every call resizes all arrays and rewrites every entry.
- Read the arrays after the call; do not keep them across calls.
- Only `intersect_rays_into()` writes this object, on the calling thread.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | PackedInt32Array | collider_face_indices | `PackedInt32Array()` |
| 0.3.0 | PackedInt64Array | collider_ids | `PackedInt64Array()` |
| 0.3.0 | PackedInt32Array | collider_shapes | `PackedInt32Array()` |
| 0.3.0 | int | hit_count | `0` |
| 0.3.0 | PackedByteArray | hits | `PackedByteArray()` |
| 0.3.0 | PackedVector3Array | normals | `PackedVector3Array()` |
| 0.3.0 | PackedVector3Array | positions | `PackedVector3Array()` |

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.0 | Object | `get_collider(ray_index: int) const` |
| 0.3.0 | int | `get_collider_face_index(ray_index: int) const` |
| 0.3.0 | int | `get_collider_id(ray_index: int) const` |
| 0.3.0 | RID | `get_collider_rid(ray_index: int) const` |
| 0.3.0 | int | `get_collider_shape(ray_index: int) const` |
| 0.3.0 | Vector3 | `get_normal(ray_index: int) const` |
| 0.3.0 | Vector3 | `get_position(ray_index: int) const` |
| 0.3.0 | bool | `is_hit(ray_index: int) const` |

## Property Descriptions

- **collider_face_indices**: face index per ray, `-1` for a miss. Valid only for `ConcavePolygonShape3D`.
- **collider_ids**: ID of the colliding object per ray, `0` for a miss. Bodies that exist only on the physics server also have `0`; use `hits` to tell a miss from a hit.
- **collider_shapes**: shape index per ray, `0` for a miss.
- **hit_count**: rays that hit in the last `intersect_rays_into()` call.
- **hits**: one byte per ray, `1` for a hit, `0` for a miss.
- **normals**: normal per ray, `Vector3(0, 0, 0)` for a miss.
- **positions**: intersection point per ray in global coordinates, `Vector3(0, 0, 0)` for a miss.

## Method Descriptions

- **get_collider(ray_index)**: colliding object, or `null` on a miss or when it no longer exists. Out of range: error, `null`.
- **get_collider_face_index(ray_index)**: face index, `-1` on a miss. Out of range: error, same value.
- **get_collider_id(ray_index)**: object ID, `0` on a miss. Out of range: error, same value.
- **get_collider_rid(ray_index)**: `RID`, invalid on a miss. Out of range: error, same value.
- **get_collider_shape(ray_index)**: shape index, `0` on a miss. Out of range: error, same value.
- **get_normal(ray_index)**: normal, `Vector3(0, 0, 0)` on a miss. Out of range: error, same value.
- **get_position(ray_index)**: intersection point, `Vector3(0, 0, 0)` on a miss. Out of range: error, same value.
- **is_hit(ray_index)**: `true` if the ray hit a shape. Out of range: error, `false`.

## Measurements

Timings per backend and language, and the read-path advice, are in the [Measurements of Physics-Intersect-Rays](Physics-Intersect-Rays#measurements). In C#, the array properties allocate a new managed array per access (13,048 bytes per call for 1,000 rays in 3D, 9,048 bytes in 2D); the indexed methods allocate 0 bytes (#685).

## Guides

- No guide yet.

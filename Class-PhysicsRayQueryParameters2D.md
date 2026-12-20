# PhysicsRayQueryParameters2D

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#669](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/669)

**Inherits:** RefCounted < Object

Provides parameters for `PhysicsDirectSpaceState2D.intersect_ray()`. This page lists only what this fork changes: the parameters are also the shared settings of `intersect_rays_into()`. For the other members, see the Godot class reference.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
4\. [Measurements](#measurements)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

`PhysicsDirectSpaceState2D.intersect_rays_into()` takes the mask, the shared `exclude` set and the flags (`collide_with_areas`, `collide_with_bodies`, `hit_from_inside`, `hit_back_faces` where they exist) from this object. Guide: [[Physics-Intersect-Rays]]. Related: [[Class-PhysicsDirectSpaceState2D]].

## Properties

| Version | Type | Name | Note |
|---|---|---|---|
| Godot | Vector2 | from | Ignored by `intersect_rays_into()` |
| Godot | Vector2 | to | Ignored by `intersect_rays_into()` |

## Property Descriptions

- **from**: starting point of the ray in global coordinates. Ignored by `PhysicsDirectSpaceState2D.intersect_rays_into()`, which takes its rays from two arrays.
- **to**: ending point of the ray in global coordinates. Ignored by `PhysicsDirectSpaceState2D.intersect_rays_into()`, which takes its rays from two arrays.

## Measurements

No timings of its own; see the [Measurements of Physics-Intersect-Rays](Physics-Intersect-Rays#measurements).

## Guides

- No guide yet.

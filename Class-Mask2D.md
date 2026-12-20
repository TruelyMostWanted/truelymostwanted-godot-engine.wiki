# Mask2D

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#405](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/405) [!628](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/628)

**Inherits:** CanvasGroup < Node2D < CanvasItem < Node < Object

A `CanvasGroup` that masks its children with a texture.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
4\. [Property Descriptions](#property-descriptions)
<!-- /toc -->

## Description

- Draws its children as one group and multiplies the result's alpha with `mask`.
- The mask sits in the local space of the node, follows transform, camera and animation. The texture keeps its pixel size, its top-left corner is at the origin of `mask_transform`.
- Subtree mask: use the `ViewportTexture` of a `SubViewport` as `mask`.
- Notes: `set_material()` is ignored with a warning, a zero or non-finite `mask_transform` is rejected, no nesting in one tree (nest via `SubViewport`), not on viewports with `render_direct_to_screen`, the built-in material is owned by the node.

## Properties

| Type | Name | Default |
|---|---|---|
| `Texture2D` | `mask` | `null` |
| `MaskMode` | `mode` | `MASK_MODE_ALPHA` |
| `Transform2D` | `mask_transform` | `Transform2D(1, 0, 0, 1, 0, 0)` |

Inherited from `CanvasGroup`: `fit_margin`, `clear_margin`, `use_mipmaps`.

## Enumerations

| Constant | Value | Visibility of children |
|---|---|---|
| `MASK_MODE_ALPHA` | 0 | alpha of the mask |
| `MASK_MODE_INVERTED_ALPHA` | 1 | 1 - alpha |
| `MASK_MODE_LUMINANCE` | 2 | luminance * alpha |
| `MASK_MODE_INVERTED_LUMINANCE` | 3 | 1 - luminance * alpha |

Outside the texture: non-inverted modes hide, inverted modes show. A `null` mask draws unmasked.

## Property Descriptions

- `mask`: the mask texture, `null` = unmasked.
- `mode`: how the mask is read.
- `mask_transform`: placement in local space, no per-frame cost.

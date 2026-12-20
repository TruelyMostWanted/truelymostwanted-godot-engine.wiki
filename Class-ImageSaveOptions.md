# ImageSaveOptions

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#101](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/101)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Encoder options for saving an [ImageTexture](https://docs.godotengine.org/en/stable/classes/class_imagetexture.html) or an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) to an image file with [`ResourceSaver.save()`](Class-ResourceSaver#save).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [exr_grayscale](#exr_grayscale)<br>
&emsp;4.2\. [jpg_quality](#jpg_quality)<br>
&emsp;4.3\. [webp_lossy](#webp_lossy)<br>
&emsp;4.4\. [webp_quality](#webp_quality)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [attach_to](#attach_to)<br>
&emsp;5.2\. [detach_from](#detach_from)<br>
&emsp;5.3\. [get_attached](#get_attached)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

[`ResourceSaver.save()`](Class-ResourceSaver#save) writes an [ImageTexture](https://docs.godotengine.org/en/stable/classes/class_imagetexture.html) or an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html) to .png, .jpg, .jpeg, .webp, .exr and .dds files. Its flags cannot carry encoder settings, so they are set in an `ImageSaveOptions` that is attached to the saved resource with `attach_to()`. Without attached options, the defaults of `Image.save_jpg()`, `Image.save_webp()` and `Image.save_exr()` are used. PNG and DDS have no options.

The options are stored as metadata on the resource (key `image_save_options`). They are not shared between resources and not global, so saving from several threads at once is safe. If the resource itself is saved as `.tres` or `.res`, the attached options are saved with it.

**Note:** Encoders that are disabled in a custom build (for example `module_webp_enabled=no`) are not available; saving to their extension then fails with `ERR_FILE_UNRECOGNIZED`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `bool` | [exr_grayscale](#exr_grayscale) | `false` |
| 0.1.0 | `float` | [jpg_quality](#jpg_quality) | `0.75` |
| 0.1.0 | `bool` | [webp_lossy](#webp_lossy) | `false` |
| 0.1.0 | `float` | [webp_quality](#webp_quality) | `0.75` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [attach_to](#attach_to)(resource: `Resource`) |
| 0.1.0 | `void` | [detach_from](#detach_from)(resource: `Resource`) static |
| 0.1.0 | `ImageSaveOptions` | [get_attached](#get_attached)(resource: `Resource`) static |

## Property Descriptions

### exr_grayscale
`bool` **exr_grayscale** = `false`
- `void set_exr_grayscale(value: bool)`
- `bool is_exr_grayscale()`

If `true`, single-channel images (`Image.FORMAT_R8`, `Image.FORMAT_RH`, `Image.FORMAT_RF`) are written to OpenEXR files as a grayscale channel instead of a red channel. Ignored for images with more than one channel. See `Image.save_exr()`.

### jpg_quality
`float` **jpg_quality** = `0.75`
- `void set_jpg_quality(value: float)`
- `float get_jpg_quality()`

Quality of JPEG files, between `0.0` (smallest file) and `1.0` (best quality). See `Image.save_jpg()`.

### webp_lossy
`bool` **webp_lossy** = `false`
- `void set_webp_lossy(value: bool)`
- `bool is_webp_lossy()`

If `true`, WebP files are compressed lossy with `webp_quality`. If `false`, they are lossless.

### webp_quality
`float` **webp_quality** = `0.75`
- `void set_webp_quality(value: float)`
- `float get_webp_quality()`

Quality of lossy WebP files, between `0.0` (smallest file) and `1.0` (best quality). Ignored for lossless WebP. See `Image.save_webp()`.

## Method Descriptions

### attach_to
`void` **attach_to**(resource: `Resource`)

Attaches these options to `resource` (an [ImageTexture](https://docs.godotengine.org/en/stable/classes/class_imagetexture.html) or an [Image](https://docs.godotengine.org/en/stable/classes/class_image.html)). [`ResourceSaver.save()`](Class-ResourceSaver#save) uses them whenever it writes `resource` to an image file. Later changes to these options apply to the next save. Replaces options attached before.

### detach_from
`void` **detach_from**(resource: `Resource`) static

Removes the options attached to `resource`, if any. Its next save uses the default options.

### get_attached
`ImageSaveOptions` **get_attached**(resource: `Resource`) static

Returns the options attached to `resource` with `attach_to()`, or `null` if there are none.

## Example

**GDScript**
```gdscript
var image = Image.create_empty(64, 64, false, Image.FORMAT_RGBA8)
image.fill(Color.CORNFLOWER_BLUE)
var texture = ImageTexture.create_from_image(image)

var options = ImageSaveOptions.new()
options.webp_lossy = true
options.webp_quality = 0.8
options.attach_to(texture)
ResourceSaver.save(texture, "user://textures/blue.webp")

# Back to the defaults.
ImageSaveOptions.detach_from(texture)
```

**C#**
```csharp
var image = Image.CreateEmpty(64, 64, false, Image.Format.Rgba8);
image.Fill(Colors.CornflowerBlue);
var texture = ImageTexture.CreateFromImage(image);

var options = new ImageSaveOptions();
options.WebpLossy = true;
options.WebpQuality = 0.8f;
options.AttachTo(texture);
ResourceSaver.Save(texture, "user://textures/blue.webp");

// Back to the defaults.
ImageSaveOptions.DetachFrom(texture);
```

**C++ (GDExtension)**
```cpp
Ref<Image> image = Image::create_empty(64, 64, false, Image::FORMAT_RGBA8);
image->fill(Color(0.39, 0.58, 0.93));
Ref<ImageTexture> texture = ImageTexture::create_from_image(image);

Ref<ImageSaveOptions> options;
options.instantiate();
options->set_webp_lossy(true);
options->set_webp_quality(0.8);
options->attach_to(texture);
ResourceSaver::get_singleton()->save(texture, "user://textures/blue.webp");

ImageSaveOptions::detach_from(texture); // Back to the defaults.
```

## Guides

- [Guide: Image-Files](Image-Files)

# Image files

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#101](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/101) [!115](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/115) [!128](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/128)

Load screenshots, mod textures and downloaded pictures with `load()`, and save images with `ResourceSaver.save()`. Files that the editor doesn't import (in `user://`, a mod folder, an absolute path, raw files in a PCK) load as an `ImageTexture`, ready for a `Sprite2D` or a material.

To follow along, open the folder `image-files/` of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/image-files): `scenes/example_gd.tscn` (and `example_cs.tscn`) runs the snippets of this page in order, and `resources/` holds the example data (`high_quality_save_options.tres`).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Show a picture from the player's folder](#show-a-picture-from-the-players-folder)<br>
3\. [Edit the pixels of a loaded image](#edit-the-pixels-of-a-loaded-image)<br>
4\. [Save a screenshot as JPEG with a quality](#save-a-screenshot-as-jpeg-with-a-quality)<br>
5\. [Load a large image in the background](#load-a-large-image-in-the-background)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Platforms](#platforms)<br>
&emsp;6.2\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A runtime loader reads PNG, JPEG, WebP, BMP, TGA, SVG, OpenEXR, Radiance HDR, KTX and DDS; a saver writes PNG, JPEG, WebP, OpenEXR and DDS. Because both go through `ResourceLoader` and `ResourceSaver`, the cache, `exists()`, background loading and [path prefixes](Path-Prefixes) work. With the type hint `"Image"` you get the `Image` instead of a texture. Encoder settings such as the JPEG quality come from an `ImageSaveOptions` resource. Imported images in `res://` keep loading through the importer ([which files load raw](Loader-Index#load-runtime-files-next-to-imported-ones)).

Full API: [ImageSaveOptions](Class-ImageSaveOptions), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

Compression, mipmaps and the other options of the editor's Import dock apply to imported images only; a runtime load has none of them.

![Import dock of a PNG with Compress, Mipmaps and Roughness options](images/Image-Files/import-image.png)

## Show a picture from the player's folder

**GDScript**
```gdscript
$Sprite2D.texture = load("user://screenshots/shot.png")
```

**C#**
```csharp
GetNode<Sprite2D>("Sprite2D").Texture = GD.Load<ImageTexture>("user://screenshots/shot.png");
```

**C++ (GDExtension)**
```cpp
Ref<ImageTexture> texture = ResourceLoader::get_singleton()->load("user://screenshots/shot.png");
sprite->set_texture(texture);
```

## Edit the pixels of a loaded image

Pass `"Image"` as type hint. The cache keeps one resource per path, so load with `CACHE_MODE_IGNORE` when the same file is also used as a texture.

**GDScript**
```gdscript
var image := ResourceLoader.load("user://mods/skin.webp", "Image", ResourceLoader.CACHE_MODE_IGNORE) as Image
image.adjust_bcs(1.0, 1.2, 1.0)
$Sprite2D.texture = ImageTexture.create_from_image(image)
```

**C#**
```csharp
var image = ResourceLoader.Load<Image>("user://mods/skin.webp", "Image", ResourceLoader.CacheMode.Ignore);
image.AdjustBcs(1.0f, 1.2f, 1.0f);
GetNode<Sprite2D>("Sprite2D").Texture = ImageTexture.CreateFromImage(image);
```

**C++ (GDExtension)**
```cpp
Ref<Image> image = ResourceLoader::get_singleton()->load("user://mods/skin.webp", "Image", ResourceLoader::CACHE_MODE_IGNORE);
image->adjust_bcs(1.0, 1.2, 1.0);
sprite->set_texture(ImageTexture::create_from_image(image));
```

## Save a screenshot as JPEG with a quality

The extension picks the format. Attach an `ImageSaveOptions` to the image to set the encoder; without it, the defaults apply.

**GDScript**
```gdscript
var image := get_viewport().get_texture().get_image()
var options := ImageSaveOptions.new()
options.jpg_quality = 0.9
options.attach_to(image)
ResourceSaver.save(image, "user://screenshots/shot.jpg")
ImageSaveOptions.detach_from(image)
```

**C#**
```csharp
Image image = GetViewport().GetTexture().GetImage();
var options = new ImageSaveOptions { JpgQuality = 0.9f };
options.AttachTo(image);
ResourceSaver.Save(image, "user://screenshots/shot.jpg");
ImageSaveOptions.DetachFrom(image);
```

**C++ (GDExtension)**
```cpp
Ref<Image> image = get_viewport()->get_texture()->get_image();
Ref<ImageSaveOptions> options;
options.instantiate();
options->set_jpg_quality(0.9);
options->attach_to(image);
ResourceSaver::get_singleton()->save(image, "user://screenshots/shot.jpg");
ImageSaveOptions::detach_from(image);
```

The options are stored as metadata on the image; `detach_from()` removes them so they don't end up in a later `.tres`.

## Load a large image in the background

**GDScript**
```gdscript
ResourceLoader.load_threaded_request("user://photos/large.jpg")
# Later, when load_threaded_get_status() returns THREAD_LOAD_LOADED:
$TextureRect.texture = ResourceLoader.load_threaded_get("user://photos/large.jpg")
```

**C#**
```csharp
ResourceLoader.LoadThreadedRequest("user://photos/large.jpg");
// Later, when LoadThreadedGetStatus() returns Loaded:
GetNode<TextureRect>("TextureRect").Texture = (Texture2D)ResourceLoader.LoadThreadedGet("user://photos/large.jpg");
```

**C++ (GDExtension)**
```cpp
ResourceLoader::get_singleton()->load_threaded_request("user://photos/large.jpg");
// Later, when load_threaded_get_status() returns THREAD_LOAD_LOADED:
texture_rect->set_texture(ResourceLoader::get_singleton()->load_threaded_get("user://photos/large.jpg"));
```

## Further

### Platforms

All platforms. On the Web, files come from `user://` (IndexedDB) and the PCK, and the single-threaded export decodes background loads on the main thread. On Android and iOS, mind the memory of large images: `width × height × 4` bytes plus the copy on the GPU.

### Limitations

- BMP, TGA, SVG, HDR and KTX can be loaded but not saved.
- No import settings at runtime: no mipmaps, no compression, SVG is rasterized at scale 1.0.
- With `"Image"`, a layered DDS or KTX file gives only its first image.
- Formats whose module is disabled in a custom build (for example `module_webp_enabled=no`) are not recognized.

Issue: #101

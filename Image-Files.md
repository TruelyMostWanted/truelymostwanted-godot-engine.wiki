# Image files

Image files that are not imported (screenshots in `user://`, textures of a mod folder, files at an absolute path, raw files in a PCK) load through `ResourceLoader.load()` as an `ImageTexture`, ready for a `Sprite2D` or a material; with the type hint `"Image"` the loader returns the `Image`. `ResourceSaver.save()` writes an `ImageTexture` or an `Image` to PNG, JPEG, WebP, OpenEXR and DDS. Because the files go through `ResourceLoader`, the cache, `exists()`, `load_threaded_request()` and path prefixes work. Encoder settings come from an [ImageSaveOptions](Class-ImageSaveOptions) resource. Which files the runtime loader takes and which stay with the importer: [Loader-Index](Loader-Index#runtime-loaders-and-imported-files).

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
# Load as ImageTexture, or as Image with the type hint.
$Sprite2D.texture = ResourceLoader.load("user://screenshots/shot.png") as ImageTexture
var image := ResourceLoader.load("user://mods/skin.webp", "Image", ResourceLoader.CACHE_MODE_IGNORE) as Image

# Save, with encoder options.
var options := ImageSaveOptions.new()
options.jpg_quality = 0.9
options.attach_to(image)
ResourceSaver.save(image, "user://textures/orange.jpg")
ImageSaveOptions.detach_from(image)

# In the background.
ResourceLoader.load_threaded_request("user://photos/large.jpg")
```

**C#**
```csharp
GetNode<Sprite2D>("Sprite2D").Texture = ResourceLoader.Load<ImageTexture>("user://screenshots/shot.png");
var image = ResourceLoader.Load<Image>("user://mods/skin.webp", "Image", ResourceLoader.CacheMode.Ignore);

var options = new ImageSaveOptions { JpgQuality = 0.9f };
options.AttachTo(image);
ResourceSaver.Save(image, "user://textures/orange.jpg");
ImageSaveOptions.DetachFrom(image);

ResourceLoader.LoadThreadedRequest("user://photos/large.jpg");
```

**C++ (GDExtension)**
```cpp
Ref<ImageTexture> texture = ResourceLoader::get_singleton()->load("user://screenshots/shot.png");
sprite->set_texture(texture);
Ref<Image> image = ResourceLoader::get_singleton()->load("user://mods/skin.webp", "Image", ResourceLoader::CACHE_MODE_IGNORE);

Ref<ImageSaveOptions> options;
options.instantiate();
options->set_jpg_quality(0.9);
options->attach_to(image);
ResourceSaver::get_singleton()->save(image, "user://textures/orange.jpg");
ImageSaveOptions::detach_from(image);

ResourceLoader::get_singleton()->load_threaded_request("user://photos/large.jpg");
```

## Reference

| Call | Result |
|---|---|
| `load(path)`, hint `"ImageTexture"`, `"Texture2D"`, `"Texture"` | `ImageTexture` |
| `load(path, "Image")` | `Image` (first image only for layered DDS/KTX) |
| `ResourceSaver.save(texture_or_image, path)` | `.png`, `.jpg`, `.jpeg`, `.webp`, `.exr`, `.dds`; other extensions fail with `ERR_FILE_UNRECOGNIZED`. Compressed images are decompressed for the encoders (DDS keeps the compression). |
| `ImageSaveOptions.attach_to(resource)`, `detach_from(resource)`, `get_attached(resource)` | Attach encoder options (`jpg_quality`, `webp_lossy`, `webp_quality`, `exr_grayscale`) to a resource; every later save uses them. |

Loadable: PNG, JPEG, WebP, BMP, TGA, SVG, OpenEXR, Radiance HDR, KTX (`.ktx`, `.ktx2`) and DDS.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS | ✔ | |
| Android, iOS | ✔ | Mind memory for large images. |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. Single-threaded export: `load_threaded_request()` decodes on the main thread. |

## Limitations

- No encoder for BMP, TGA, SVG, HDR and KTX, so they cannot be saved.
- No import settings (mipmaps, compression, SVG scale; SVG is rasterized at 1.0). Layered DDS/KTX load as before; with `"Image"` only the first image is read.
- The cache keeps one resource per path: to get the same file as `ImageTexture` and as `Image`, load one with `CACHE_MODE_IGNORE`.
- An image needs `width × height × 4` bytes (RGBA8) plus the GPU copy.
- Formats whose module is disabled in a custom build (for example `module_webp_enabled=no`) are not recognized.
- `ImageSaveOptions` are stored as metadata on the resource, so saving it as `.tres` or `.res` stores them too.

Classes: [ImageSaveOptions](Class-ImageSaveOptions), [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).
Issue: #101

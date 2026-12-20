# Resource format limits

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2) [!42](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/42)

Upstream Godot holds at most 64 resource format loaders and 64 savers; a plugin that adds one more fails, and its file format is silently missing. This engine has no such limit, so projects with many plugins and custom formats keep working.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Register many formats](#register-many-formats)<br>
3\. [Further](#further)
<!-- /toc -->

## How it works

Loaders and savers are kept in growing lists instead of fixed arrays. Nothing else changes: the same calls, the same order (a format added with `at_front = true` is asked first, otherwise the first matching format wins). Formats can be added and removed at any time, even while other threads load: each load works on a snapshot of the list, and a removed format stays alive until the loads that use it are done.

Full API: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).

## Register many formats

Register loaders and savers as usual, as many as you need.

**GDScript**
```gdscript
for extension in ["foo", "bar", "baz"]:
	ResourceLoader.add_resource_format_loader(MyLoader.new(extension))
	ResourceSaver.add_resource_format_saver(MySaver.new(extension))
```

**C#**
```csharp
foreach (string extension in new[] { "foo", "bar", "baz" })
{
    ResourceLoader.AddResourceFormatLoader(new MyLoader { Extension = extension });
    ResourceSaver.AddResourceFormatSaver(new MySaver { Extension = extension });
}
```

**C++ (GDExtension)**
```cpp
for (const String &extension : { "foo", "bar", "baz" }) {
	Ref<MyLoader> loader;
	loader.instantiate();
	loader->set_extension(extension);
	ResourceLoader::get_singleton()->add_resource_format_loader(loader);

	Ref<MySaver> saver;
	saver.instantiate();
	saver->set_extension(extension);
	ResourceSaver::get_singleton()->add_resource_format_saver(saver);
}
```

For a format that only needs a load and a save function, [Simple Resource Formats](Simple-Resource-Formats) is shorter.

![Editor Output panel: 100 loaders and 100 savers registered, files fmt0, fmt63, fmt64 and fmt99 load, save to fmt99 OK](images/Resource-Format-Limits/many-formats.png)

## Further

- **Limits:** Every loader is still asked in order for paths its extension doesn't explain; with hundreds of loaders that gets slower. The [Loader Index](Loader-Index) makes the common case fast.
- **Platforms:** All platforms. In the single-threaded Web export, the lock around the list is never contended.
- **Related:** the engine registers many formats itself: [image](Image-Files), [audio](Audio-Files), [video](Video-Files), [scene](Scene-Formats) and [font](Font-Files) files, and two loaders per text format ([Text Serialization](Text-Serialization): plain data files and serialized resources). [Simple Resource Formats](Simple-Resource-Formats) adds one with two functions.
- Class reference: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver), [ResourceFormatLoader](Class-ResourceFormatLoader).

Issue: #2

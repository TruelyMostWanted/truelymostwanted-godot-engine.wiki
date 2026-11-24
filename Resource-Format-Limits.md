# Resource format limits

Upstream Godot holds at most 64 resource format loaders and 64 savers; a plugin that adds one more fails, and its file format is silently missing. This engine has no such limit, so projects with many plugins and custom formats keep working.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Register many formats](#register-many-formats)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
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

## Platforms

All platforms. In the single-threaded Web export, the lock around the list is never contended.

## Limitations

- Every loader is still asked in order for paths its extension doesn't explain; with hundreds of loaders that gets slower. The [Loader Index](Loader-Index) makes the common case fast.

Issue: #2

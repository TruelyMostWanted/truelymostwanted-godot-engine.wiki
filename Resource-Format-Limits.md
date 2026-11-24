# Resource format limits

Upstream Godot keeps `ResourceFormatLoader`s and `ResourceFormatSaver`s in fixed arrays of 64 entries; when full, `add_resource_format_loader()` and `add_resource_format_saver()` fail and the format is silently missing. This engine removes the limit. The API and the lookup order do not change: a format added with `at_front = true` wins, otherwise the first matching format wins.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Platforms](#platforms)<br>
3\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Register loaders and savers as usual, as many as you need.

**GDScript**
```gdscript
for extension in ["foo", "bar", "baz"]:  # any number of formats
	ResourceLoader.add_resource_format_loader(MyLoader.new(extension))
	ResourceSaver.add_resource_format_saver(MySaver.new(extension))
```

**C#**
```csharp
foreach (string extension in new[] { "foo", "bar", "baz" }) // any number of formats
{
    ResourceLoader.AddResourceFormatLoader(new MyLoader { Extension = extension });
    ResourceSaver.AddResourceFormatSaver(new MySaver { Extension = extension });
}
```

**C++ (GDExtension)**
```cpp
for (const String &extension : { "foo", "bar", "baz" }) { // any number of formats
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

Formats may be added or removed at any time, also while other threads load. Each lookup works on a snapshot: a running load keeps the formats it saw, and a removed format stays alive until that load is done.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | The single-threaded export never contends the lock. |

## Limitations

- No new API and no project setting for a soft limit.
- Every lookup tries the formats in order (one `recognize_path()` per format); hundreds of formats make it slower. See [Loader-Index](Loader-Index) for the fast path.
- Each lookup takes a short lock to get the snapshot; the formats are called without a lock.

Classes: [ResourceLoader](Class-ResourceLoader), [ResourceSaver](Class-ResourceSaver).
Issue: #2

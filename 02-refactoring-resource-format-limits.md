# No limit on resource format loaders and savers

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Registering many formats](#registering-many-formats)<br>
5\. [Adding and removing formats while resources load](#adding-and-removing-formats-while-resources-load)<br>
6\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Upstream Godot keeps the registered `ResourceFormatLoader`s and `ResourceFormatSaver`s in fixed arrays of 64 entries. The engine itself already uses about 23 loaders and 15 savers, and every loader or saver from a script, a C# class or a GDExtension takes one more slot. Once the array is full, `add_resource_format_loader()` and `add_resource_format_saver()` fail with an error in the log, and the format is silently missing.

This engine removes the limit. You can register as many loaders and savers as you need. Nothing changes in the API or in the lookup order: a format added with `at_front = true` still wins over older ones, and otherwise the first matching format wins.

## References

- Issue: [#2](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2)
- Checks: [`02-refactoring-resource-format-limits/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/02-refactoring-resource-format-limits) in godot-custom-build-project
- Official guide: [Custom resource format loaders](https://docs.godotengine.org/en/stable/contributing/development/core_and_modules/custom_resource_format_loaders.html)

## What is not covered

- No new API. `ResourceLoader` and `ResourceSaver` keep their methods.
- No project setting for a soft limit or warning.

## Registering many formats

Register loaders and savers as usual. There is no upper bound any more.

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

## Adding and removing formats while resources load

Formats may be added or removed at any time, also while other threads load resources with `load_threaded_request()`. Each lookup works on a snapshot of the registered formats: a load that already started keeps using the formats it saw, and a removed format stays alive until that load is done.

## Limitations

| Platform | Works | Notes |
|---|---|---|
| Windows | ✔ | |
| Linux | ✔ | |
| macOS | ✔ | |
| Android | ✔ | |
| iOS | ✔ | |
| Web | ✔ | Same behavior; the single-threaded export never contends the lock. |

- Every lookup tries the formats in order, so hundreds of formats make each lookup a little slower (one `recognize_path()` call per format). This was already the case with fewer formats.
- Each lookup takes a short lock to get the current snapshot; the formats themselves are called without a lock.

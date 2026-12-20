# Packed Array Views

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#670](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/670) [!693](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/693) [!703](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/703) [!705](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/705)

Read a packed array from C# without copying it. `Variant.AsPackedArray<T>()` and 14 engine getters such as `Image.GetDataPacked()` return a `Godot.Collections.PackedArray<T>`, and its `AsReadOnlySpan()` reads the buffer the engine holds. Related: [Data Tables](Data-Tables), [Array Capacity](Array-Capacity).

- C# only. GDScript and GDExtension work on the packed array itself and need no view.
- Read-only. To write, pass a `T[]` or a `ReadOnlySpan<T>` to the engine method, as before.
- Test project: [`packed-array-views`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/packed-array-views).

<!-- toc -->
**Contents**

1\. [Read a column without a copy](#read-a-column-without-a-copy)<br>
2\. [Element types](#element-types)<br>
3\. [A view is a snapshot](#a-view-is-a-snapshot)<br>
4\. [A packed array from Get or Call](#a-packed-array-from-get-or-call)<br>
5\. [Views from engine getters](#views-from-engine-getters)<br>
6\. [The span rule](#the-span-rule)<br>
7\. [Invalid uses](#invalid-uses)<br>
8\. [Threads](#threads)<br>
9\. [Class reference](#class-reference)<br>
10\. [GDScript and GDExtension](#gdscript-and-gdextension)<br>
11\. [Reference](#reference)<br>
12\. [Platforms](#platforms)<br>
13\. [Measurements](#measurements)
<!-- /toc -->

## Read a column without a copy

`units` is a [`DataTable`](Class-DataTable) whose column 0 is the int column `hp` with the rows 40, 55 and 30. The snippets need `using System;`, `using Godot;` and `using Godot.Collections;`.

```csharp
using Variant column = units.GetColumnValues(0);
using PackedArray<long> hp = column.AsPackedArray<long>();
long total = 0;
foreach (long value in hp.AsReadOnlySpan())
{
    total += value;
}
GD.Print("Rows: ", hp.Count, ", total hp: ", total);
```

The view adds its own reference to the buffer. The `Variant` keeps its reference, so both get a `using`.

## Element types

`T` must be the element type of the packed array. Nothing is converted.

| `T` | Packed type | `T` | Packed type |
|---|---|---|---|
| `byte` | `PackedByteArray` | `Vector2` | `PackedVector2Array` |
| `int` | `PackedInt32Array` | `Vector3` | `PackedVector3Array` |
| `long` | `PackedInt64Array` | `Vector4` | `PackedVector4Array` |
| `float` | `PackedFloat32Array` | `Color` | `PackedColorArray` |
| `double` | `PackedFloat64Array` | `string` | none: `PackedStringArray` stays `string[]` |

An int column of a `DataTable` is a `PackedInt64Array` (`long`), a float column a `PackedFloat64Array` (`double`).

A wrong `T` throws:

```csharp
try
{
    using PackedArray<int> wrong = column.AsPackedArray<int>();
}
catch (InvalidCastException exception)
{
    GD.Print(exception.Message);
}
```

Prints `Cannot view a Variant of type PackedInt64Array as PackedArray<Int32>.`

## A view is a snapshot

```csharp
units.SetCell(0, 0, 100);
GD.Print("View still reads: ", hp.AsReadOnlySpan()[0], ", table now has: ", units.GetCell(0, 0));
```

While a view lives, the engine copies the whole buffer before its next write. The view keeps the old values. Dispose a view as soon as the data is read. A view kept in a field goes stale with the first engine write and holds a second buffer of the same size until it is disposed. Taking a new view each frame while the engine writes each frame costs one full copy per frame.

## A packed array from Get or Call

```csharp
SetMeta("path", new Vector2[] { new(0, 0), new(4, 3) });
using Variant stored = GetMeta("path");
using PackedArray<Vector2> path = stored.AsPackedArray<Vector2>();
ReadOnlySpan<Vector2> points = path.AsReadOnlySpan();
GD.Print("Path length: ", points[0].DistanceTo(points[1]));
```

## Views from engine getters

Engine getters that return an array they store have a sibling `<Name>Packed()` that returns a view instead of a `T[]` copy. It takes the same arguments, and the `T[]` method stays as it is.

```csharp
Image image = Image.CreateEmpty(64, 64, false, Image.Format.Rgba8);
using PackedArray<byte> pixels = image.GetDataPacked();
GD.Print("Image bytes: ", pixels.Count);
```

| Class | Sibling | `T` |
|---|---|---|
| `Image` | `GetDataPacked()` | `byte` |
| `StreamPeerBuffer` | `GetDataArrayPacked()` | `byte` |
| `HeightMapShape3D` | `GetMapDataPacked()` | `float` (`double` with `precision=double`) |
| `ConcavePolygonShape3D` | `GetFacesPacked()` | `Vector3` |
| `NavigationMesh` | `GetVerticesPacked()` | `Vector3` |
| `NavigationPolygon` | `GetVerticesPacked()` | `Vector2` |
| `NavigationMeshSourceGeometryData3D` | `GetVerticesPacked()`, `GetIndicesPacked()` | `float`, `int` |
| `Occluder3D` | `GetVerticesPacked()`, `GetIndicesPacked()` | `Vector3`, `int` |
| `FontFile` | `GetDataPacked()` | `byte` |
| `HttpResponse` | `GetBodyPacked()` | `byte` |
| `ImporterMesh` | `GetSurfaceLodIndicesPacked(surfaceIdx, lodIdx)` | `int` |
| `MultiMesh` | `GetBufferPacked()` | `float` |

- Dispose the view before the engine writes to the array (for example `Image.SetPixel`), or the engine copies the whole buffer first. The view then keeps the old values.
- `MultiMesh.GetBufferPacked()` saves the managed copy; in the Compatibility renderer with colors or custom data, the renderer also builds the buffer on every call (#704). Without colors and custom data it uses a cache (not measured).
- Size rule: below about 256 elements the copy is faster than the view (measured in #682, row 4); use the view for large arrays and for arrays that you read often without writing.
- Getters that build their array on every call (`Mesh.GetFaces()`, `AudioStreamWav.Data`) have no sibling: a view would save nothing in the engine. The Curve bake caches and the `CpuParticles` emission arrays are not in the list yet.

## The span rule

A span is a raw pointer into the engine buffer and keeps nothing alive. It is valid only while its `PackedArray<T>` is reachable and not disposed.

- `using` guarantees both.
- Without `using`, call `GC.KeepAlive(view)` after the last read of the span.
- Never call `AsReadOnlySpan()` on a temporary: `v.AsPackedArray<long>().AsReadOnlySpan()`.

## Invalid uses

| Invalid use | Result |
|---|---|
| `T` does not match the packed type exactly, is none of the nine types, or the `Variant` holds anything else, is `default` or was disposed through this struct copy | `InvalidCastException`: `Cannot view a Variant of type PackedInt64Array as PackedArray<Int32>.` |
| `AsPackedArray<string>()` | compile error CS8377 |
| More than 2^31-1 elements | `OverflowException`, no view |
| `Count` or `AsReadOnlySpan()` on a disposed view | `ObjectDisposedException`; a second `Dispose()` does nothing |
| Span read after `Dispose()`, or after the view became unreachable | undefined (use-after-free), not detectable |
| `Dispose()` while another thread still reads a span | undefined (use-after-free), not detectable |
| `AsPackedArray<T>()` on another copy of a `Variant` struct that was disposed through a different copy | undefined (use-after-free), not detectable; the same as every `As…()` method |
| `AsPackedArray<T>()` while another thread writes to, resizes or frees the packed array the `Variant` shares | undefined (data race), not detectable |
| Engine code that took a raw pointer to the buffer before the view existed and still writes through it | the view may show changed or torn values; the memory stays valid |
| `Variant.From(view)`, `Variant.As<PackedArray<long>>()`, `[Export]` of a view | not a Variant type, not supported |
| Missing `Dispose()` | the engine copies on its next write until the finalizer runs; the editor and debug exports warn once per `T` |

The warning in the editor and in debug exports:

```
WARNING: PackedArray<Int64> (1000000 elements) was not disposed. Call Dispose() or use 'using'; until then the engine copies the buffer on its next write.
```

## Threads

Creating, reading and disposing a view is allowed on any thread. Any number of threads may read one view.

The engine disposes every view that is still alive when it unloads the C# assemblies (shutdown; in the editor also a reload of the assemblies). Spans of such a view are invalid afterwards. No warning is printed then.

## Class reference

`Godot.Collections.PackedArray<T> where T : unmanaged`, sealed, `IDisposable`. No public constructor.

| Member | Description |
|---|---|
| `int Count` | Number of elements. Fixed for the lifetime of the view. |
| `ReadOnlySpan<T> AsReadOnlySpan()` | The elements, without a copy. See the span rule. |
| `void Dispose()` | Releases the reference to the buffer. Every span obtained before becomes invalid. |
| `PackedArray<T> Variant.AsPackedArray<T>()` | A view of the packed array in the `Variant`. Adds its own reference. |
| `PackedArray<T> <Class>.<Name>Packed(...)` | A view of the array an engine getter returns, see [Views from engine getters](#views-from-engine-getters). Takes over the reference of the return value. |

It has no indexer and no enumerator: use `foreach` over `AsReadOnlySpan()`. Compare contents with `a.AsReadOnlySpan().SequenceEqual(b.AsReadOnlySpan())`.

## GDScript and GDExtension

No API. A `Packed*Array` in GDScript and in C++ (godot-cpp) already shares its buffer with the engine until one side writes.

**GDScript**
```gdscript
var hp: PackedInt64Array = units.get_column_values(0)
var total: int = 0
for value: int in hp:
	total += value
print("Rows: ", hp.size(), ", total hp: ", total)
```

## Reference

- Issues [#681](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/681), [#702](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/702) (getter siblings), data model [#680](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/680), concept [#676](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/676).
- Engine files: `modules/mono/glue/GodotSharp/GodotSharp/Core/PackedArray.cs`, `Core/Variant.cs`; the list of getter siblings is `packed_view_getters` in `modules/mono/editor/bindings_generator.cpp`. There is no own class page: the class has no class XML.

## Platforms

Windows, Linux, macOS, Android, iOS: yes. Web: no, the C# module does not build there.

## Measurements

Windows 11, AMD Ryzen 9 9900X (24 threads), 62 GB RAM, .NET 11.0.0, workstation GC. No release build: no export template was available.

Scratch tree, before the review: editor binary `4.8.rc1.mono.37e70e876` with the C# of that commit plus this feature, GodotSharp Debug. 10,000 x `AsPackedArray<long>()` + `Dispose()` on an 8,000,000 B column, 5 runs.

| Check | Expected | Measured |
|---|---|---|
| gen-2 collections | 0 | 0 in all 5 runs |
| managed allocation per pair | about 56 B plus one tracker entry | 112 B |

A view does not report its buffer to the GC with `GC.AddMemoryPressure`: with that call the same loop ran 3 to 5 gen-2 collections. The speed against a `T[]` copy is measured in [#682](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/682).

Branch build: Mono editor of this branch (`4.8.rc1.mono.acdd9e664` plus the review fixes in C#), GodotSharp Debug.

| Check | Expected | Measured |
|---|---|---|
| Column held by the table, 2 `Variant`s and 1 view: buffer refcount | 4 | 4 |
| + a second view, + a third | 5, 6 | 5, 6 |
| `Dispose()` of both, one of them twice | 4 | 4 |
| 10,000 create/dispose pairs | 4 | 4 |
| 3 undisposed `PackedArray<long>`, finalizers run: refcount, warnings | back by 3, 1 | back by 3, 1 |
| 1 undisposed `PackedArray<double>`: warnings | 1 | 1 |

Getter siblings (#702): Mono editor of branch `702-feature-csharp-packed-getters` (base `781dfe46d`), GodotSharp Debug, same machine. `Image` 1024 x 1024 RGBA8 (4,194,304 B), 1,000 calls per measurement, median of the repeats, 3 runs.

| `Image` 1024 x 1024 RGBA8 | Expected | Measured |
|---|---|---|
| `GetData()` (copy): time per call | about 500 µs | 341 to 383 µs |
| `GetData()`: allocation per call | 4 MB | 4,194,328 B |
| `GetData()`: gen-2 collections per 1,000 calls | no estimate | 318 to 327 |
| `GetDataPacked()` (view): time per call | under 1 µs | 0.148 to 0.174 µs |
| `GetDataPacked()`: allocation per call | 224 B | 112 B |
| `GetDataPacked()`: gen-2 collections per 1,000 calls | 0 | 0 |

Copy against view (#682, rows 1 to 4). Machine: Windows 11 Pro, AMD Ryzen 9 9900X, 62 GB RAM. Build: Mono editor build `5df7442762` (`truely/build.ps1 module_mono_enabled=yes tests=yes accesskit=no d3d12=no`), GodotSharp Release, project ExportRelease, .NET 11, workstation GC. Not an export template. Median of 5 runs, 1,000 calls per value, GC time included.

| Row: case | Expected | Measured |
|---|---|---|
| 1: 1,000,000-row int column, `GetColumnValues(c).AsInt64Array()` | 8 MB copied per call, 0.5-2 ms | 8,000,152 B allocated, 1.05 ms, 397 gen-2 collections per 1,000 calls |
| 2: same column, `AsPackedArray<long>()` | 0 B copied, 2-3 small objects, under 1 µs | 0 B copied, 224 B (112 B view + 112 B `Variant`), 0.35 µs, 0 gen-2 collections |
| 3: engine `set_cell` on that column: view alive / view and `Variant` disposed | one 8 MB copy / 0 B | +8,000,024 B static memory and 1.12 ms / 0 B and 0.22 µs |
| 4: small arrays, copy vs. view | view not faster at 16-64; break-even unknown | copy 32-67 ns, view 97-125 ns at 16-64; break-even 256 elements (512 in 2 of 5 runs) |

Row 2 has 224 B instead of "2-3 small objects": one 112 B view plus one 112 B `Variant`, so 2 objects. Not explained: the copy at n=16 is slower than at n=32 in all 5 runs; 16-40 B extra per row-1 call; +24 B static memory in row 3.

Reading the `MultiMesh` buffer (#704). Machine: AMD Ryzen 9 9900X (24 threads), 62 GB RAM, RTX 3080, Windows 11. Build: Mono editor build of branch `704-performance-multimesh-view-bench` (base 3944173ffe, `module_mono_enabled=yes accesskit=no d3d12=no`), GodotSharp Debug and project Debug (the editor binary does not load a Release GodotSharp), .NET 11, workstation GC. Window open (no `--headless`), Vulkan Forward+ and OpenGL 3.3 Compatibility. 100,000 instances, `Transform3D` + color (6.4 MB), 1,000 calls per repeat, 3 warm-up rounds, median of 5 repeats per process, 5 processes, median of those. GC time included.

| Case | Expected | Measured | Delta |
|---|---|---|---|
| Forward+: `GetBuffer()` | about 1,000 us, 4.8 MB | 1,456 us, 6,400,024 B, 400 gen-2 per 1,000 calls | +46 % time, +33 % bytes |
| Forward+: `Get("buffer").AsPackedArray<float>()` | about 500 us, 224 B | 707 us, 827 B, 1 gen-2 | +41 % time, +603 B |
| Compatibility: `GetBuffer()` | about 500 us, 4.8 MB | 1,946 us, 6,400,024 B, 400 gen-2 | +289 % time, +33 % bytes |
| Compatibility: view | under 1 us, 0 copies | 1,290 us, 827 B, 1 gen-2 | +1,290 us |

- Bytes: with colors one instance is 16 floats, so the buffer is 6.4 MB, not 4.8 MB (the size without colors).
- Forward+ view 827 B instead of 224 B: `Get("buffer")` adds the property-name marshaling, the result `Variant` and the wrapper. Not split further.
- Compatibility: with colors or custom data the renderer decompresses into a new `Vector<float>` per call (`drivers/gles3/storage/mesh_storage.cpp:2133-2175`), so the native build (1.29 ms) is paid here too. A `MultiMesh` without colors and custom data uses the cache; not measured.
- The view saves the managed copy and the GC load in both renderers (6.4 MB to 0.8 KB per call, 400 gen-2 collections to 1 per 1,000 calls) and 51 % (Forward+) / 34 % (Compatibility) of the time.
- Not measured: Linux, macOS, Android, iOS, Release GodotSharp, Compatibility without colors. No console error or warning in the 10 runs.

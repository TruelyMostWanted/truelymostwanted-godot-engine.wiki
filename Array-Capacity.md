# Array capacity

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#640](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/640) [!663](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/663) [!725](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/725)

Reserve the memory of an `Array` or a packed array before you fill it, so that appends do not reallocate again and again. Trim the memory again when the array is final.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Reserve before filling](#reserve-before-filling)<br>
3\. [Trim after filling](#trim-after-filling)<br>
4\. [Typed arrays](#typed-arrays)<br>
5\. [Copy with room to grow](#copy-with-room-to-grow)<br>
6\. [Packed arrays](#packed-arrays)<br>
&emsp;6.1\. [Limits](#limits)<br>
&emsp;6.2\. [Automatic shrinking](#automatic-shrinking)<br>
&emsp;6.3\. [Shared arrays in GDScript](#shared-arrays-in-gdscript)<br>
&emsp;6.4\. [Memory](#memory)<br>
7\. [Errors](#errors)<br>
8\. [Further](#further)<br>
&emsp;8.1\. [Reference](#reference)<br>
&emsp;8.2\. [Platforms](#platforms)<br>
&emsp;8.3\. [Measurements](#measurements)
<!-- /toc -->

## How it works

- `get_capacity()` is the number of elements the array can hold without a new allocation. `size()` is the number of elements in use.
- Godot grows the capacity by about 1.5x when an append does not fit. `reserve()` jumps there in one step.
- Removing elements shrinks the capacity automatically when fewer than 1/4 of it is used. A reserved capacity can be given back this way.
- Capacity is not part of `==`, hashing or serialization. `duplicate()` keeps it.
- Reserved memory = `capacity * sizeof(Variant)`, 24 bytes per element on 64-bit.

## Reserve before filling

**GDScript**
```gdscript
var scores := Array.with_capacity(100000)
for i in 100000:
	scores.append(i)
print(scores.get_capacity())
```

**C#**
```csharp
var scores = Godot.Collections.Array.WithCapacity(100000);
for (int i = 0; i < 100000; i++)
{
	scores.Add(i);
}
GD.Print(scores.Capacity);
```

**C++ (GDExtension)**
```cpp
Array scores;
scores.reserve(100000);
for (int i = 0; i < 100000; i++) {
	scores.append(i);
}
UtilityFunctions::print(Variant(scores).call("get_capacity"));
```

`reserve()` never shrinks. It returns `ERR_INVALID_PARAMETER` for a negative value or a value above 2147483647, and `ERR_LOCKED` for a read-only array.

## Trim after filling

`trim_excess()` sets the capacity to `size()`. It frees the unused memory of a final array, for example before you store it in a long-lived resource.

**GDScript**
```gdscript
scores.trim_excess()
```

**C#**
```csharp
scores.TrimExcess();
```

**C++ (GDExtension)**
```cpp
scores.trim_excess();
```

On a shared copy, `trim_excess()` makes its own copy first, so other references keep their memory.

## Typed arrays

The static `Array.with_capacity_typed(capacity, type, class_name, script)` creates an empty typed array with reserved capacity. In C#, use `Array<T>.WithCapacity()`.

**GDScript**
```gdscript
var values: Array[int] = Array.with_capacity_typed(1000, TYPE_INT, &"", null)
```

**C#**
```csharp
var values = Godot.Collections.Array<int>.WithCapacity(1000);
```

**C++ (GDExtension)**
```cpp
Array values;
values.reserve(1000);
```

In GDScript `capacity` is no member any more; read it with `get_capacity()` and reserve with `reserve()`. In C#, the `Capacity` property reads and writes the reserved size exactly. It throws `ArgumentOutOfRangeException` below `Count` (or negative) and `InvalidOperationException` on a read-only array.

## Copy with room to grow

`Array(from)` returns the same array, and `duplicate()` keeps the capacity of the source. `Array.copy_of()` returns a new shallow copy whose capacity is the next power of two of the size (`0` for an empty array), so the copy can grow before it reallocates. A typed array keeps its type.

**GDScript**
```gdscript
var copy: Array = Array.copy_of(items)
```

**C#**
```csharp
var copy = new Godot.Collections.Array(items);
var typedCopy = new Godot.Collections.Array<int>(values);
```

**C++ (GDExtension)**
```cpp
Array copy = Array::copy_of(items);
```

In C#, the constructors that take a collection reserve the same way when the collection knows its count.

## Packed arrays

All ten packed arrays have the same three methods as `Array`: `PackedByteArray`, `PackedInt32Array`, `PackedInt64Array`, `PackedFloat32Array`, `PackedFloat64Array`, `PackedStringArray`, `PackedVector2Array`, `PackedVector3Array`, `PackedColorArray` and `PackedVector4Array`.

- `get_capacity()`: elements the array can hold without a new allocation, always at least `size()`. There is no `capacity` member and no setter; use `reserve()` and `trim_excess()`.
- `reserve(capacity)`: reserves at least that much. It never shrinks and never changes the size. It returns `OK`, `ERR_INVALID_PARAMETER` or `ERR_OUT_OF_MEMORY`.
- `trim_excess()`: sets the capacity to `size()`. It returns `OK` or `ERR_OUT_OF_MEMORY`.
- There are no new constructors and no `copy_of()` for packed arrays.

**GDScript**
```gdscript
var coordinates := PackedVector2Array()
coordinates.reserve(1000)
for i in 1000:
	coordinates.append(Vector2(i, i))
print(coordinates.get_capacity())
coordinates.trim_excess()
```

**C#**

There is no C# API for this. C# marshals a packed array to a `T[]` (`byte[]`, `int[]`, `Vector2[]`, ...), and the read-only [`PackedArray<T>`](Packed-Array-Views) view carries no capacity.

**C++ (GDExtension)**

Not run. Needs godot-cpp bindings generated from this build's `extension_api.json` (`--dump-extension-api`); stock godot-cpp has no `reserve()` / `trim_excess()` on packed arrays.
```cpp
PackedVector2Array coordinates;
coordinates.reserve(1000);
for (int i = 0; i < 1000; i++) {
	coordinates.append(Vector2(i, i));
}
UtilityFunctions::print(Variant(coordinates).call("get_capacity"));
coordinates.trim_excess();
```

### Limits

- `reserve()` refuses a value above `2147483647`. This is the same limit as for `Array`.
- It also refuses a negative value.
- A refused call leaves the array unchanged.

### Automatic shrinking

- Appending past the capacity grows it by 1.5 times.
- Removing elements can give a reserved capacity back: when fewer than a quarter of it is used, the array shrinks automatically.
- Reserve again after a large removal if you fill the array once more.

### Shared arrays in GDScript

`var other := source` does not copy a packed array in GDScript. Both variables share one array, so a capacity reserved through one is visible through the other. Use `duplicate()` when the copy needs its own capacity.

```gdscript
var source := PackedInt32Array([1, 2])
source.reserve(10)
var other := source.duplicate()
other.reserve(64)
print(source.get_capacity()) # 10
print(other.get_capacity()) # 64
```

In C++, `trim_excess()` on an array that shares its memory with a copy makes its own copy first, so the other one keeps its memory.

### Memory

- Reserved memory = `capacity * sizeof(element)`, for example 8 bytes per element in a `PackedInt64Array`.
- Capacity is not part of `==`, hashing or serialization.
- A packed array appends faster than an `Array`, so `reserve()` saves less time. See [Measurements](#measurements).

![Editor Output panel with array capacities: 100000 after with_capacity, 138254 after plain append, 8 for a copy of 5 items, packed array reserve and trim, shared-array values 10 and 64](images/Array-Capacity/capacity-values.png)

## Errors

- `Array.with_capacity()` and `Array.with_capacity_typed()` print an error and return an empty array without reserved memory for a negative capacity or one above `2147483647`.
- Packed arrays: `reserve()` refuses a negative value and a value above `2147483647`.
- A number is not converted to an `Array`: `5 as Array`, `convert(5, TYPE_ARRAY)`, `GD.Convert(5, Variant.Type.Array)` and assigning `5` to an `Array` property through `set()` stay errors, as before.

## Further

### Reference

- Godot's [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) class page. This fork adds `get_capacity()`, `reserve()`, `trim_excess()`, `copy_of()`, `with_capacity()` and `with_capacity_typed()` to it. There is no own class page.
- Godot's packed array class pages, for example [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html). This fork adds `get_capacity()`, `reserve()` and `trim_excess()` to all ten. There are no own class pages.
- Issues [#661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/661) (`Array`) and [#662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/662) (packed arrays), concept [#644](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/644).
- Engine files: `core/variant/array.cpp`, `core/templates/cowdata.h`, `modules/mono/glue/GodotSharp/GodotSharp/Core/Array.cs`. Packed arrays: `core/variant/variant_call.cpp`, `core/variant/variant_setget.h`, unit test `tests/core/variant/test_packed_array_capacity.cpp`. Test project: folder `minimal-test-projects/array-capacity`.

### Platforms

All platforms. On the web the memory is small: reserve only what you need, and call `trim_excess()` after filling a final array.

### Measurements

Expected values first, then the measured values next to them. The benchmark runs in the test project `minimal-test-projects/array-capacity`.

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: Windows editor (`target=editor`) with Mono, headless. Median of 30 runs after 5 warm-up runs, N = 100,000 `int` appends.

| Case | Expected | Measured |
|---|---|---|
| GDScript Array plain append 100k (baseline) | ~27 reallocations | 7491 µs, capacity 138254 |
| GDScript Array reserve first | fewer allocations, lower time; gain capped by per-append Variant work | 7044 µs (-6 %), capacity 100000 |
| GDScript Array[int] plain append (typed baseline) | same allocations as untyped plain append | 7485 µs, capacity 138254 |
| Array[int] `with_capacity_typed()` | typed baseline minus reallocation | 7280 µs (-3 %), capacity 100000 |
| C# Array plain | reallocations as GDScript plain | 4580 µs, capacity 138254 |
| C# Array Capacity first | fewer allocations than plain | 4123 µs (-10 %), capacity 100000 |
| C# Array&lt;int&gt; plain | reallocations as GDScript Array[int] plain | 2498 µs, capacity 138254 |
| C# Array&lt;int&gt; Capacity first | fewer allocations than plain; upper bound of the gain | 2052 µs (-18 %), capacity 100000 |
| resize(100000) + index writes | upper bound, one allocation | GDScript 5936 µs, C# 3038 µs |
| trim_excess after 100k | one reallocation | 5 µs (GDScript) |
| GDScript `PackedInt64Array` plain append (packed baseline) | growth in steps, capacity above 100000 | 5816 µs, capacity 138254 |
| GDScript `PackedInt64Array` `reserve(100000)` first | not slower, capacity exactly 100000 | 5684 µs (-2 %), capacity 100000 |
| GDScript `PackedInt64Array` `trim_excess()` after 100k | capacity equals size, one reallocation | 2 µs, capacity 100000 |

Checks of the packed array part ([#662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/662)), same machine and build:

| Check | Expected | Measured |
|---|---|---|
| Engine unit tests, full `--test` | 0 failed | 2909 cases, 2909 passed, 0 failed, 5 skipped |
| Engine unit tests, filter `*PackedArray*` | 0 failed | 4 cases, 456 assertions, 0 failed |
| Test project `array-capacity`: example and test, GDScript and C# | all PASSED | all PASSED |

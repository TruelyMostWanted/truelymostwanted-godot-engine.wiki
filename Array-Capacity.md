# Array capacity

Reserve the memory of an `Array` before you fill it, so that appends do not reallocate again and again. Trim the memory again when the array is final.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Reserve before filling](#reserve-before-filling)<br>
3\. [Trim after filling](#trim-after-filling)<br>
4\. [Typed arrays](#typed-arrays)<br>
5\. [Copy with room to grow](#copy-with-room-to-grow)<br>
6\. [Errors](#errors)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Reference](#reference)<br>
&emsp;7.2\. [Platforms](#platforms)<br>
&emsp;7.3\. [Measurements](#measurements)
<!-- /toc -->

## How it works

- `capacity` is the number of elements the array can hold without a new allocation. `size()` is the number of elements in use.
- Godot grows the capacity by about 1.5x when an append does not fit. `reserve()` jumps there in one step.
- Removing elements shrinks the capacity automatically when fewer than 1/4 of it is used. A reserved capacity can be given back this way.
- Capacity is not part of `==`, hashing or serialization. `duplicate()` keeps it.
- Reserved memory = `capacity * sizeof(Variant)`, 24 bytes per element on 64-bit.

## Reserve before filling

**GDScript**
```gdscript
var scores := Array([], TYPE_INT, &"", null, 1000)
scores.reserve(100000)
for i in 100000:
	scores.append(i)
print(scores.capacity)
```

**C#**
```csharp
var scores = new Godot.Collections.Array(100000);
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
UtilityFunctions::print(scores.get("capacity"));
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

The typed constructor takes the capacity as last argument. A typed array created this way starts with the reserved capacity.

**GDScript**
```gdscript
var values: Array[int] = Array([], TYPE_INT, &"", null, 1000)
```

**C#**
```csharp
var values = new Godot.Collections.Array<int>(1000);
```

**C++ (GDExtension)**
```cpp
Array values;
values.reserve(1000);
```

Setting `capacity` writes the reserved size exactly. Setting it below `size()` or to a negative value is an error, and the array stays unchanged. In C#, `Capacity` throws `ArgumentOutOfRangeException` below `Count` and `InvalidOperationException` on a read-only array.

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

## Errors

- `Array(capacity)` fails for a negative capacity, a capacity above `2147483647` and a `bool` (a compile error in GDScript when the type is known).
- A number is not converted to an `Array`: `5 as Array`, `convert(5, TYPE_ARRAY)`, `GD.Convert(5, Variant.Type.Array)` and assigning `5` to an `Array` property through `set()` stay errors, as before.

## Further

### Reference

- Godot's [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) class page. This fork adds `capacity`, `reserve()`, `trim_excess()` and `copy_of()` to it. There is no own class page.
- Issue [#661](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/661), concept [#644](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/644).
- Engine files: `core/variant/array.cpp`, `core/templates/cowdata.h`, `modules/mono/glue/GodotSharp/GodotSharp/Core/Array.cs`. Test project: folder `godot-project/array-capacity`.

### Platforms

All platforms. On the web the memory is small: reserve only what you need, and call `trim_excess()` after filling a final array. Packed arrays do not have this API yet; it follows in [#662](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/662).

### Measurements

Expected values first, then the measured values next to them. The benchmark runs in the test project `godot-project/array-capacity`.

Machine: AMD Ryzen 9 9900X, 62 GB RAM, Windows 11. Build: Windows editor (`target=editor`) with Mono, headless. Median of 30 runs after 5 warm-up runs, N = 100,000 `int` appends.

| Case | Expected | Measured |
|---|---|---|
| GDScript Array plain append 100k (baseline) | ~27 reallocations | 7491 µs, capacity 138254 |
| GDScript Array reserve first | fewer allocations, lower time; gain capped by per-append Variant work | 7044 µs (-6 %), capacity 100000 |
| GDScript Array[int] plain append (typed baseline) | same allocations as untyped plain append | 7485 µs, capacity 138254 |
| Array[int] 5-arg constructor with capacity | typed baseline minus reallocation | 7280 µs (-3 %), capacity 100000 |
| C# Array plain | reallocations as GDScript plain | 4580 µs, capacity 138254 |
| C# Array Capacity first | fewer allocations than plain | 4123 µs (-10 %), capacity 100000 |
| C# Array&lt;int&gt; plain | reallocations as GDScript Array[int] plain | 2498 µs, capacity 138254 |
| C# Array&lt;int&gt; Capacity first | fewer allocations than plain; upper bound of the gain | 2052 µs (-18 %), capacity 100000 |
| resize(100000) + index writes | upper bound, one allocation | GDScript 5936 µs, C# 3038 µs |
| trim_excess after 100k | one reallocation | 5 µs (GDScript) |

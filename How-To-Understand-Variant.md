# What is a Variant, and how do you extend it?

`Variant` is the one value type that carries every value through the engine. This page explains what it is, how it works inside, and why you almost never add to it.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [What it is](#what-it-is)<br>
3\. [How it works inside](#how-it-works-inside)<br>
4\. [The types](#the-types)<br>
5\. [Converting and calling](#converting-and-calling)<br>
6\. [Performance](#performance)<br>
7\. [How to extend it (and when not to)](#how-to-extend-it-and-when-not-to)<br>
8\. [Watch out](#watch-out)<br>
9\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
10\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. A `Variant` is a box: a type tag plus room for one value.
2. Small values sit inside the box, big ones live on the heap.
3. The binding layer turns every bound method argument into a `Variant` and back.
4. Use it at the API boundary, never in the hot path.
5. To "extend" it, add a new class (carried as `OBJECT`), not a new type.
6. A brand-new `Variant::Type` touches about 80 files. In this fork: don't.

## What it is
- C++ is strictly typed. GDScript, the Inspector, signals and save files are not. `Variant` is the bridge.
- Think of a **parcel with a label**: the label says "INT" or "Vector3", the parcel holds the value. Anyone can pass it on without opening it.
- Every value between C++, GDScript, C#, GDExtension, the Inspector, signals, `call()`, `.tres` and the network goes through it.
- The label is `Variant::Type` in [`core/variant/variant.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/variant.h):

<!-- embed: core/variant/variant.h#L97-L146 -->
```cpp
enum Type {
    NIL,

    // atomic types
    BOOL,
    INT,
    FLOAT,
    STRING,

    // math types
    VECTOR2,
    VECTOR2I,
    RECT2,
    RECT2I,
    VECTOR3,
    VECTOR3I,
    TRANSFORM2D,
    VECTOR4,
    VECTOR4I,
    PLANE,
    QUATERNION,
    AABB,
    BASIS,
    TRANSFORM3D,
    PROJECTION,

    // misc types
    COLOR,
    STRING_NAME,
    NODE_PATH,
    RID,
    OBJECT,
    CALLABLE,
    SIGNAL,
    DICTIONARY,
    ARRAY,

    // typed arrays
    PACKED_BYTE_ARRAY,
    PACKED_INT32_ARRAY,
    PACKED_INT64_ARRAY,
    PACKED_FLOAT32_ARRAY,
    PACKED_FLOAT64_ARRAY,
    PACKED_STRING_ARRAY,
    PACKED_VECTOR2_ARRAY,
    PACKED_VECTOR3_ARRAY,
    PACKED_COLOR_ARRAY,
    PACKED_VECTOR4_ARRAY,

    VARIANT_MAX
```
<sub>[`core/variant/variant.h`, lines 97–146](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant.h#L97-L146)</sub>
<!-- /embed -->

## How it works inside
- A `Variant` is the tag `type` plus a union `_data`. Size: 24 bytes with `float` builds, 40 with `double`.
- **Inline** in `_mem`: `bool`, `int`, `float`, vectors, `Rect2`, `Color`, `Plane`, `Quaternion`, `String`, `StringName`, `Array`, `Dictionary` (the last four are one pointer each).
- **Heap** (from a pool): `Transform2D`, `AABB`, `Basis`, `Transform3D`, `Projection`.
- **Packed arrays:** a refcounted `PackedArrayRef` around a `Vector<T>`.
- **Object:** an `ObjData` = `ObjectID` + raw pointer. The ID tells if the object was freed; `RefCounted` objects get a reference.

<!-- embed: core/variant/variant.h#L163-L166 -->
```cpp
// Variant takes 24 bytes when real_t is float, and 40 bytes if double.
// It only allocates extra memory for AABB/Transform2D (24, 48 if double),
// Basis/Transform3D (48, 96 if double), Projection (64, 128 if double),
// and PackedArray/Array/Dictionary (platform-dependent).
```
<sub>[`core/variant/variant.h`, lines 163–166](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant.h#L163-L166)</sub>
<!-- /embed -->

<!-- embed: core/variant/variant.h#L255-L267 -->
```cpp
union {
    bool _bool;
    int64_t _int;
    double _float;
    Transform2D *_transform2d;
    ::AABB *_aabb;
    Basis *_basis;
    Transform3D *_transform3d;
    Projection *_projection;
    PackedArrayRefBase *packed_array;
    void *_ptr; //generic pointer
    uint8_t _mem[sizeof(ObjData) > (sizeof(real_t) * 4) ? sizeof(ObjData) : (sizeof(real_t) * 4)]{ 0 };
} _data alignas(8);
```
<sub>[`core/variant/variant.h`, lines 255–267](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant.h#L255-L267)</sub>
<!-- /embed -->

What a copy costs:
- Inline types: a few bytes copied. Cheap.
- `String`, packed arrays: **copy-on-write**. The copy shares the buffer until one side writes.
- `Array`, `Dictionary`: **shared by reference**. A copy points to the same data; use `duplicate()` for a real copy.
- Heap math types: one pool allocation per copy.

## The types
| Group | Types | Use for |
|---|---|---|
| Atomic | `NIL`, `BOOL`, `INT` (64-bit), `FLOAT` (64-bit), `STRING` | plain values, text shown to people |
| Math | `Vector2/3/4(i)`, `Rect2(i)`, `Transform2D/3D`, `Plane`, `Quaternion`, `AABB`, `Basis`, `Projection`, `Color` | positions, sizes, colors |
| Engine | `STRING_NAME`, `NODE_PATH`, `RID`, `OBJECT`, `CALLABLE`, `SIGNAL` | identifiers, paths, server handles, references, callbacks |
| Containers | `ARRAY`, `DICTIONARY` (also typed: `TypedArray<T>`, `TypedDictionary<K, V>`) | mixed or small collections in the API |
| Packed arrays | `PACKED_BYTE_ARRAY` … `PACKED_VECTOR4_ARRAY` | bulk data: one flat buffer, no `Variant` per element |

Which one?
- **Identifiers and class names:** `StringName`. Compared by pointer, not by text.
- **Many numbers or vectors:** a packed array, not `Array`.
- **Lists in the API:** typed (`TypedArray<Noise>`), not a bare `Array`.
- **Parameters:** the real engine type (`Noise`, `AudioStream`), `Variant` only with a documented reason. See "Typed parameters" in [`truely/CONVENTIONS.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/CONVENTIONS.md), 1.2a.

## Converting and calling
**Converting.** `Variant` has `operator T()` for every builtin type (`int64_t v = my_variant;`). Ask first whether a conversion is allowed:

<!-- embed: core/variant/variant.h#L391-L392 -->
```cpp
static bool can_convert(Type p_type_from, Type p_type_to);
static bool can_convert_strict(Type p_type_from, Type p_type_to);
```
<sub>[`core/variant/variant.h`, lines 391–392](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant.h#L391-L392)</sub>
<!-- /embed -->

**Binding.** When GDScript calls a bound method, the arguments arrive as `const Variant **`. [`core/variant/binder_common.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/binder_common.h) casts each one to the C++ parameter type with `VariantCaster` (checked in debug builds):

<!-- embed: core/variant/binder_common.h#L54-L63 -->
```cpp
void call_with_variant_args_helper(T *p_instance, void (T::*p_method)(P...), const Variant **p_args, Callable::CallError &r_error, IndexSequence<Is...>) {
    r_error.error = Callable::CallError::CALL_OK;

#ifdef DEBUG_ENABLED
    (p_instance->*p_method)(VariantCasterAndValidate<P>::cast(p_args, Is, r_error)...);
#else
    (p_instance->*p_method)(VariantCaster<P>::cast(*p_args[Is])...);
#endif // DEBUG_ENABLED
    (void)(p_args); //avoid warning
}
```
<sub>[`core/variant/binder_common.h`, lines 54–63](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/binder_common.h#L54-L63)</sub>
<!-- /embed -->

**Your enums.** An enum is only an `int` to `Variant`. One line after the class tells the binder its name, so GDScript and C# see a typed enum:

<!-- embed: scene/resources/cutscene.h#L87 -->
```cpp
VARIANT_ENUM_CAST(Cutscene::Source);
```
<sub>[`scene/resources/cutscene.h`, line 87](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.h#L87)</sub>
<!-- /embed -->

- Flags you combine with `|` use `VARIANT_BITFIELD_CAST` and `BIND_BITFIELD_FLAG`. Both macros live in [`core/variant/type_info.h`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/type_info.h).

**Calling methods.** `Variant::call()` / `callp()` call a method by name, on an object or on a builtin (`"to_upper"` on a `String`):

<!-- embed: core/variant/variant.h#L653-L656 -->
```cpp
void callp(const StringName &p_method, const Variant **p_args, int p_argcount, Variant &r_ret, Callable::CallError &r_error);

template <typename... VarArgs>
Variant call(const StringName &p_method, VarArgs... p_args) {
```
<sub>[`core/variant/variant.h`, lines 653–656](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant.h#L653-L656)</sub>
<!-- /embed -->

**Operators** (`+`, `==`, `in`, …) are a table in [`core/variant/variant_op.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/variant_op.cpp), one entry per type pair:

<!-- embed: core/variant/variant_op.cpp#L223 -->
```cpp
register_op<OperatorEvaluatorAdd<Vector2, Vector2, Vector2>>(Variant::OP_ADD, Variant::VECTOR2, Variant::VECTOR2);
```
<sub>[`core/variant/variant_op.cpp`, line 223](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant_op.cpp#L223)</sub>
<!-- /embed -->

**Global functions** (`sin`, `lerpf`, `clampi`, …) are registered in [`core/variant/variant_utility.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/variant_utility.cpp):

<!-- embed: core/variant/variant_utility.cpp#L1633 -->
```cpp
FUNCBINDR(sin, sarray("angle_rad"), Variant::UTILITY_FUNC_TYPE_MATH);
```
<sub>[`core/variant/variant_utility.cpp`, line 1633](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant_utility.cpp#L1633)</sub>
<!-- /embed -->

## Performance
- Every hop through `Variant` costs: type check, conversion, maybe an allocation.
- Fine at the API boundary (a call per click, per load). Slow per frame for thousands of items.
- Rule of this fork, [`truely/ARCHITECTURE.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/ARCHITECTURE.md) 4.1 and 4.2:

<!-- embed: truely/ARCHITECTURE.md#L384-L386 -->
```markdown
- Code that runs every frame uses `LocalVector`, packed arrays and `HashMap` with `StringName` keys.
- It uses no `Dictionary`, no `Variant`, no `String` comparison and no allocation per frame.
- `Variant` and `Dictionary` belong at the API boundary.
```
<sub>[`truely/ARCHITECTURE.md`, lines 384–386](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/ARCHITECTURE.md#L384-L386)</sub>
<!-- /embed -->

## How to extend it (and when not to)
Four levels. Take the lowest one that solves your problem.

**Level 1: a new class (almost always the answer).** Any `Object`, `RefCounted` or `Resource` subclass is carried as `Variant::OBJECT`. It works in GDScript, C#, the Inspector, signals and `.tres` with no change to `Variant`. Recipe: [How to choose a class kind](How-To-Nodes-And-Resources).

**Level 2: your enum or bitfield.** `VARIANT_ENUM_CAST` in the header, `BIND_ENUM_CONSTANT` in `_bind_methods()`:

<!-- embed: scene/resources/cutscene.cpp#L220-L224 -->
```cpp
BIND_ENUM_CONSTANT(SOURCE_NONE);
BIND_ENUM_CONSTANT(SOURCE_ANIMATION);
BIND_ENUM_CONSTANT(SOURCE_SCENE);
BIND_ENUM_CONSTANT(SOURCE_VIDEO);
BIND_ENUM_CONSTANT(SOURCE_MAX);
```
<sub>[`scene/resources/cutscene.cpp`, lines 220–224](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/scene/resources/cutscene.cpp#L220-L224)</sub>
<!-- /embed -->

**Level 3: a new method on a builtin type** (`String`, `Array`, `Vector3`, …).
- Add the C++ method to the type (for example `core/string/ustring.h`).
- Register it in [`core/variant/variant_call.cpp`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/core/variant/variant_call.cpp), in the matching `_register_variant_builtin_methods_*()` function:

<!-- embed: core/variant/variant_call.cpp#L2640-L2644 -->
```cpp
bind_method(Array, size, sarray(), varray());
bind_method(Array, is_empty, sarray(), varray());
bind_method(Array, clear, sarray(), varray());
bind_method(Array, hash, sarray(), varray());
bind_method(Array, assign, sarray("array"), varray());
```
<sub>[`core/variant/variant_call.cpp`, lines 2640–2644](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant_call.cpp#L2640-L2644)</sub>
<!-- /embed -->

- `String` methods use `bind_string_method`, which also binds them on `StringName`:

<!-- embed: core/variant/variant_call.cpp#L1929-L1931 -->
```cpp
#define bind_string_method(m_method, m_arg_names, m_default_args) \
    bind_method(String, m_method, m_arg_names, m_default_args); \
    bind_convert_method(StringName, String, m_method, m_arg_names, m_default_args);
```
<sub>[`core/variant/variant_call.cpp`, lines 1929–1931](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/core/variant/variant_call.cpp#L1929-L1931)</sub>
<!-- /embed -->

- Document it in `doc/classes/<Type>.xml` (`--doctool`).
- **C# does not get it for free.** Builtin types are hand-written in [`modules/mono/glue/GodotSharp/GodotSharp/Core/`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/tree/truely-godot-engine/modules/mono/glue/GodotSharp/GodotSharp/Core) (`Vector3.cs`, `StringExtensions.cs`, …). You write the C# version by hand:

<!-- embed: modules/mono/glue/GodotSharp/GodotSharp/Core/StringExtensions.cs#L315 -->
```csharp
public static string Capitalize(this string instance)
```
<sub>[`modules/mono/glue/GodotSharp/GodotSharp/Core/StringExtensions.cs`, line 315](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/modules/mono/glue/GodotSharp/GodotSharp/Core/StringExtensions.cs#L315)</sub>
<!-- /embed -->

- Every such method is a diff in a hot upstream file. Ask first: would a static helper on a class do?

**Level 4: a brand-new `Variant::Type`.** Look at how Godot added `PACKED_VECTOR4_ARRAY` (upstream commit `f9b488508c`, "Add PackedVector4Array Variant type"): **79 files, ~1000 lines.** It touched:
- Core `Variant`: `variant.h` (enum), `variant.cpp`, `variant_internal.h`, `variant_op.cpp`, `variant_call.cpp`, `variant_setget.cpp`, `variant_construct.*`, `variant_destruct.*`, `variant_utility.cpp`, `type_info.h`, `method_ptrcall.h`, `typed_array.h`.
- Saving and network: `variant_parser.cpp` (text `.tres`), `marshalls.cpp` (binary/network), `resource_format_binary.cpp`, `resource_format_text.cpp`.
- GDExtension: `gdextension_interface.*`, `extension_api_dump.cpp`.
- GDScript: analyzer, parser, byte codegen, VM, disassembler, tests.
- C#: source generators, `bindings_generator.cpp`, `Variant.cs`, `Marshaling.cs`, `VariantUtils.cs`, `runtime_interop.cpp`.
- Editor and docs: `editor_properties.cpp`, `editor_help.cpp`, icon, `@GlobalScope.xml`, the new class XML, `make_rst.py`.

Why not in this fork:
- It changes the binary formats and the GDExtension API. **`.res` files and network packets with the new type can't be read by stock Godot, and GDExtensions built for Godot don't know the type.**
- Every upstream sync conflicts in the busiest files of the engine.
- So: **don't**, unless a [Concept issue](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=concept.yml) has discussed and accepted it.

Show the commit yourself (needs `upstream` fetched):

```bash
git show --stat f9b488508c
```

## Watch out
- *Enum shows as plain `int` in GDScript/C#* → `VARIANT_ENUM_CAST` missing.
- *Change to an `Array` shows up in another place* → arrays are shared; call `duplicate()`.
- *Freed object still in a `Variant`* → it holds an `ObjectID`; check with `is_instance_valid()`.
- *Slow per-frame code* → `Variant`/`Dictionary` in a loop; switch to `LocalVector`, packed arrays, `HashMap<StringName, …>`.
- *New builtin method missing in C#* → hand-written C# side not added.

## From GDScript, C# or GDExtension?
- **GDScript:** every untyped `var` is a `Variant`. `typeof()` returns the `Variant::Type` as `TYPE_*`.
- **C#:** the `Godot.Variant` struct. Generic APIs take `[MustBeVariant] T`; convert with `Variant.From()` and `As<T>()`.
- **C++ (GDExtension):** godot-cpp has its own `Variant` class with the same types; it talks to the engine through `variant_*` functions of the GDExtension interface.

```gdscript
var value = 42
print(typeof(value) == TYPE_INT)
```

```csharp
Variant value = Variant.From(42);
int number = value.As<int>();
GD.Print(value.VariantType == Variant.Type.Int);
```

```cpp
Variant value = 42;
int64_t number = value;
bool is_int = value.get_type() == Variant::INT;
```

## Checklist
- [ ] New data is a class (carried as `OBJECT`), not a new `Variant::Type`.
- [ ] Parameters typed (`Noise`, `TypedArray<T>`, `StringName`), `Variant` only with a documented reason.
- [ ] Every bound enum has `VARIANT_ENUM_CAST` (or `VARIANT_BITFIELD_CAST`).
- [ ] No `Variant`/`Dictionary` in per-frame code.
- [ ] New builtin method: registered, XML documented, C# written by hand.
- [ ] New `Variant::Type`: only with an accepted Concept issue.

See also: [How to choose a class kind](How-To-Nodes-And-Resources), [How to change and deprecate API](How-To-Change-And-Deprecate-API), [How to sync with Godot](How-To-Sync-With-Godot).

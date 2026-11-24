# SeedServer

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Holds one global seed and derives named random streams and noise generators from it.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [seed_changed(global_seed: `int`)](#seed_changedglobal_seed-int)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [global_seed](#global_seed)<br>
&emsp;6.2\. [seed_global_functions](#seed_global_functions)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [clear](#clear)<br>
&emsp;7.2\. [get_derived_seed](#get_derived_seed)<br>
&emsp;7.3\. [get_noise](#get_noise)<br>
&emsp;7.4\. [get_noise_names](#get_noise_names)<br>
&emsp;7.5\. [get_rng](#get_rng)<br>
&emsp;7.6\. [get_rng_names](#get_rng_names)<br>
&emsp;7.7\. [get_seed_from_text](#get_seed_from_text)<br>
&emsp;7.8\. [get_state](#get_state)<br>
&emsp;7.9\. [has_noise](#has_noise)<br>
&emsp;7.10\. [has_rng](#has_rng)<br>
&emsp;7.11\. [randomize_seed](#randomize_seed)<br>
&emsp;7.12\. [register_noise](#register_noise)<br>
&emsp;7.13\. [remove_rng](#remove_rng)<br>
&emsp;7.14\. [set_seed_from_text](#set_seed_from_text)<br>
&emsp;7.15\. [set_state](#set_state)<br>
&emsp;7.16\. [unregister_noise](#unregister_noise)
<!-- /toc -->

## Description

`SeedServer` holds one `global_seed`. Named random streams ([RandomNumberGenerator](https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html)) and noise generators (such as [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html)) derive their own seeds from it, so each system of a game draws from its own stream and does not change the numbers of another system. The same global seed gives the same numbers on every platform, in GDScript, C# and GDExtension.

The seed of a stream is derived from `global_seed` and the stream's name with fixed hashes: FNV-1a 64 over the UTF-8 bytes of the name, mixed with SplitMix64. Unlike `String.hash()`, these values do not change between engine versions.

The singleton is `SeedServer` in GDScript, the static class `SeedServer` in C# (instance type `SeedServerInstance`) and `SeedServer::get_singleton()` in GDExtension.

**GDScript**
```gdscript
SeedServer.set_seed_from_text("Daily-2026-11-23")
var loot := SeedServer.get_rng("loot")
print(loot.randi_range(1, 6)) # Always the same number for this text.

var state := SeedServer.get_state() # Store with the save game.
SeedServer.set_state(state)         # Continue exactly where the run was.
```

**C#**
```csharp
SeedServer.SetSeedFromText("Daily-2026-11-23");
RandomNumberGenerator loot = SeedServer.GetRng("loot");
GD.Print(loot.RandiRange(1, 6)); // Always the same number for this text.

Godot.Collections.Dictionary state = SeedServer.GetState(); // Store with the save game.
SeedServer.SetState(state);                                 // Continue exactly where the run was.
```

**C++ (GDExtension)**
```cpp
SeedServer *seeds = SeedServer::get_singleton();
seeds->set_seed_from_text("Daily-2026-11-23");
Ref<RandomNumberGenerator> loot = seeds->get_rng("loot");
UtilityFunctions::print(loot->randi_range(1, 6));

Dictionary state = seeds->get_state();
seeds->set_state(state);
```

The methods of `SeedServer` are thread-safe. A single `RandomNumberGenerator` is not: use each stream from one thread only, or give each thread its own stream.

## Tutorials

- [Guide: Seeds](Seeds)

## Properties

| Type | Name | Default |
|---|---|---|
| `int` | [global_seed](#global_seed) | `0` |
| `bool` | [seed_global_functions](#seed_global_functions) | `false` |

## Methods

| Return | Signature |
|---|---|
| `void` | [clear](#clear)() |
| `int` | [get_derived_seed](#get_derived_seed)(name: `String`) const |
| `Resource` | [get_noise](#get_noise)(name: `String`) |
| `PackedStringArray` | [get_noise_names](#get_noise_names)() const |
| `RandomNumberGenerator` | [get_rng](#get_rng)(name: `String`) |
| `PackedStringArray` | [get_rng_names](#get_rng_names)() const |
| `int` | [get_seed_from_text](#get_seed_from_text)(text: `String`) const |
| `Dictionary` | [get_state](#get_state)() const |
| `bool` | [has_noise](#has_noise)(name: `String`) const |
| `bool` | [has_rng](#has_rng)(name: `String`) const |
| `int` | [randomize_seed](#randomize_seed)() |
| `void` | [register_noise](#register_noise)(name: `String`, noise: `Resource`) |
| `void` | [remove_rng](#remove_rng)(name: `String`) |
| `int` | [set_seed_from_text](#set_seed_from_text)(text: `String`) |
| `void` | [set_state](#set_state)(state: `Dictionary`) |
| `void` | [unregister_noise](#unregister_noise)(name: `String`) |

## Signals

### seed_changed(global_seed: `int`)

Emitted when `global_seed` is set, also by `set_seed_from_text()`, `randomize_seed()` and `set_state()`. Always emitted on the main thread.

## Property Descriptions

### global_seed
`int` **global_seed** = `0`

The seed all streams and noise generators derive from. Setting it reseeds every stream and noise generator, so they start from the beginning, and emits `seed_changed`. It starts at `0`; call `randomize_seed()` for a random run.

### seed_global_functions
`bool` **seed_global_functions** = `false`

If `true`, the global random functions (`randi()`, `randf()` and others; C#: `GD.Randi()`, `GD.Randf()`) are seeded with `global_seed` whenever it changes.

## Method Descriptions

### clear
`void` **clear**()

Removes all random streams and noise generators. `global_seed` is kept.

### get_derived_seed
`int` **get_derived_seed**(name: `String`) const

Returns the seed that a stream called `name` gets from the current `global_seed`. A noise generator gets the upper 32 bits of this value (`get_derived_seed(name) >> 32`).

### get_noise
`Resource` **get_noise**(name: `String`)

Returns the noise generator called `name`. On first use a new `FastNoiseLite` is created and gets the seed derived from `global_seed` and `name`. Returns `null` if the engine was built without the noise module. Only the seed is managed; type, frequency and fractal settings are set by the caller. In C# cast the result: `SeedServer.GetNoise("terrain") as FastNoiseLite`.

### get_noise_names
`PackedStringArray` **get_noise_names**() const

Returns the names of all noise generators, sorted.

### get_rng
`RandomNumberGenerator` **get_rng**(name: `String`)

Returns the random stream called `name`. On first use it is created with the seed derived from `global_seed` and `name`; later calls return the same object.

### get_rng_names
`PackedStringArray` **get_rng_names**() const

Returns the names of all random streams, sorted.

### get_seed_from_text
`int` **get_seed_from_text**(text: `String`) const

Returns the seed for `text` without setting it. The value is the same on every platform and in every engine version.

### get_state
`Dictionary` **get_state**() const

Returns the global seed and the state of every random stream as a `Dictionary` with the keys `"global_seed"` (`int`) and `"streams"` (a `Dictionary` of stream name to `RandomNumberGenerator.state`). Store it in a save game and pass it to `set_state()` to continue a run.

### has_noise
`bool` **has_noise**(name: `String`) const

Returns `true` if a noise generator called `name` exists.

### has_rng
`bool` **has_rng**(name: `String`) const

Returns `true` if a random stream called `name` exists.

### randomize_seed
`int` **randomize_seed**()

Sets `global_seed` to a random value based on the time and returns it. Store the returned value to reproduce the run.

### register_noise
`void` **register_noise**(name: `String`, noise: `Resource`)

Registers `noise` under `name` and sets its seed from `global_seed` and `name`. `noise` can be any `Resource` with an integer property `seed`, for example `FastNoiseLite` or a noise class from a GDExtension. Replaces a noise generator with the same name.

**Note:** The parameter is typed `Resource`, not `Noise`: `Noise` belongs to the optional noise module, which the core cannot depend on, and noise classes from a GDExtension do not have to inherit `Noise`.

### remove_rng
`void` **remove_rng**(name: `String`)

Removes the random stream called `name`. A later `get_rng()` with this name creates a new stream that starts from the beginning.

### set_seed_from_text
`int` **set_seed_from_text**(text: `String`)

Sets `global_seed` to `get_seed_from_text(text)` and returns it. For example, `"Daily-2026-11-23"` gives every player the same daily challenge.

### set_state
`void` **set_state**(state: `Dictionary`)

Restores a state from `get_state()`: sets `global_seed`, reseeds all streams and noise generators, then restores the state of every stream in `state`. Streams that do not exist yet are created. Emits `seed_changed`.

### unregister_noise
`void` **unregister_noise**(name: `String`)

Removes the noise generator called `name`.

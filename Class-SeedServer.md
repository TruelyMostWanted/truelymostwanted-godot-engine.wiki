# SeedServer

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/11)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Holds one global seed and derives named random streams and noise generators from it.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [seed_changed(global_seed: `int`)](#seed_changedglobal_seed-int)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [global_seed](#global_seed)<br>
&emsp;5.2\. [seed_global_functions](#seed_global_functions)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [clear](#clear)<br>
&emsp;6.2\. [get_derived_seed](#get_derived_seed)<br>
&emsp;6.3\. [get_noise](#get_noise)<br>
&emsp;6.4\. [get_noise_names](#get_noise_names)<br>
&emsp;6.5\. [get_rng](#get_rng)<br>
&emsp;6.6\. [get_rng_names](#get_rng_names)<br>
&emsp;6.7\. [get_seed_from_text](#get_seed_from_text)<br>
&emsp;6.8\. [get_state](#get_state)<br>
&emsp;6.9\. [has_noise](#has_noise)<br>
&emsp;6.10\. [has_rng](#has_rng)<br>
&emsp;6.11\. [randomize_seed](#randomize_seed)<br>
&emsp;6.12\. [register_noise](#register_noise)<br>
&emsp;6.13\. [remove_rng](#remove_rng)<br>
&emsp;6.14\. [set_seed_from_text](#set_seed_from_text)<br>
&emsp;6.15\. [set_state](#set_state)<br>
&emsp;6.16\. [unregister_noise](#unregister_noise)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)
<!-- /toc -->

## Description

`SeedServer` holds one `global_seed`. Named random streams ([RandomNumberGenerator](https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html)) and noise generators (such as [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html)) derive their own seeds from it, so that each system of a game draws from its own stream and does not change the numbers of another system. The same global seed gives the same numbers on every platform, in GDScript, C# and GDExtension. This is useful for procedural worlds, replays, daily challenges and tests.

The seed of a stream is derived from `global_seed` and the stream's name with fixed hashes (FNV-1a 64 over the UTF-8 bytes of the name, mixed with SplitMix64). Unlike `String.hash()`, these values do not change between engine versions.


**C++ (GDExtension)**
```cpp
SeedServer *seeds = SeedServer::get_singleton();
seeds->set_seed_from_text("Daily-2026-11-23");
Ref<RandomNumberGenerator> loot = seeds->get_rng("loot");
UtilityFunctions::print(loot->randi_range(1, 6));

Dictionary state = seeds->get_state();
seeds->set_state(state);
```

**Note:** The methods of `SeedServer` are thread-safe. A single [RandomNumberGenerator](https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html) is not: use each stream from one thread only, or give each thread its own stream (for example `"worker_%d" % index`).

**Note:** The numbers of a stream depend on the algorithm of [RandomNumberGenerator](https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html) (PCG32). If a future engine version changes that algorithm, the derived seeds stay the same, but the drawn numbers may differ.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `int` | [global_seed](#global_seed) |  |
| 0.1.0 | `bool` | [seed_global_functions](#seed_global_functions) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `void` | [clear](#clear)() |
| 0.1.0 | `int` | [get_derived_seed](#get_derived_seed)(name: `String`) const |
| 0.1.0 | `Resource` | [get_noise](#get_noise)(name: `String`) |
| 0.1.0 | `PackedStringArray` | [get_noise_names](#get_noise_names)() const |
| 0.1.0 | `RandomNumberGenerator` | [get_rng](#get_rng)(name: `String`) |
| 0.1.0 | `PackedStringArray` | [get_rng_names](#get_rng_names)() const |
| 0.1.0 | `int` | [get_seed_from_text](#get_seed_from_text)(text: `String`) const |
| 0.1.0 | `Dictionary` | [get_state](#get_state)() const |
| 0.1.0 | `bool` | [has_noise](#has_noise)(name: `String`) const |
| 0.1.0 | `bool` | [has_rng](#has_rng)(name: `String`) const |
| 0.1.0 | `int` | [randomize_seed](#randomize_seed)() |
| 0.1.0 | `void` | [register_noise](#register_noise)(name: `String`, noise: `Resource`) |
| 0.1.0 | `void` | [remove_rng](#remove_rng)(name: `String`) |
| 0.1.0 | `int` | [set_seed_from_text](#set_seed_from_text)(text: `String`) |
| 0.1.0 | `void` | [set_state](#set_state)(state: `Dictionary`) |
| 0.1.0 | `void` | [unregister_noise](#unregister_noise)(name: `String`) |

## Signals

### seed_changed(global_seed: `int`)

Emitted when `global_seed` is set, also by `set_seed_from_text()`, `randomize_seed()` and `set_state()`. Always emitted on the main thread.

## Property Descriptions

### global_seed
`int` **global_seed**
- `void set_global_seed(value: int)`
- `int get_global_seed()`

The seed all streams and noise generators derive from. Setting it reseeds every stream and noise generator, so they start from the beginning, and emits `seed_changed`. It starts at `0`; call `randomize_seed()` for a random run.

### seed_global_functions
`bool` **seed_global_functions**
- `void set_seed_global_functions(value: bool)`
- `bool is_seed_global_functions()`

If `true`, the global random functions (`randi()`, `randf()` and others) are seeded with `global_seed` whenever it changes.

## Method Descriptions

### clear
`void` **clear**()

Removes all random streams and noise generators. `global_seed` is kept.

### get_derived_seed
`int` **get_derived_seed**(name: `String`) const

Returns the seed that a stream called `name` gets from the current `global_seed`. A noise generator gets the upper 32 bits of this value (`get_derived_seed(name) >> 32`).

### get_noise
`Resource` **get_noise**(name: `String`)

Returns the noise generator called `name`. On first use a new [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html) is created and gets the seed derived from `global_seed` and `name`. Returns `null` if the engine was built without the noise module. The return type is [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) because [Noise](https://docs.godotengine.org/en/stable/classes/class_noise.html) belongs to the optional noise module; cast it to [Noise](https://docs.godotengine.org/en/stable/classes/class_noise.html) or [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html).

**Note:** Only the seed is managed. Other settings of the noise (type, frequency, fractal) are set by the caller.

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

Returns the global seed and the state of every random stream as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the keys `"global_seed"` (`int`) and `"streams"` (a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of stream name to `RandomNumberGenerator.state`). Store it in a save game and pass it to `set_state()` to continue a run.

### has_noise
`bool` **has_noise**(name: `String`) const

Returns `true` if a noise generator called `name` exists.

### has_rng
`bool` **has_rng**(name: `String`) const

Returns `true` if a random stream called `name` exists.

### randomize_seed
`int` **randomize_seed**()

Sets `global_seed` to a random value based on the time and returns it. Use it for a new, unpredictable run; store the returned value to reproduce it.

### register_noise
`void` **register_noise**(name: `String`, noise: `Resource`)

Registers `noise` under `name` and sets its seed from `global_seed` and `name`. `noise` can be any [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) with an integer property `seed`, for example [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html) or a noise class from a GDExtension. Replaces a noise generator with the same name.

**Note:** The parameter is typed [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html), not [Noise](https://docs.godotengine.org/en/stable/classes/class_noise.html): [Noise](https://docs.godotengine.org/en/stable/classes/class_noise.html) belongs to the optional noise module, which the core cannot depend on, and noise classes from a GDExtension do not have to inherit [Noise](https://docs.godotengine.org/en/stable/classes/class_noise.html).

### remove_rng
`void` **remove_rng**(name: `String`)

Removes the random stream called `name`. A later `get_rng()` with this name creates a new stream that starts from the beginning.

### set_seed_from_text
`int` **set_seed_from_text**(text: `String`)

Sets `global_seed` to `get_seed_from_text()` of `text` and returns it. For example, `"Daily-2026-11-23"` gives every player the same daily challenge.

### set_state
`void` **set_state**(state: `Dictionary`)

Restores a state from `get_state()`: sets `global_seed`, reseeds all streams and noise generators, then restores the state of every stream in `state`. Streams that do not exist yet are created. Emits `seed_changed`.

### unregister_noise
`void` **unregister_noise**(name: `String`)

Removes the noise generator called `name`. A later `get_noise()` with this name creates a new [FastNoiseLite](https://docs.godotengine.org/en/stable/classes/class_fastnoiselite.html).

## Example
**GDScript**
```gdscript
SeedServer.set_seed_from_text("Daily-2026-11-23")
var loot = SeedServer.get_rng("loot")
var weather = SeedServer.get_rng("weather")
print(loot.randi_range(1, 6)) # Always the same number for this text.

# Save the state with the save game ...
var state = SeedServer.get_state()
# ... and restore it later: the streams continue exactly where they were.
SeedServer.set_state(state)
```

**C#**
```csharp
SeedServer.SetSeedFromText("Daily-2026-11-23");
RandomNumberGenerator loot = SeedServer.GetRng("loot");
RandomNumberGenerator weather = SeedServer.GetRng("weather");
GD.Print(loot.RandiRange(1, 6)); // Always the same number for this text.

// Save the state with the save game ...
Godot.Collections.Dictionary state = SeedServer.GetState();
// ... and restore it later: the streams continue exactly where they were.
SeedServer.SetState(state);
```
## Guides

- [Guide: Seeds](Seeds)

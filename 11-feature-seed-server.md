# Global seed, named random streams and save/restore

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Setting the global seed](#setting-the-global-seed)<br>
5\. [Using named random streams](#using-named-random-streams)<br>
6\. [Using noise with derived seeds](#using-noise-with-derived-seeds)<br>
7\. [Saving and restoring the state](#saving-and-restoring-the-state)<br>
8\. [Seeding the global functions](#seeding-the-global-functions)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Procedural worlds, replays, daily challenges and tests need "same seed, same result". Godot has single `RandomNumberGenerator` objects and the global `randi()`/`randf()`, but no common seed: every project builds its own seed handling, and as soon as two systems share one generator, one system changes the numbers of the other.

`SeedServer` is a singleton with one global seed. Each system asks for its own named stream (`get_rng("loot")`, `get_rng("weather")`), whose seed is derived from the global seed and the name. Noise generators get derived seeds the same way. The whole state can be saved and restored, so a run continues exactly where it was.

- **One global seed**, from a number, from a text (`"Daily-2026-11-23"`) or random.
- **Named streams**: `RandomNumberGenerator` objects created on first use; different names give different numbers.
- **Noise**: `FastNoiseLite` (or any noise resource with a `seed` property) with derived seeds.
- **Save and restore**: `get_state()` and `set_state()` with a `Dictionary` for the save game.
- **Stable everywhere**: fixed hashes (FNV-1a 64, SplitMix64) and PCG32, no platform-dependent types.

## References

- [Class-SeedServer](Class-SeedServer)
- Issue: [#11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/11)
- Checks: [`11-feature-seed-server/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/11-feature-seed-server) in godot-custom-build-project

## What is not covered

- No new random algorithms: streams are the engine's `RandomNumberGenerator` (PCG32).
- No network sync of seeds. Send `global_seed` (or the `get_state()` dictionary) yourself.
- The noise settings (type, frequency, fractal) are not managed, only the seed.
- The global seed is not stored with the project settings; it belongs to the save game.

## Setting the global seed

The global seed starts at `0`. Set a fixed number, derive it from a text, or pick a random one. Every change reseeds all streams and noise generators and emits `seed_changed`.

**GDScript**
```gdscript
SeedServer.global_seed = 12345
var daily := SeedServer.set_seed_from_text("Daily-2026-11-23") # Same value for every player.
var run_seed := SeedServer.randomize_seed() # Store it to reproduce the run.
SeedServer.seed_changed.connect(func(seed: int): print("New seed: ", seed))
```

**C#**
```csharp
SeedServer.GlobalSeed = 12345;
long daily = SeedServer.SetSeedFromText("Daily-2026-11-23"); // Same value for every player.
long runSeed = SeedServer.RandomizeSeed(); // Store it to reproduce the run.
SeedServer.SeedChanged += seed => GD.Print("New seed: ", seed);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/seed_server.hpp>

SeedServer *seeds = SeedServer::get_singleton();
seeds->set_global_seed(12345);
int64_t daily = seeds->set_seed_from_text("Daily-2026-11-23");
int64_t run_seed = seeds->randomize_seed();
```

`text_to_seed(text)` returns the seed of a text without setting it. `"Daily-2026-11-23"` always gives `1486713988171126959`.

## Using named random streams

`get_rng(name)` returns a `RandomNumberGenerator` that belongs to `name`. It is created on first use and is the same object on later calls. Different names give independent numbers, so adding a draw in the weather code does not change the loot.

**GDScript**
```gdscript
var loot := SeedServer.get_rng("loot")
var weather := SeedServer.get_rng("weather")
var item := loot.randi_range(0, 99)
var rain := weather.randf() < 0.3
print(SeedServer.get_rng_names()) # ["loot", "weather"]
```

**C#**
```csharp
RandomNumberGenerator loot = SeedServer.GetRng("loot");
RandomNumberGenerator weather = SeedServer.GetRng("weather");
int item = loot.RandiRange(0, 99);
bool rain = weather.Randf() < 0.3f;
GD.Print(SeedServer.GetRngNames()); // ["loot", "weather"]
```

**C++ (GDExtension)**
```cpp
Ref<RandomNumberGenerator> loot = SeedServer::get_singleton()->get_rng("loot");
Ref<RandomNumberGenerator> weather = SeedServer::get_singleton()->get_rng("weather");
int64_t item = loot->randi_range(0, 99);
bool rain = weather->randf() < 0.3;
```

With `global_seed = 12345` the stream `"loot"` has the seed `get_derived_seed("loot") == -5897437094724455890`, and its first `randi()` is `1463604985` on every platform.

`remove_rng(name)` removes a stream; `clear()` removes all streams and noise generators.

## Using noise with derived seeds

`get_noise(name)` creates a `FastNoiseLite` on first use. `register_noise(name, noise)` adds your own noise resource; any resource with an integer `seed` property works, also noise classes from a GDExtension. Changing the global seed reseeds them.

**GDScript**
```gdscript
var terrain: FastNoiseLite = SeedServer.get_noise("terrain")
terrain.frequency = 0.02
var caves := FastNoiseLite.new()
caves.noise_type = FastNoiseLite.TYPE_CELLULAR
SeedServer.register_noise("caves", caves)
var height := terrain.get_noise_2d(10, 20)
```

**C#**
```csharp
var terrain = (FastNoiseLite)SeedServer.GetNoise("terrain");
terrain.Frequency = 0.02f;
var caves = new FastNoiseLite { NoiseType = FastNoiseLite.NoiseTypeEnum.Cellular };
SeedServer.RegisterNoise("caves", caves);
float height = terrain.GetNoise2D(10, 20);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/fast_noise_lite.hpp>

Ref<FastNoiseLite> terrain = SeedServer::get_singleton()->get_noise("terrain");
terrain->set_frequency(0.02);
Ref<FastNoiseLite> caves;
caves.instantiate();
SeedServer::get_singleton()->register_noise("caves", caves);
```

Noise seeds are 32-bit: a noise generator gets the upper 32 bits of `get_derived_seed(name)`.

## Saving and restoring the state

`get_state()` returns a `Dictionary` with `global_seed` and the state of every stream. Store it in the save game; `set_state()` sets the seed, reseeds everything and restores each stream, so the next numbers are the same as before saving.

**GDScript**
```gdscript
var save := {"random": SeedServer.get_state()}
# ... later, after loading:
SeedServer.set_state(save["random"])
```

**C#**
```csharp
var save = new Godot.Collections.Dictionary { ["random"] = SeedServer.GetState() };
// ... later, after loading:
SeedServer.SetState(save["random"].AsGodotDictionary());
```

**C++ (GDExtension)**
```cpp
Dictionary save;
save["random"] = SeedServer::get_singleton()->get_state();
// ... later, after loading:
SeedServer::get_singleton()->set_state(save["random"]);
```

The dictionary contains only integers and strings, so it can be written with `JSON`, `ConfigFile` or `var_to_bytes()`. Note that `JSON.stringify()` turns integers into floats; large 64-bit seeds lose precision there. Use `var_to_str()`/`str_to_var()` or `FileAccess.store_var()` for exact values.

## Seeding the global functions

With `seed_global_functions = true`, `randi()`, `randf()` and the other global random functions are seeded with `global_seed` whenever it changes. Prefer named streams: the global functions are shared by all code, including add-ons.

**GDScript**
```gdscript
SeedServer.seed_global_functions = true
SeedServer.global_seed = 4242
print(randi()) # Same value in every run.
```

**C#**
```csharp
SeedServer.SeedGlobalFunctions = true;
SeedServer.GlobalSeed = 4242;
GD.Print(GD.Randi()); // Same value in every run.
```

**C++ (GDExtension)**
```cpp
SeedServer::get_singleton()->set_seed_global_functions(true);
SeedServer::get_singleton()->set_global_seed(4242);
UtilityFunctions::print(UtilityFunctions::randi());
```

## Limitations

| Platform | Streams | Noise | Save/restore | Notes |
|---|---|---|---|---|
| Windows | yes | yes | yes | |
| Linux | yes | yes | yes | |
| macOS | yes | yes | yes | |
| Android | yes | yes | yes | |
| iOS | yes | yes | yes | |
| Web | yes | yes | yes | single-threaded export: `seed_changed` is emitted directly |

- Same numbers on all platforms: the derivation uses only 64-bit integer arithmetic on UTF-8 bytes. `randf()` and other float draws go through the same float code on every platform.
- `SeedServer` methods are thread-safe, a single `RandomNumberGenerator` is not. Use each stream from one thread, or one stream per thread (`"worker_%d" % index`).
- Streams use PCG32 from `RandomNumberGenerator`. The derived seeds are fixed; if a future engine version changed the algorithm, the drawn numbers would change.
- `get_noise()` returns `null` in builds without the noise module (`module_noise_enabled=no`). The server lives in `core/` and finds `FastNoiseLite` by name at runtime.
- `set_state()` restores streams, not noise objects: noise has no inner state besides its seed.
- Noise generators and streams are kept alive by the server until `remove_*()` or `clear()`. Remove noise objects of a GDExtension before that extension is unloaded.

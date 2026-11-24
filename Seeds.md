# Seeds

Procedural worlds, replays, daily challenges and tests need "same seed, same result". `SeedServer` is a singleton with one global seed. Each system asks for its own named stream (`get_rng("loot")`, `get_rng("weather")`), whose seed is derived from the global seed and the name, so one system never changes the numbers of another. Noise generators get derived seeds too, and the whole state can be saved and restored. Fixed hashes (FNV-1a 64, SplitMix64) and PCG32 make the numbers the same on every platform.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
&emsp;2.1\. [Noise](#noise)<br>
&emsp;2.2\. [Save and restore](#save-and-restore)<br>
&emsp;2.3\. [Global functions](#global-functions)<br>
3\. [Platforms](#platforms)<br>
4\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

The global seed starts at `0`. Every change reseeds all streams and noise generators and emits `seed_changed`.

**GDScript**
```gdscript
SeedServer.global_seed = 12345
var daily := SeedServer.set_seed_from_text("Daily-2026-11-23") # Same value for every player.
var run_seed := SeedServer.randomize_seed() # Store it to reproduce the run.

var loot := SeedServer.get_rng("loot")
var weather := SeedServer.get_rng("weather")
var item := loot.randi_range(0, 99)
var rain := weather.randf() < 0.3
print(SeedServer.get_rng_names()) # ["loot", "weather"]
```

**C#**
```csharp
SeedServer.GlobalSeed = 12345;
long daily = SeedServer.SetSeedFromText("Daily-2026-11-23"); // Same value for every player.
long runSeed = SeedServer.RandomizeSeed(); // Store it to reproduce the run.

RandomNumberGenerator loot = SeedServer.GetRng("loot");
RandomNumberGenerator weather = SeedServer.GetRng("weather");
int item = loot.RandiRange(0, 99);
bool rain = weather.Randf() < 0.3f;
GD.Print(SeedServer.GetRngNames()); // ["loot", "weather"]
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/seed_server.hpp>

SeedServer *seeds = SeedServer::get_singleton();
seeds->set_global_seed(12345);
int64_t daily = seeds->set_seed_from_text("Daily-2026-11-23");
int64_t run_seed = seeds->randomize_seed();

Ref<RandomNumberGenerator> loot = seeds->get_rng("loot");
Ref<RandomNumberGenerator> weather = seeds->get_rng("weather");
int64_t item = loot->randi_range(0, 99);
bool rain = weather->randf() < 0.3;
```

`get_seed_from_text(text)` returns the seed of a text without setting it; `"Daily-2026-11-23"` always gives `1486713988171126959`. With `global_seed = 12345` the stream `"loot"` has the seed `get_derived_seed("loot") == -5897437094724455890`, and its first `randi()` is `1463604985` on every platform.

## Reference

| Member | Purpose |
|---|---|
| `global_seed`, `seed_changed(seed)` | The one global seed. |
| `set_seed_from_text(text)`, `get_seed_from_text(text)`, `randomize_seed()` | Seed from text or random. |
| `get_rng(name)`, `get_rng_names()`, `remove_rng(name)` | Named `RandomNumberGenerator`, created on first use. |
| `get_noise(name)`, `register_noise(name, noise)` | `FastNoiseLite` (or any resource with an integer `seed`) with a derived seed; 32-bit: the upper 32 bits of `get_derived_seed(name)`. |
| `get_derived_seed(name)` | Seed of a stream. |
| `get_state()`, `set_state(state)` | Save and restore global seed and every stream. |
| `seed_global_functions` | Seed `randi()`, `randf()`, … with `global_seed` on every change. |
| `clear()` | Remove all streams and noise generators. |

### Noise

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

### Save and restore

`get_state()` returns a `Dictionary` of integers and strings for the save game; `set_state()` makes the next numbers the same as before saving. `JSON.stringify()` turns integers into floats and loses precision on large seeds: use `var_to_str()`/`str_to_var()` or `FileAccess.store_var()`.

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

### Global functions

With `seed_global_functions = true`, `randi()`, `randf()` and the other global random functions are seeded with `global_seed` on every change. Prefer named streams: the global functions are shared by all code, including add-ons.

```gdscript
SeedServer.seed_global_functions = true
SeedServer.global_seed = 4242
print(randi()) # Same value in every run.
```
```csharp
SeedServer.SeedGlobalFunctions = true;
SeedServer.GlobalSeed = 4242;
GD.Print(GD.Randi()); // Same value in every run.
```
```cpp
SeedServer::get_singleton()->set_seed_global_functions(true);
SeedServer::get_singleton()->set_global_seed(4242);
```

## Platforms

| Platform | Streams | Noise | Save/restore | Notes |
|---|---|---|---|---|
| Windows, Linux, macOS, Android, iOS | yes | yes | yes | |
| Web | yes | yes | yes | Single-threaded export: `seed_changed` is emitted directly. |

## Limitations

- Same numbers on all platforms: the derivation uses only 64-bit integer arithmetic on UTF-8 bytes.
- `SeedServer` methods are thread-safe, a single `RandomNumberGenerator` is not: use each stream from one thread, or one stream per thread (`"worker_%d" % index`).
- No new random algorithms (streams are PCG32), no network sync of seeds (send `global_seed` or the state yourself), the global seed is not a project setting (it belongs to the save game), only the noise seed is managed, not its settings.
- `get_noise()` returns `null` without the noise module (`module_noise_enabled=no`).
- `set_state()` restores streams, not noise objects (a noise has no state besides its seed).
- Streams and noise are kept alive by the server until `remove_rng()`, `unregister_noise()` or `clear()`; remove GDExtension noise objects before that extension is unloaded.

Classes: [SeedServer](Class-SeedServer).
Issue: #11

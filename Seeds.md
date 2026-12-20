# Seeds

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/11) [!45](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/45)

Procedural worlds, replays, daily challenges and tests need "same seed, same result". `SeedServer` holds one global seed and gives every system its own named random stream, so the loot never changes the weather, and the same seed gives the same numbers on every platform.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Give each system its own random stream](#give-each-system-its-own-random-stream)<br>
3\. [Offer a daily challenge](#offer-a-daily-challenge)<br>
4\. [Seed a noise generator](#seed-a-noise-generator)<br>
5\. [Store the random state in a save game](#store-the-random-state-in-a-save-game)<br>
6\. [Seed randi() and randf()](#seed-randi-and-randf)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Reference](#reference)<br>
&emsp;7.2\. [Platforms](#platforms)<br>
&emsp;7.3\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`get_rng("loot")` returns a `RandomNumberGenerator` whose seed is derived from the global seed and the name. Changing `global_seed` reseeds every stream and noise generator and emits `seed_changed`. The derivation uses fixed 64-bit hashes (FNV-1a, SplitMix64) and the streams are PCG32, so the numbers are the same on every platform. The global seed starts at `0`.

Full API: [SeedServer](Class-SeedServer).

## Give each system its own random stream

**GDScript**
```gdscript
SeedServer.global_seed = 12345
var loot := SeedServer.get_rng("loot")
var weather := SeedServer.get_rng("weather")
var item := loot.randi_range(0, 99)
var rain := weather.randf() < 0.3
```

**C#**
```csharp
SeedServer.GlobalSeed = 12345;
RandomNumberGenerator loot = SeedServer.GetRng("loot");
RandomNumberGenerator weather = SeedServer.GetRng("weather");
int item = loot.RandiRange(0, 99);
bool rain = weather.Randf() < 0.3f;
```

**C++ (GDExtension)**
```cpp
SeedServer *seeds = SeedServer::get_singleton();
seeds->set_global_seed(12345);
Ref<RandomNumberGenerator> loot = seeds->get_rng("loot");
Ref<RandomNumberGenerator> weather = seeds->get_rng("weather");
int64_t item = loot->randi_range(0, 99);
bool rain = weather->randf() < 0.3;
```

With `global_seed = 12345`, `get_derived_seed("loot")` is `-5897437094724455890`, and the first `randi()` of the `loot` stream is `1463604985`, on every platform. To make a new run repeatable, call `randomize_seed()` and store the seed it returns.

![Editor Output panel: global seed 12345, derived loot seed, first loot randi value, and the seed from text](images/Seeds/named-streams.png)

## Offer a daily challenge

Derive the seed from a text that is the same for every player that day.

**GDScript**
```gdscript
var date := Time.get_date_string_from_system(true)
SeedServer.set_seed_from_text("Daily-" + date)
```

**C#**
```csharp
string date = Time.GetDateStringFromSystem(true);
SeedServer.SetSeedFromText("Daily-" + date);
```

**C++ (GDExtension)**
```cpp
String date = Time::get_singleton()->get_date_string_from_system(true);
SeedServer::get_singleton()->set_seed_from_text("Daily-" + date);
```

`get_seed_from_text("Daily-2026-11-23")` returns `1486713988171126959`, without changing the global seed.

## Seed a noise generator

`get_noise()` creates a `FastNoiseLite` with a derived seed; `register_noise()` adds one you configured yourself.

**GDScript**
```gdscript
var terrain: FastNoiseLite = SeedServer.get_noise("terrain")
terrain.frequency = 0.02
var caves := FastNoiseLite.new()
caves.noise_type = FastNoiseLite.TYPE_CELLULAR
SeedServer.register_noise("caves", caves)
```

**C#**
```csharp
var terrain = (FastNoiseLite)SeedServer.GetNoise("terrain");
terrain.Frequency = 0.02f;
var caves = new FastNoiseLite { NoiseType = FastNoiseLite.NoiseTypeEnum.Cellular };
SeedServer.RegisterNoise("caves", caves);
```

**C++ (GDExtension)**
```cpp
Ref<FastNoiseLite> terrain = SeedServer::get_singleton()->get_noise("terrain");
terrain->set_frequency(0.02);
Ref<FastNoiseLite> caves;
caves.instantiate();
caves->set_noise_type(FastNoiseLite::TYPE_CELLULAR);
SeedServer::get_singleton()->register_noise("caves", caves);
```

## Store the random state in a save game

`get_state()` returns a `Dictionary` with the global seed and the position of every stream; `set_state()` continues exactly there. Store it with `var_to_str()` or `FileAccess.store_var()`: JSON turns large integers into floats and loses precision.

**GDScript**
```gdscript
var file := FileAccess.open("user://save.dat", FileAccess.WRITE)
file.store_var(SeedServer.get_state())
# After loading:
SeedServer.set_state(FileAccess.open("user://save.dat", FileAccess.READ).get_var())
```

**C#**
```csharp
using (var file = FileAccess.Open("user://save.dat", FileAccess.ModeFlags.Write))
{
    file.StoreVar(SeedServer.GetState());
}
// After loading:
using var saved = FileAccess.Open("user://save.dat", FileAccess.ModeFlags.Read);
SeedServer.SetState(saved.GetVar().AsGodotDictionary());
```

**C++ (GDExtension)**
```cpp
FileAccess::open("user://save.dat", FileAccess::WRITE)->store_var(SeedServer::get_singleton()->get_state());
// After loading:
SeedServer::get_singleton()->set_state(FileAccess::open("user://save.dat", FileAccess::READ)->get_var());
```

## Seed randi() and randf()

With `seed_global_functions`, the global random functions are seeded with the global seed on every change. Prefer named streams: the global functions are shared by all code, add-ons included.

**GDScript**
```gdscript
SeedServer.seed_global_functions = true
SeedServer.global_seed = 4242
print(randi()) # the same value in every run
```

**C#**
```csharp
SeedServer.SeedGlobalFunctions = true;
SeedServer.GlobalSeed = 4242;
GD.Print(GD.Randi());
```

**C++ (GDExtension)**
```cpp
SeedServer::get_singleton()->set_seed_global_functions(true);
SeedServer::get_singleton()->set_global_seed(4242);
UtilityFunctions::print(UtilityFunctions::randi());
```

## Further

### Reference

| Call | Does |
|---|---|
| `global_seed` | The seed all streams derive from; changing it emits `seed_changed`. |
| `get_rng(name)` | Named `RandomNumberGenerator`, same numbers on every platform. |
| `get_derived_seed(name)` | The seed of a stream. |
| `randomize_seed()` | New random global seed, returned. |
| `set_seed_from_text(text)` | Global seed from a text; `get_seed_from_text()` only returns it. |
| `get_noise(name)` | `FastNoiseLite` with a derived seed; `register_noise()`, `unregister_noise()`. |
| `get_state()` | Seed and stream positions; `set_state()` restores them. |
| `seed_global_functions` | Also seeds `randi()` and `randf()`. |
| `remove_rng(name)` | Frees a stream; `clear()` frees all. |

### Platforms

All platforms, with the same numbers everywhere.

### Limitations

- `SeedServer` is thread-safe, a single `RandomNumberGenerator` is not: use one stream per thread (`"worker_%d" % index`).
- No sync over the network; send `global_seed` or the state yourself.
- `set_state()` restores streams; a noise generator has no state besides its seed.
- `get_noise()` returns `null` in a build without the noise module.
- The server keeps streams and noise alive until `remove_rng()`, `unregister_noise()` or `clear()`.

Issue: #11

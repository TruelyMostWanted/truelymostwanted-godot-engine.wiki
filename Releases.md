# Releases

Every release of this engine has its own version number, **Truely v&lt;MAJOR.MINOR.PATCH&gt;**, and names the Godot version it is based on. The Truely number tells you what kind of change a release brings; the Godot base tells you which Godot features, fixes and export templates it matches. The stages of a version (Development, Beta, Release Candidate, Stable) stand in the [release policy](Release-Policy).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Find the right download](#find-the-right-download)<br>
3\. [Read the version in a game](#read-the-version-in-a-game)<br>
4\. [See the version in the editor and on the command line](#see-the-version-in-the-editor-and-on-the-command-line)<br>
5\. [Raise the version (maintainers)](#raise-the-version-maintainers)<br>
6\. [Further](#further)<br>
&emsp;6.1\. [Platforms](#platforms)<br>
&emsp;6.2\. [Limitations](#limitations)
<!-- /toc -->

## How it works

The Truely version is a [Semantic Version](https://semver.org) kept in [`truely/version.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/version.txt) (first version `0.1.0`). The build reads it into the engine, so every editor and export template knows its own version. Godot's `version.py` stays untouched: the Godot base version comes from Godot, the Truely version from this fork.

| Part | Raised when | Example |
|---|---|---|
| **MAJOR** | the Godot base moves to a new major or minor version (4.8 → 4.9), or an API change breaks existing projects | `1.0.0` |
| **MINOR** | new features | `0.2.0` |
| **PATCH** | fixes only | `0.1.1` |

The number is raised once per release, not once per merged change: a release with three new features is one MINOR step.

## Find the right download

Releases are on the [Releases page](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/releases). Every file name has the same parts, from the most to the least important for you:

`Truely0.3.1-Godot4.8-RC3_d083ce9_windows-x86_64.zip`

- **`Truely0.3.1`**: the Truely version (the changes of this fork).
- **`Godot4.8`**: the Godot base version (`4.8`, `4.8.1`).
- **`RC3`**: the status of the Godot base (`Dev1`, `Beta5`, `RC3`). A stable base has no status: `Truely0.4.0-Godot4.8_d083ce9_…`.
- **`d083ce9`**: the commit (7 characters).
- **`windows-x86_64`**: the platform.
- **`_dotnet`** (optional, at the end): the version with C#. Without it, it's the standard version.

| File | Contents |
|---|---|
| `…_windows-x86_64.zip`, `…_linux-<arch>.zip`, `…_macos-universal.zip` | Editor (standard) |
| `…_windows-x86_64_dotnet.zip`, `…_linux-<arch>_dotnet.zip`, `…_macos-universal_dotnet.zip` | Editor with C# (.NET) |
| `…_web-editor.zip`, `…_android-editor.apk` | Web editor, Android editor |
| `…_export-templates.tpz`, `…_export-templates_dotnet.tpz` | Export templates for Windows, Linux, macOS and the Web |
| `SHA512-SUMS.txt` | Checksums of all files |

The Git tag of a release is `truely-<truely>-godot<godot>-<status>` in lower case and without the commit, e.g. `truely-0.3.1-godot4.8-rc3` (stable base: `truely-0.4.0-godot4.8`). The title of the release post is `Truely 0.3.1 (Godot 4.8 RC3, d083ce9)`.

Older releases keep their names: up to 0.3.0 the files are `Truely-v<truely>_Godot<godot>-<status>_<hash>_…` with tags `truely-v<truely>-godot<godot>-<status>` (e.g. `truely-v0.3.0-godot4.8-rc2`), and before 0.1.0 `Truely_Godot<godot>-<status>_<hash>_…` with tags `truely-godot…`.

What each release contains is listed by topic in the [Features overview](Features-Overview); the changes of each version are on its What's New page: [0.3.3](Whats-New-0.3.3), [0.3.2](Whats-New-0.3.2), [0.3.1](Whats-New-0.3.1), [0.3.0](Whats-New-0.3.0), [0.2.2](Whats-New-0.2.2), [0.2.1](Whats-New-0.2.1), [0.2.0](Whats-New-0.2.0), [0.1.0](Whats-New-0.1.0).

Export templates are matched by the **Godot** version (`templates/version.txt` holds `4.8.beta5` or `4.8.beta5.mono`). Install the templates of the same release as your editor: two Truely releases on the same Godot base use the same template folder.

## Read the version in a game

`Engine.get_version_info()` has five extra keys next to Godot's: `truely_major`, `truely_minor`, `truely_patch`, `truely_hex` (one byte per number, like `hex`) and `truely_version` (always three numbers). See [Engine](Class-Engine).

**GDScript**
```gdscript
var info := Engine.get_version_info()
print("Truely v%s on Godot %s" % [info.truely_version, info.string])

if info.truely_hex >= 0x000200:
	pass # Use a feature that came with Truely 0.2.0.
```

**C#**
```csharp
Godot.Collections.Dictionary info = Engine.GetVersionInfo();
GD.Print($"Truely v{(string)info["truely_version"]} on Godot {(string)info["string"]}");

if ((int)info["truely_hex"] >= 0x000200)
{
    // Use a feature that came with Truely 0.2.0.
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/engine.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

Dictionary info = Engine::get_singleton()->get_version_info();
UtilityFunctions::print("Truely v", info["truely_version"], " on Godot ", info["string"]);

if (int64_t(info["truely_hex"]) >= 0x000200) {
	// Use a feature that came with Truely 0.2.0.
}
```

A build without these keys is the official Godot or a Truely build before v0.1.0: `info.has("truely_version")` tells them apart.

## See the version in the editor and on the command line

- **Editor:** the About dialog shows `Truely v0.1.0 (Godot Engine v4.8.beta5.truely) [hash]`, the bottom panel `Truely v0.1.0 (4.8.beta5)`, the project manager `Truely v0.1.0 (Godot v4.8.beta5.truely) [hash]`. The window title ends with `Godot Engine (Truely v0.1.0)`. Clicking a version copies it.
- **Startup line:** `Truely v0.1.0 - Godot Engine v4.8.beta5.truely.<hash> - https://godotengine.org`.
- **Command line:** `--truely-version` prints the Truely number (`0.1.0`). `--version` prints Godot's version line unchanged (`4.8.beta5.truely.<hash>`), because many tools read it.

```text
godot --truely-version
0.1.0
godot --version
4.8.beta5.truely.f031fd0a1
```

## Raise the version (maintainers)

1. After a release, the first merge into `truely-godot-engine` raises `truely/version.txt` in its own commit: MINOR for a feature, PATCH for a fix. Compare with the last release: `git describe --tags --match 'truely-v*' --abbrev=0`. If it is already raised enough (MINOR covers fixes), leave it.
2. A move to a new Godot major or minor version raises MAJOR.
3. `./truely/release.ps1` and the release workflow stop with "Raise truely/version.txt" when the tag of the version already exists on another commit.

Details: [`truely/README.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/README.md#releases), [`truely/FEATURE-WORKFLOW.md`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/FEATURE-WORKFLOW.md).

## Further

### Platforms

The version is compiled into the engine: the same keys and values on Windows, Linux, macOS, Android, iOS and the Web, in the editor and in debug and release exports. Nothing is read from disk at runtime.

### Limitations

- Export templates are matched by the Godot version only. Two Truely releases on the same Godot base share one template folder; install the templates of the release you use.
- `--version` does not show the Truely number; use `--truely-version`.

Issue: #265

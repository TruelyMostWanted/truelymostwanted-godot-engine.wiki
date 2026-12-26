# Release policy

How Truely versions are numbered, which stages a version goes through and which Godot version each release stands on. The page follows the idea of Godot's [release policy](https://docs.godotengine.org/en/stable/about/release_policy.html); the rules here are those of this fork.

## Version numbers

```text
Truely0.4.0-Dev4 (Godot 4.8.0-stable-dotnet) [837078339]
```

| Part | Meaning |
|---|---|
| `Truely0.4.0` | Truely version, `MAJOR.MINOR.PATCH`, from [`truely/version.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/version.txt) |
| `Dev4` | stage and its number; the number counts per version and stage |
| `Godot 4.8.0-stable-dotnet` | Godot base: version, status of the base, `-dotnet` for the build with C# |
| `[837078339]` | commit the build was made from; it is part of the version, as in Godot |

| Part | Raised when |
|---|---|
| **MAJOR** | the Godot base moves to a new major or minor version, or an API change breaks existing projects |
| **MINOR** | new features |
| **PATCH** | fixes only |

The status in the brackets belongs to **Godot**, the stage before the brackets to **Truely**.

A build that was not made by a named run has no stage, only version and commit: `Truely0.4.0 (Godot 4.8.0-stable-dotnet) [837078339]`. It never carries the number of a run.

The stage names apply from version 0.4.0 on. Earlier releases keep their names, see [Releases](Releases).

## Stages

| Stage | Meaning | Example |
|---|---|---|
| **Development** (`Dev<N>`) | Snapshot while features still come in, made after every batch of features. | `Truely0.4.0-Dev4` |
| **Beta** (`Beta<N>`) | All features of the version are in. Only fixes from here. | `Truely0.4.0-Beta1` |
| **Release Candidate** (`RC<N>`) | No known blocker. Only fixes for serious faults. It can become the final version. | `Truely0.4.0-RC1` |
| **Stable**, also **Release** | The final version. | `Truely0.4.0-Stable` |

## From features to a release

1. Features are merged into `truely-godot-engine`.
2. After a batch of features (five by default) a development run builds and tests all platforms: **Dev**.
3. All features of the version are in: **Beta**.
4. No known blocker: **Release Candidate**.
5. Exactly that commit is [CI green](How-To-Test-And-Check#two-kinds-of-green): **Stable**. Only the maintainer publishes a release. See [How to create a release](How-To-Create-A-Release).

## Truely and Godot versions

| Truely | Godot base | Published |
|---|---|---|
| 0.5.0 | 4.8 | not released, planned ([plan](Planned-Version-0.5.0)) |
| 0.4.0 | 4.8 | not released, in development ([plan](Planned-Version-0.4.0)) |
| [0.3.3](Whats-New-0.3.3) | 4.8 | 2026-12-19 |
| [0.3.2](Whats-New-0.3.2) | 4.8 RC 3 | 2026-12-10 |
| [0.3.1](Whats-New-0.3.1) | 4.8 RC 3 | 2026-12-09 |
| [0.3.0](Whats-New-0.3.0) | 4.8 RC 2 | 2026-12-08 |
| [0.2.2](Whats-New-0.2.2) | 4.8 RC 1 | 2026-11-28 |
| [0.2.1](Whats-New-0.2.1) | 4.8 RC 1 | 2026-11-28 |
| [0.2.0](Whats-New-0.2.0) | 4.8 beta 5 | 2026-11-27 |
| [0.1.0](Whats-New-0.1.0) | 4.8 beta 5 | 2026-11-26 |

## Compatibility between versions

- The version number tells what to expect: see the table of MAJOR, MINOR and PATCH above.
- Export templates are matched by the **Godot** version. Install the templates of the same release as your editor.
- `--version` prints Godot's own version line, unchanged, so that external tools keep working. The Truely version stands in the start line of the editor.
- A game can read the Truely version with `Engine.get_version_info()`, see [Releases](Releases#read-the-version-in-a-game).

## Supported versions

No support period and no release dates have been decided.

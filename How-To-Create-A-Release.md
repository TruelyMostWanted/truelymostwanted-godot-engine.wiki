# How to create a release

A release is a tested state of `truely-godot-engine` with editors and export templates for all platforms. You move the release branch forward; the CI tests it and, when green, builds and publishes the release by itself.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where the files go](#where-the-files-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Raise the version](#step-1-raise-the-version)<br>
5\. [Step 2: Run the full CI first](#step-2-run-the-full-ci-first)<br>
6\. [Step 3: Release with the script](#step-3-release-with-the-script)<br>
7\. [Step 4: Let the workflows run](#step-4-let-the-workflows-run)<br>
8\. [Step 5: Check the release notes](#step-5-check-the-release-notes)<br>
9\. [Pack local Windows builds (optional)](#pack-local-windows-builds-optional)<br>
10\. [Watch out](#watch-out)<br>
11\. [From GDScript, C# or GDExtension?](#from-gdscript-c-or-gdextension)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Raise `truely/version.txt` (once per release) and check `truely/godot-status.txt`.
2. Run the full CI on the commit: `gh workflow run runner.yml --ref truely-godot-engine`.
3. Green? Release it: `./truely/release.ps1` (Linux/macOS: `pwsh`, or the plain git push in step 3).
4. The push starts the CI on `truely-godot-engine-releases`; green starts "📦 Truely Release".
5. Check the release post: files, notes, pre-release flag.

## Where the files go
| What | Where |
|---|---|
| Move the release branch | [`truely/release.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/release.ps1) |
| Pack local Windows builds | [`truely/pack-release.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/pack-release.ps1) |
| Truely version (SemVer) | [`truely/version.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/version.txt) |
| Status of the Godot base | [`truely/godot-status.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/godot-status.txt) |
| Full CI | [`.github/workflows/runner.yml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/workflows/runner.yml) |
| Build and publish | [`.github/workflows/truely_release.yml`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/workflows/truely_release.yml) |
| Release notes | [`.github/truely/release-notes.sh`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/truely/release-notes.sh), [`changelog-categories.tsv`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/truely/changelog-categories.tsv) |

What users see of it: [Releases](Releases).

## Naming
- Stages and version numbers: [Release policy](Release-Policy).
- Files: `Truely<truely>-Godot<godot>-<Status>_<hash>_<platform>`, e.g. `Truely0.3.1-Godot4.8-RC3_a1b2c3d_windows-x86_64.zip`, `…_windows-x86_64_dotnet.zip`, `…_export-templates.tpz`, `…_export-templates_dotnet.tpz`.
- Tag: `truely-<truely>-godot<godot>-<status>`, lower case, no hash, e.g. `truely-0.3.1-godot4.8-rc3`. Title of the post: `Truely 0.3.1 (Godot 4.8 RC3, a1b2c3d)`.
- A stable base has no status: `Truely0.4.0-Godot4.8_a1b2c3d_…`, tag `truely-0.4.0-godot4.8`.
- Releases up to 0.3.0 keep their names (`Truely-v0.3.0_Godot4.8-rc2_…`, tag `truely-v0.3.0-godot4.8-rc2`); the scripts find all tag forms.
- Order: our version, Godot base, commit, platform. `dotnet` in our names; Godot's binaries keep `.mono`.

## Step 1: Raise the version
- `truely/version.txt` holds `MAJOR.MINOR.PATCH`. **MINOR** for new features, **PATCH** for fixes only, **MAJOR** for a new Godot minor (4.8 → 4.9) or breaking API.
- Raise it **once per release**, in its own commit right after the first merge since the last release: `Raise the Truely version to 0.3.0 (#N)`. Not on feature branches (parallel branches would conflict).
- Don't put `[skip ci]` in that commit, or the CI won't start after the release push.
- `truely/godot-status.txt` must match Godot's status (`beta5`, `rc1`, `stable`). See [How-To-Sync-With-Godot](How-To-Sync-With-Godot).

## Step 2: Run the full CI first
- Merges into `truely-godot-engine` start no CI. Run it by hand on the commit you want to release:
```powershell
gh workflow run runner.yml --ref truely-godot-engine
gh run list -b truely-godot-engine
```
- This catches GCC, Clang, sanitizer and Web errors that MSVC lets through. It saves a red release branch.
- The CI starts with static checks and a syntax check (about 1 min); a compile error there ends the run before the 20 builds.
- Quick check first on a batch branch: `gh workflow run runner.yml --ref <branch> -f pre-release=true` (static checks, syntax check and five builds). A pre-release run never starts a release.

## Step 3: Release with the script
**Windows (PowerShell)**
```powershell
./truely/release.ps1                  # tip of origin/truely-godot-engine
./truely/release.ps1 -Commit 3acb141  # a specific, tested commit
```
**Linux / macOS:** `pwsh ./truely/release.ps1` (PowerShell 7, untested), or the same steps with plain git, on any system:
```bash
git fetch origin
git show origin/truely-godot-engine:truely/version.txt       # e.g. 0.3.1
git show origin/truely-godot-engine:truely/godot-status.txt  # e.g. rc3
git rev-parse -q --verify refs/tags/truely-0.3.1-godot4.8-rc3  # nothing, or the same commit
git push origin $(git rev-parse origin/truely-godot-engine):refs/heads/truely-godot-engine-releases
```
- The script reads version and status **from that commit**, builds the tag name and stops if the tag already sits on another commit:
<!-- embed: truely/release.ps1#L45-L61 -->
```powershell
$status = (Get-FileAt 'truely/godot-status.txt').Trim()
$truely = (Get-FileAt 'truely/version.txt').Trim()
if ($truely -notmatch '^(0|[1-9]\d*)\.(0|[1-9]\d*)\.(0|[1-9]\d*)$') { throw "truely/version.txt holds '$truely', expected MAJOR.MINOR.PATCH." }
$versionPy = Get-FileAt 'version.py'
$v = @{}
foreach ($key in 'major', 'minor', 'patch') {
    if ($versionPy -notmatch "(?m)^$key = (\d+)") { throw "version.py has no $key." }
    $v[$key] = [int]$Matches[1]
}
$godot = "$($v.major).$($v.minor)" + $(if ($v.patch) { ".$($v.patch)" } else { '' })
$shown = if ($status -eq 'stable') { '' } elseif ($status -match '^rc(\d*)$') { "RC$($Matches[1])" } else { (Get-Culture).TextInfo.ToTitleCase($status) }
$tag = "truely-$truely-godot$godot" + $(if ($shown) { "-$status" } else { '' })
& git rev-parse -q --verify "refs/tags/$tag" *> $null
if ($LASTEXITCODE -eq 0) {
    $tagged = (& git rev-parse "$tag^{commit}").Trim()
    if ($tagged -ne $sha) { throw "Tag $tag already exists on $($tagged.Substring(0, 7)). Raise truely/version.txt (MINOR for features, PATCH for fixes) first." }
}
```
<sub>[`truely/release.ps1`, lines 45–61](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/truely/release.ps1#L45-L61)</sub>
<!-- /embed -->
- Then it pushes the commit to the release branch. A plain push, so only a fast-forward works:
<!-- embed: truely/release.ps1#L64-L65 -->
```powershell
& git push origin "${sha}:refs/heads/$ReleaseBranch"
if ($LASTEXITCODE -ne 0) { throw "Push to $ReleaseBranch failed (not a fast-forward?)." }
```
<sub>[`truely/release.ps1`, lines 64–65](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/truely/release.ps1#L64-L65)</sub>
<!-- /embed -->

## Step 4: Let the workflows run
- The push to `truely-godot-engine-releases` starts the full CI ("🔗 GHA"):
<!-- embed: .github/workflows/runner.yml#L6-L9 -->
```yaml
on:
  push:
    branches: [truely-godot-engine-releases] # truely-godot-engine and feature branches: by hand (workflow_dispatch)
  workflow_dispatch:
```
<sub>[`.github/workflows/runner.yml`, lines 6–9](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/.github/workflows/runner.yml#L6-L9)</sub>
<!-- /embed -->
- A green run starts "📦 Truely Release". It builds exactly the commit the CI tested:
<!-- embed: .github/workflows/truely_release.yml#L25-L30 -->
```yaml
on:
  workflow_run:
    workflows: ["🔗 GHA"]
    types: [completed]
    branches: [truely-godot-engine-releases]
  workflow_dispatch:
```
<sub>[`.github/workflows/truely_release.yml`, lines 25–30](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/.github/workflows/truely_release.yml#L25-L30)</sub>
<!-- /embed -->
- It skips the release if only Markdown files and `.agents/` changed since the last tag. Started by hand (*Actions → 📦 Truely Release → Run workflow*), it always releases; options `draft`, `dry_run` (build and pack only) and `ref`.
- It builds editors (standard and .NET) and export templates for Windows, Linux, macOS, Android, iOS and Web, with `production=yes` and without the SCons cache.
- Only `stable` becomes "Latest"; every other status is a pre-release:
<!-- embed: .github/workflows/truely_release.yml#L758-L760 -->
```yaml
# Only stable releases become "Latest"; everything else is a pre-release.
flags="--prerelease --latest=false"
if [ "$(tr -d '[:space:]' < truely/godot-status.txt)" = "stable" ]; then flags="--latest"; fi
```
<sub>[`.github/workflows/truely_release.yml`, lines 758–760](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/.github/workflows/truely_release.yml#L758-L760)</sub>
<!-- /embed -->
- macOS or iOS runners missing? "📦 Truely Release Update" publishes a finished run's files later, without building again.

## Step 5: Check the release notes
- Generated, not written: the first-parent commits since the last release tag, without merges and `[skip ci]`.
- The `(#N)` at the end of each subject is looked up and sorted into Godot's topic groups (2D, Audio, Core, Editor, GUI, …) and Feature / Enhancement / Bugfix:
<!-- embed: .github/truely/changelog-categories.tsv#L1-L11 -->
```
# Release notes categories, read by .github/truely/release-notes.sh.
# Columns: issue_or_label<TAB>category. A number is a per-issue override; anything else is a label.
# An issue gets the category of its override, else of the first label row below that it carries
# (so the order of the label rows matters), else "Core". Category "-" leaves the issue out of the notes.
# Categories follow the topic groups of Godot's interactive changelog, in this order:
# 2D, 3D, Animation, Audio, Buildsystem, C#, Core, Editor, Export, GDExtension, GDScript, GUI, Import,
# Input, Navigation, Network, Physics, Platforms, Rendering, Shaders, Tests, Thirdparty, XR.
# Type: "type: feature" = Feature, "type: refactoring" = Enhancement, "type: bug" = Bugfix.
# "type: task" and "type: concept" appear (as Enhancement) only with an issue override here, since only
# the author knows whether they shipped code; without one they are left out. "type: review" and
# "type: playtest" are always left out.
```
<sub>[`.github/truely/changelog-categories.tsv`, lines 1–11](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/.github/truely/changelog-categories.tsv#L1-L11)</sub>
<!-- /embed -->
- On top: the Truely version step, the Godot base, the carried Godot PRs, install notes and the full diff link.
- Test them locally (bash: Git Bash on Windows, the normal shell on Linux/macOS; `gh` logged in): `bash .github/truely/release-notes.sh HEAD <tag> 4.8.beta5 [<previous-tag>]`.
- You can edit the notes on the release post; a later file update keeps them.

## Pack local Windows builds (optional)
- For a quick local package, not a public release. Build with `production=yes` first (Mono: glue and `build_assemblies.py` too).
```powershell
./truely/pack-release.ps1
./truely/pack-release.ps1 -OutDir D:/releases
```
- Reads the name from `<exe> --truely-version` and `<exe> --version`:
<!-- embed: truely/pack-release.ps1#L130 -->
```powershell
$name = "Truely$($ref.Truely)-Godot$($ref.Base)$(if ($ref.Status) { "-$($ref.Status)" })_$($ref.Hash)"
```
<sub>[`truely/pack-release.ps1`, line 130](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/e5ec6516e8f302498e94780b7a3b07438d7882bb/truely/pack-release.ps1#L130)</sub>
<!-- /embed -->
- Editor zips get a folder with the exe and `._sc_` (self-contained mode). Local `.tpz` hold **Windows templates only**.
- The script reads Windows builds only. On Linux/macOS, zip the editor folder yourself and pack templates by hand: [How-To-Build-Locally, step 6](How-To-Build-Locally#step-6-install-the-templates).

## Watch out
- "Tag … already exists on …" → `truely/version.txt` not raised since the last release.
- "Push … failed (not a fast-forward?)" → the commit is not ahead of the release branch.
- "… is not part of truely-godot-engine" → the commit is from a feature branch; merge it first.
- Release branch got no CI run → the version commit had `[skip ci]`; start it with `gh workflow run runner.yml --ref truely-godot-engine-releases`.
- Old version strings in the build → built with the SCons cache after a status change; PowerShell `$env:TRUELY_SCONS_CACHE = ''`, Linux/macOS leave out `cache_path=`.
- CI red on the release branch → fix on the feature branch, merge into `truely-godot-engine`, release again. Never reset `truely-godot-engine`.

## From GDScript, C# or GDExtension?
- Games read the version with `Engine.get_version_info()`: keys `truely_version`, `truely_major`, `truely_minor`, `truely_patch`, `truely_hex`. See [Releases](Releases).

## Checklist
- [ ] `truely/version.txt` raised once, commit without `[skip ci]`.
- [ ] `truely/godot-status.txt` matches the Godot base.
- [ ] Full CI green on the commit.
- [ ] `./truely/release.ps1` run (or the plain git push).
- [ ] CI on `truely-godot-engine-releases` green, "📦 Truely Release" done.
- [ ] Release post has all files, notes read, pre-release flag right.

See also: [Releases](Releases), [How-To-Develop-A-Feature](How-To-Develop-A-Feature), [How-To-Sync-With-Godot](How-To-Sync-With-Godot), [How-To-Test-And-Check](How-To-Test-And-Check)

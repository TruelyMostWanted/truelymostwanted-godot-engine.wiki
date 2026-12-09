# How to build locally

Build the engine yourself and test it: the **editor with C# (.NET)** and the **export templates**, so you can open, run and export a project with your own build. Every step is shown for Windows, Linux and macOS.

Every detail, Web and Android: [Building](Building).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where things go](#where-things-go)<br>
3\. [Naming](#naming)<br>
4\. [Step 1: Install the tools (once)](#step-1-install-the-tools-once)<br>
5\. [Step 2: Clone (once)](#step-2-clone-once)<br>
6\. [Step 3: Build the editor with .NET](#step-3-build-the-editor-with-net)<br>
7\. [Step 4: C# glue and packages](#step-4-c-glue-and-packages)<br>
8\. [Step 5: Build the export templates](#step-5-build-the-export-templates)<br>
9\. [Step 6: Install the templates](#step-6-install-the-templates)<br>
10\. [Step 7: Open, run, export](#step-7-open-run-export)<br>
11\. [Watch out](#watch-out)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Install the tools (once).
2. Clone the repository (once).
3. Build the editor with .NET.
4. Generate the C# glue and the C# packages.
5. Build the export templates.
6. Install the templates.
7. Open a project, run it, export it.

After a code change you only repeat steps 3–4 (and 5–6 if you want to export).

## Where things go
| What | Where |
|---|---|
| Build script (Windows) | [`truely/build.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/build.ps1) |
| Pack script for templates (Windows) | [`truely/pack-release.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/pack-release.ps1) |
| Godot status of the build (`rc1`, `beta5`, …) | [`truely/godot-status.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/godot-status.txt) |
| Everything you build | `bin/` in the repository (ignored by Git) |
| C# packages for your projects | a local NuGet folder of your choice, e.g. `../nuget-local` |
| Test project with checks for every feature | [truelymostwanted-godot-engine-testing](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing) |

## Naming
| | Windows | Linux | macOS |
|---|---|---|---|
| SCons | `platform=windows` | `platform=linuxbsd` | `platform=macos arch=arm64` (Intel: `x86_64`) |
| .NET editor | `bin/godot.windows.editor.x86_64.mono.exe` | `bin/godot.linuxbsd.editor.x86_64.mono` | `bin/godot.macos.editor.arm64.mono` |
| `build_assemblies.py` | `--godot-platform=windows` | `--godot-platform=linuxbsd` | `--godot-platform=macos` |

Without .NET the names lose `.mono`. Windows also builds a `.console.exe` that keeps a console window.

## Step 1: Install the tools (once)
You need Git, Python 3.10+, SCons 4.4+, a C++17 compiler and the .NET SDK 11.

| OS | Install |
|---|---|
| Windows | `winget install Git.Git Python.Python.3.12`, [Visual Studio 2022 Build Tools](https://visualstudio.microsoft.com/downloads/) with *Desktop development with C++*, [.NET SDK 11](https://dotnet.microsoft.com/download) |
| Linux | `sudo apt-get install git python3-pip` plus the packages from [Building > Prerequisites](Building#prerequisites), [.NET SDK 11](https://dotnet.microsoft.com/download) |
| macOS | `xcode-select --install`, `brew install git python`, `brew install --cask dotnet-sdk` |

- Then SCons, same on all systems: `python -m pip install scons zstandard` (`python3` on Linux/macOS). Pip says "externally managed"? Use a venv or `pipx install scons`.
- Windows only: `git config --global core.longpaths true`.
- Check: `git --version`, `python --version`, `scons --version`, `dotnet --list-sdks`.

## Step 2: Clone (once)
Same on all systems:
```bash
git clone https://github.com/TruelyMostWanted/truelymostwanted-godot-engine.git
cd truelymostwanted-godot-engine
git switch truely-godot-engine
```

## Step 3: Build the editor with .NET
`build.ps1` calls SCons with all CPU cores and names the build like a release (`4.8.rc1.truely.<commit>`). On Linux/macOS set the same two variables yourself.

**Windows (PowerShell)**
```powershell
./truely/build.ps1 module_mono_enabled=yes
```
**Linux**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=linuxbsd target=editor module_mono_enabled=yes -j$(nproc)
```
**macOS**
```bash
BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt) scons platform=macos arch=arm64 target=editor module_mono_enabled=yes -j$(sysctl -n hw.ncpu)
```
- Extra arguments go straight to SCons, e.g. `dev_build=yes` or `tests=yes`.
- First build: 10–60 minutes. Later builds only compile what changed.
- `pwsh truely/build.ps1 -Platform linuxbsd module_mono_enabled=yes` may work with PowerShell 7, but is untested.

<!-- embed: truely/build.ps1#L19-L28 -->
```powershell
[CmdletBinding(PositionalBinding = $false)]
param(
    [ValidateSet('editor', 'template_debug', 'template_release')]
    [string]$Target = 'editor',
    [string]$Platform = 'windows',
    [string]$BuildName = 'truely',
    [string]$Status = '',
    [Parameter(ValueFromRemainingArguments = $true)]
    [string[]]$SconsArgs
)
```
<sub>[`truely/build.ps1`, lines 19–28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/truely/build.ps1#L19-L28)</sub>
<!-- /embed -->

**Tip:** a shared SCons cache makes switching branches fast.

| OS | How |
|---|---|
| Windows | `setx TRUELY_SCONS_CACHE D:\scons-cache` once, then open a new shell; `build.ps1` adds it |
| Linux / macOS | add `cache_path=$HOME/scons-cache cache_limit=40` to the `scons` line |

## Step 4: C# glue and packages
The .NET editor needs two more steps after **every** build that changed classes. The Windows commands from the workflow:

<!-- embed: truely/FEATURE-WORKFLOW.md#L106-L113 -->
```markdown
# 1. Build the editor with Mono
./truely/build.ps1 module_mono_enabled=yes

# 2. Generate the C# glue from the built engine
./bin/godot.windows.editor.x86_64.mono.exe --headless --generate-mono-glue modules/mono/glue

# 3. Build the C# assemblies and put them into the local NuGet folder
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows --push-nupkgs-local P:/Projects/GitHub/nuget-local
```
<sub>[`truely/FEATURE-WORKFLOW.md`, lines 106–113](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/72b9b9a6bcd9d0eee5676fd9902fddf2ba606d0a/truely/FEATURE-WORKFLOW.md#L106-L113)</sub>
<!-- /embed -->

**Linux**
```bash
bin/godot.linuxbsd.editor.x86_64.mono --headless --generate-mono-glue modules/mono/glue
python3 modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=linuxbsd --push-nupkgs-local ../nuget-local
```
**macOS**
```bash
bin/godot.macos.editor.arm64.mono --headless --generate-mono-glue modules/mono/glue
python3 modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=macos --push-nupkgs-local ../nuget-local
```
- **Glue** = the C# version of all engine classes. Without it, C# doesn't see new classes.
- **Packages** = `Godot.NET.Sdk` of *your* build. `--push-nupkgs-local <folder>` puts them into your local NuGet folder; use any folder you like.
- Your C# project must read that folder. Add a `nuget.config` next to the `.csproj`:

```xml
<configuration>
  <packageSources>
    <add key="godot-local" value="../nuget-local" />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

- And in the `.csproj`: `<Project Sdk="Godot.NET.Sdk/4.8.0-rc">` (version and status of the build).

## Step 5: Build the export templates
Templates are the runtime your exported game runs on. Build debug and release, with .NET:

**Windows (PowerShell)**
```powershell
./truely/build.ps1 -Target template_debug module_mono_enabled=yes
./truely/build.ps1 -Target template_release module_mono_enabled=yes
```
**Linux** (macOS: `platform=macos arch=arm64`, `-j$(sysctl -n hw.ncpu)`)
```bash
export BUILD_NAME=truely GODOT_VERSION_STATUS=$(cat truely/godot-status.txt)
scons platform=linuxbsd target=template_debug module_mono_enabled=yes -j$(nproc)
scons platform=linuxbsd target=template_release module_mono_enabled=yes -j$(nproc)
```
- Only GDScript projects? Leave out `module_mono_enabled=yes` (smaller, faster). Editor and templates must be the same variant.
- Result: `bin/godot.<platform>.template_<debug|release>.<arch>.mono[.exe]`.

## Step 6: Install the templates
The editor looks in a folder named like its version up to `.truely`, e.g. `4.8.rc1.mono` (see **Help > About**).

| OS | Templates folder |
|---|---|
| Windows | `%APPDATA%\Godot\export_templates\4.8.rc1.mono\` |
| Linux | `~/.local/share/godot/export_templates/4.8.rc1.mono/` |
| macOS | `~/Library/Application Support/Godot/export_templates/4.8.rc1.mono/` |
| Self-contained (empty file `._sc_` next to the editor) | `editor_data/export_templates/4.8.rc1.mono/` next to the editor |

**Windows (PowerShell):** the pack script writes `.tpz` files with the right names and `templates/version.txt`:
```powershell
./truely/pack-release.ps1 -OutDir ./bin/release
```
Then **Editor > Manage Export Templates > Install from File** → pick `..._export-templates_dotnet.tpz`.

**Linux:** `pack-release.ps1` is Windows-only. Copy and rename by hand:
```bash
T=~/.local/share/godot/export_templates/4.8.rc1.mono
mkdir -p "$T"
cp bin/godot.linuxbsd.template_debug.x86_64.mono "$T/linux_debug.x86_64"
cp bin/godot.linuxbsd.template_release.x86_64.mono "$T/linux_release.x86_64"
```
**macOS:** macOS templates are an app bundle `macos.zip`; pack it as in Godot's [compiling for macOS](https://docs.godotengine.org/en/latest/engine_details/development/compiling/compiling_for_macos.html), then put it into the macOS folder above.

- Or, on any system, zip a `.tpz` yourself: a folder `templates/` with the renamed files and `version.txt` (`4.8.rc1.mono`), e.g. `zip -r my.tpz templates`, then *Install from File*.
- Official names (Web, Android, iOS): [Building > Export templates](Building#export-templates).
- Keep your build apart from an official Godot of the same version: put an empty `._sc_` next to your editor (`touch bin/._sc_`, PowerShell `New-Item bin/._sc_`). Settings and templates then stay next to it.

## Step 7: Open, run, export
Same arguments on all systems; `<editor>` is your .NET editor from [Naming](#naming):
```bash
<editor>                        # project manager
<editor> -e --path <project>    # open a project
<editor> --path <project>       # run it
<editor> --version              # e.g. 4.8.rc1.mono.truely.8cfa3e778
```
- Build the C# solution once in the editor (**Build** button top right) before running a C# project.
- Export: **Project > Export > Add…** → *Windows Desktop*, *Linux* or *macOS* → **Export Project**. It uses the templates from step 6.

## Watch out
- *C# doesn't know a new class* → glue (step 4) not regenerated after the build.
- *"Assemblies not found" when opening a C# project* → step 4 skipped; `bin/GodotSharp/` must be next to the editor.
- *C# project uses old engine classes* → it took an old `Godot.NET.Sdk` from the NuGet cache: run step 4 again with `--push-nupkgs-local`, or `dotnet nuget locals all --clear`.
- *Export says templates are missing* → the templates folder must match the editor version exactly (`4.8.rc1.mono`); see **Help > About**.
- *Old version string after `godot-status.txt` changed* → build once without cache: PowerShell `$env:TRUELY_SCONS_CACHE = ''`; Linux/macOS leave out `cache_path=`.
- *Version shows no `truely`* (Linux/macOS) → `BUILD_NAME` not set on the `scons` line.
- *`Filename too long`* (Windows) → long paths (step 1) or clone to a short path like `C:\src\godot`.

More problems and fixes: [Building > Troubleshooting](Building#troubleshooting).

## Checklist
- [ ] Editor builds and starts (`--version` shows `truely`).
- [ ] Glue and packages generated after the last build.
- [ ] A C# project builds against the local `Godot.NET.Sdk`.
- [ ] Templates installed; a test export runs.

See also: [Building](Building), [How-To-Test-And-Check](How-To-Test-And-Check), [How-To-Develop-A-Feature](How-To-Develop-A-Feature).

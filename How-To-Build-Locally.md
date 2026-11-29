# How to build locally

Build the engine yourself and test it: the **editor with C# (.NET)** and the **export templates**, so you can open, run and export a project with your own build.

This page is the short recipe for Windows. Every detail, Linux/macOS, Web and Android: [Building](Building).

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Where things go](#where-things-go)<br>
3\. [Step 1: Install the tools (once)](#step-1-install-the-tools-once)<br>
4\. [Step 2: Clone (once)](#step-2-clone-once)<br>
5\. [Step 3: Build the editor with .NET](#step-3-build-the-editor-with-net)<br>
6\. [Step 4: C# glue and packages](#step-4-c-glue-and-packages)<br>
7\. [Step 5: Build the export templates](#step-5-build-the-export-templates)<br>
8\. [Step 6: Pack and install the templates](#step-6-pack-and-install-the-templates)<br>
9\. [Step 7: Open, run, export](#step-7-open-run-export)<br>
10\. [Linux and macOS](#linux-and-macos)<br>
11\. [Watch out](#watch-out)<br>
12\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Install the tools (once).
2. Clone the repository (once).
3. Build the editor with .NET.
4. Generate the C# glue and the C# packages.
5. Build the export templates.
6. Pack and install the templates.
7. Open a project, run it, export it.

After a code change you only repeat steps 3–4 (and 5–6 if you want to export).

## Where things go
| What | Where |
|---|---|
| Build script (Windows) | [`truely/build.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/build.ps1) |
| Pack script for templates | [`truely/pack-release.ps1`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/pack-release.ps1) |
| Godot status of the build (`rc1`, `beta5`, …) | [`truely/godot-status.txt`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/truely/godot-status.txt) |
| Everything you build | `bin/` in the repository (ignored by Git) |
| C# packages for your projects | a local NuGet folder of your choice, e.g. `../nuget-local` |
| Test project with checks for every feature | [godot-custom-build-project](https://github.com/TruelyMostWanted/godot-custom-build-project) |

## Step 1: Install the tools (once)
- **Git**, **Python 3.10+**, then `python -m pip install scons zstandard`.
- **Visual Studio 2022 Build Tools** with the workload *Desktop development with C++*.
- **.NET SDK 11** (`dotnet --list-sdks`).
- Long paths: `git config --global core.longpaths true`.
- Check: `git --version`, `python --version`, `scons --version`.

## Step 2: Clone (once)
```powershell
git clone https://github.com/TruelyMostWanted/truelymostwanted-godot-engine.git
cd truelymostwanted-godot-engine
git switch truely-godot-engine
```

## Step 3: Build the editor with .NET
```powershell
./truely/build.ps1 module_mono_enabled=yes
```
- `build.ps1` calls SCons with all CPU cores and names the build like a release (`4.8.rc1.truely.<commit>`).
- Every extra argument goes straight to SCons, e.g. `dev_build=yes` or `tests=yes`.
- First build: 10–60 minutes. Later builds only compile what changed.
- Result: `bin/godot.windows.editor.x86_64.mono.exe` (and a `.console.exe` with a console window).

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
<sub>[`truely/build.ps1`, lines 19–28](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/build.ps1#L19-L28)</sub>
<!-- /embed -->

**Tip:** a shared SCons cache makes switching branches fast: `setx TRUELY_SCONS_CACHE D:\scons-cache` (once, then open a new shell).

## Step 4: C# glue and packages
The .NET editor needs two more steps after **every** build that changed classes:

<!-- embed: truely/FEATURE-WORKFLOW.md#L106-L113 -->
```markdown
# 1. Build the editor with Mono
./truely/build.ps1 module_mono_enabled=yes

# 2. Generate the C# glue from the built engine
./bin/godot.windows.editor.x86_64.mono.exe --headless --generate-mono-glue modules/mono/glue

# 3. Build the C# assemblies and put them into the local NuGet folder
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --godot-platform=windows --push-nupkgs-local P:/Projects/GitHub/nuget-local
```
<sub>[`truely/FEATURE-WORKFLOW.md`, lines 106–113](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/4c805bcd8651a94d01d9633da34792ad0751d48a/truely/FEATURE-WORKFLOW.md#L106-L113)</sub>
<!-- /embed -->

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

```powershell
./truely/build.ps1 -Target template_debug module_mono_enabled=yes
./truely/build.ps1 -Target template_release module_mono_enabled=yes
```
- Only GDScript projects? Leave out `module_mono_enabled=yes` (smaller, faster). Editor and templates must be the same variant.
- Result: `bin/godot.windows.template_debug.x86_64.mono.exe` and `..._release...`.

## Step 6: Pack and install the templates
```powershell
./truely/pack-release.ps1 -OutDir ./bin/release
```
- It writes editor zips and `.tpz` files with the right names and `templates/version.txt`, e.g. `..._export-templates_dotnet.tpz`.
- In the editor: **Editor > Manage Export Templates > Install from File** → pick the `.tpz`.
- Keep your build apart from an official Godot of the same version: put an empty file `._sc_` next to your editor exe. Settings and templates then stay next to the exe (self-contained mode).

## Step 7: Open, run, export
```powershell
./bin/godot.windows.editor.x86_64.mono.exe                        # project manager
./bin/godot.windows.editor.x86_64.mono.exe -e --path <project>    # open a project
./bin/godot.windows.editor.x86_64.mono.exe --path <project>       # run it
./bin/godot.windows.editor.x86_64.mono.exe --version              # e.g. 4.8.rc1.truely.8cfa3e778
```
- Build the C# solution once in the editor (**Build** button top right) before running a C# project.
- Export: **Project > Export > Add… > Windows Desktop > Export Project**. It uses the templates from step 6.

## Linux and macOS
| | Linux | macOS |
|---|---|---|
| Editor | `scons platform=linuxbsd target=editor module_mono_enabled=yes -j8` | `scons platform=macos target=editor arch=arm64 module_mono_enabled=yes -j8` |
| Glue | `bin/godot.linuxbsd.editor.x86_64.mono --headless --generate-mono-glue modules/mono/glue` | `bin/godot.macos.editor.arm64.mono --headless --generate-mono-glue modules/mono/glue` |
| Packages | `build_assemblies.py ... --godot-platform=linuxbsd` | `build_assemblies.py ... --godot-platform=macos` |
| Templates | `scons platform=linuxbsd target=template_release module_mono_enabled=yes` | `scons platform=macos target=template_release arch=arm64 module_mono_enabled=yes` |

- There is no `build.ps1`/`pack-release.ps1` there: install templates by hand, see [Building > Export templates](Building#export-templates).

## Watch out
- *C# doesn't know a new class* → glue (step 4) not regenerated after the build.
- *"Assemblies not found" when opening a C# project* → step 4 skipped; `bin/GodotSharp/` must be next to the editor.
- *C# project uses old engine classes* → it took an old `Godot.NET.Sdk` from the NuGet cache: run step 4 again with `--push-nupkgs-local`, or `dotnet nuget locals all --clear`.
- *Export says templates are missing* → the templates folder must match the editor version exactly (`4.8.rc1.mono`); see **Help > About**.
- *Old version string after `godot-status.txt` changed* → build once without cache: `$env:TRUELY_SCONS_CACHE = ''`.
- *`Filename too long`* → long paths (step 1) or clone to a short path like `C:\src\godot`.

More problems and fixes: [Building > Troubleshooting](Building#troubleshooting).

## Checklist
- [ ] Editor builds and starts (`--version` shows `truely`).
- [ ] Glue and packages generated after the last build.
- [ ] A C# project builds against the local `Godot.NET.Sdk`.
- [ ] Templates installed; a test export runs.

See also: [Building](Building), [How-To-Test-And-Check](How-To-Test-And-Check), [How-To-Develop-A-Feature](How-To-Develop-A-Feature).

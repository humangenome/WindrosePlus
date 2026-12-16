# C++ mods

The C++ mods that ship with Windrose+, built against the [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) SDK.

## If you run a server

You don't need anything from here. `WindrosePlus.zip` has the built `HeightmapExporter`, and `install.ps1` puts it in place.

The [release page](https://github.com/HumanGenome/WindrosePlus/releases) also has each DLL on its own. UE4SS loads a C++ mod from `ue4ss\Mods\<ModName>\dlls\main.dll`, so a DLL you add by hand goes there under the name `main.dll`.

## Included mods

- `HeightmapExporter` exports terrain height data for the live map. This is the
  only C++ mod the installer enables by default.
- `WindrosePlusNative` backs the `wp.kick` / `wp.ban` / `wp.unban` /
  `wp.listbans` commands. It polls `windrose_plus_data\wpn_command.txt` on the
  game thread and persists bans to `windrose_plus_data\wpn_bans.txt`. As of
  v1.3.15 the installer does not enable it while it is revalidated against the
  current Windrose dedicated-server build.
- `WindroseNativeProbe` writes a read-only dump of the game's classes for player,
  inventory, storage, progression, chat and network research. It is not in the
  release zip and the installer does not enable it. Use it only on a test server.
- `MapMaterializerExporter` is development-only research tooling and is not
  enabled by the installer.

## Building from source

### Prerequisites

- Windows 10/11
- Visual Studio 2022 with C++ desktop workload (MSVC v143)
- CMake 3.18+
- Git

### Setup

```bash
git clone https://github.com/HumanGenome/WindrosePlus.git
cd WindrosePlus/cpp-mods

# Clone the UE4SS SDK (required dependency, not included as submodule)
git clone https://github.com/UE4SS-RE/RE-UE4SS.git
```

### Build

```bash
cmake -B build -S . -G "Visual Studio 17 2022" -A x64
cmake --build build --config Game__Shipping__Win64
```

The DLLs are in `build/<ModName>/Game__Shipping__Win64/`.

## Adding a C++ mod

1. Create a new directory under `cpp-mods/` (e.g., `cpp-mods/MyMod/`)
2. Add a `CMakeLists.txt` that links against the UE4SS SDK from `RE-UE4SS/`
3. Follow the structure of `HeightmapExporter/` as a reference
4. Register your mod's subdirectory in the top-level `cpp-mods/CMakeLists.txt`
5. Build and test against a running Windrose dedicated server with UE4SS loaded

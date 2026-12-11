# Kodoev-GTAVTexOptimizator

**Kodoev-GTAVTexOptimizator** is an experimental native Windows utility for processing Grand Theft Auto V texture dictionaries, drawables and RPF archives. It combines ordinary YTD texture optimization, embedded YDR texture optimization and an optional High-to-Medium geometry LOD operation in one Win32 application.

It provides a Win32 GUI and a command-line backend written in C++20. GTA V resource and archive handling is provided by [ragekit](https://github.com/RatPrez/ragekit) v0.3.1.

> **Status: early alpha.** Keep backups and test generated files in OpenIV and in-game before using them in an active mod setup. This is not a complete replacement for OpenIV.

## All-in-One Optimizer

The **All-in-One** GUI page scans a source folder recursively and writes processed copies into a separate output folder. Its three independent checkboxes can be combined in any way:

1. **Optimize YTD textures** — standalone `.ytd` files and YTD resources inside RPF archives (including nested RPF archives).
2. **Optimize textures embedded in YDR models** — embedded texture dictionaries in standalone `.ydr` files and YDR resources inside RPF archives (including nested RPF archives).
3. **Replace High LOD geometry with Medium** — assigns the Medium model list to the High LOD slot, while retaining the original Medium, Low and VeryLow slots and all LOD distances. This is a geometry/LOD operation, not the removal of `+hi.ytd` texture dictionaries.

The checkboxes are independent. For example, select only YTD to process ordinary textures, only embedded YDR textures to process model textures, or select all three to run both texture operations and the LOD replacement together.

The LOD replacement does not guarantee a smaller YDR file: High receives a copy of the Medium model list while the Medium list is retained as requested. It changes the geometry used by the High LOD slot; it is not a simple deletion of the High slot.

### Texture processing behavior

- The configurable threshold (default: 128 px) is a trigger, not a hard output-size cap. If either dimension exceeds the threshold, each eligible texture is downsampled once to 50% width and height.
- The existing texture compressor is shared by standalone YTDs and embedded YDR dictionaries; there is no second independent compression algorithm.
- The original texture format is preserved where supported. Mip levels are rebuilt within the resized dimensions.
- Normal maps identified by usage metadata or common name suffixes use vector-aware filtering.
- Texture usage flags that mark a texture as protected are respected. Non-2D textures and unsupported formats are skipped or reported rather than silently rewritten.
- Source files are never modified. Output paths are kept separate, and existing output files are not overwritten; numbered names are generated for collisions.

### All-in-One CLI example (PowerShell)

```powershell
.\build-ydr\bin\GTA5Optimizer.exe unified-optimize "E:\GTA V\mods" "E:\GTA V\mods_optimized" 128 --ytd --ydr-textures --replace-high-with-medium
```

Choose individual operations by omitting options:

```powershell
# Ordinary YTD textures only
.\build-ydr\bin\GTA5Optimizer.exe unified-optimize "input" "output_ytd" 128 --ytd

# Embedded YDR textures only
.\build-ydr\bin\GTA5Optimizer.exe unified-optimize "input" "output_ydr_tex" 128 --ydr-textures

# High geometry replaced with Medium only
.\build-ydr\bin\GTA5Optimizer.exe unified-optimize "input" "output_lod" 128 --replace-high-with-medium
```

## Individual YDR processing

The **YDR Tools** page processes one standalone `.ydr` file. It has independent checkboxes for embedded texture optimization and High-to-Medium LOD replacement.

```powershell
.\build-ydr\bin\GTA5Optimizer.exe ydr-process "prop.ydr" "prop_processed.ydr" 128 --textures --replace-high-with-medium
```

Texture-only compatibility command:

```powershell
.\build-ydr\bin\GTA5Optimizer.exe ydr-optimize "prop.ydr" "prop_textures_optimized.ydr" 128
```

YDR processing detects Legacy/Enhanced from the RSC resource version, writes in the same edition, re-opens the output and validates LOD/model structure, shader/material texture references and embedded texture data.

## Existing tools retained

### Texture Optimizer

- Batch optimization of YTD resources inside RPF archives and nested RPF archives.
- Folder scans and individual RPF selection.

### YTD Tools

- Inspect texture names, dimensions, formats, mip levels and data sizes.
- Export YTD textures as DDS and PNG.
- Optimize standalone YTD files or YTD resources read from RPF.

### RPF Tools

- List archive entries, including nested archives.
- Extract a selected entry or extract archive contents.
- Replace a YTD resource inside an RPF archive and verify the rebuilt archive.

### HI Cleaner

- Scans RPF archives, including nested archives.
- Removes only matching YTD resources whose names end in `+hi.ytd`, `+hidr.ytd` or `+hifr.ytd`.
- Supports preview/dry-run mode, folder scans and selecting individual RPF files.
- Does not replace model High LOD geometry. Use the separate High-to-Medium option in All-in-One for that operation.

## Build on Windows

### Requirements

- Windows 10 or newer recommended.
- C++20 compiler. The project has been built with GCC from MSYS2 UCRT64.
- CMake 3.20 or newer.
- Ninja and Git.

Install CMake, Ninja, GCC and Git in MSYS2 **UCRT64**. From the project root, configure and build:

```powershell
cmake -S . -B build-ydr -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-ydr --parallel 2
```

If RageKit has already been downloaded or extracted locally, pass its source path to CMake to avoid another network fetch. Example:

```powershell
$ragekit = (Resolve-Path .\ragekit-0.3.1).Path
cmake -S . -B build-ydr -G Ninja -DCMAKE_BUILD_TYPE=Release "-DFETCHCONTENT_SOURCE_DIR_RAGEKIT=$ragekit"
cmake --build build-ydr --parallel 2
```

Executables are placed in `build-ydr/bin`:

- `GTA5OptimizerGUI.exe` — native Windows GUI.
- `GTA5Optimizer.exe` — CLI backend used by the GUI and available separately.
- `rk.exe` — RageKit command-line tool.

Keep `GTA5Optimizer.exe` next to `GTA5OptimizerGUI.exe`; the GUI launches the backend from that directory.

## Notes and limitations

- The GUI is a native Win32 application and is only built on Windows.
- `.ydd` and `.yft` are not included in the current unified workflow.
- RPF rebuild behavior can depend on archive encryption, nested archive structure, game edition and resource format. Unsupported or unsafe cases are reported instead of being silently accepted.
- Resizing textures changes visual detail. Review decals, alpha edges, normal maps, materials and model appearance in OpenIV and in GTA V.
- A successful file round-trip check confirms structural properties readable by RageKit; it does not replace visual and in-game testing.

## Third-party dependency

At configure time, CMake fetches [ragekit](https://github.com/RatPrez/ragekit) at the pinned tag `v0.3.1`. RageKit is distributed under the MIT License; see its upstream repository and `THIRD_PARTY_NOTICES.md` for notices.

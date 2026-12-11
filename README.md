
# PvZ-Replanted-Decompile-High-Quality-Weed
A pvz replanted decompile optimized for modding
Everything is inside \decompile\

## Game facts

| Item | Value |
| --- | --- |
| Title | Plants vs. Zombies Replanted (PopCap Games) |
| Engine | Unity 6000.0.52f1 |
| Backend | IL2CPP, Windows x64 |
| Metadata version | 31 (Unity 6 layout, "31.1" code registration) |
| Main game code | `Assembly-CSharp.dll`  |
| Asset export | `assets_project/ExportedProject` |

Size on disk: code 50 MB, metadata dump 250 MB, assemblies 59 MB, assets 2.7 GB (15,643 files).

## How it was made

1. `Il2CppDumper 6.7.46` parsed `GameAssembly.dll` + `Replanted_Data/il2cpp_data/Metadata/global-metadata.dat`
   and wrote `dump.cs`, `il2cpp.h`, `script.json`, `stringliteral.json` and the stub DLLs.
2. A Cpp2IL build that reads metadata v31 re-ran the analysis on `GameAssembly.dll` with
   `--experimental-enable-il-to-assembly-please --throw-safety-out-the-window`
   and wrote DLLs with IL bodies to `assemblies/il2cpp_restored/`.
   Recovery result: **7,333 of 7,985 methods (91.8 %)**. Methods that failed contain
   `throw new Cpp2IlInjected.AnalysisFailedException(...)` and a `//IL_xxxx:` comment
   that marks the bad instruction, so use `dump.cs` RVA for those.
3. `ilspycmd 8.2` (ILSpy) decompiled those DLLs to the C# projects in `src/`.
4. Assets came from the existing AssetRipper export of the game (folder
   `AssetRipper_export_20260705_013220` in the game root, copied here).
5. `tools/prepare_solution.py` and `tools/repair_assembly.py` fixed the C# so it parses and
   the projects build. See "How to build" for the result.

Unity engine assemblies (`UnityEngine.*`, `System.*`, `mscorlib`) were not turned into
source, because that code is the stock Unity runtime, not the game. Their DLLs are in
`assemblies/il2cpp_restored/` if you need references.

## Files to keep

`dump.cs` and `script.json` are the ground truth for names, offsets and addresses.
The C# in `src/` is a readable view of the same data.

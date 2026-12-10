---
name: skyrim-nif
description: >-
  Inspect or carefully edit Skyrim NIF meshes. Use for texture paths, shader
  issues, VR-critical skeleton nodes, or geometry problems.
---
# NIF meshes

Read first (`list-textures`, `list-strings`, `shader-info`, or NifSkope). Ask before any write. Stage a copy, SHA-256, back up the live file, and re-hash after. Only the Installer bot writes to the PC. Never write into `Data/` directly.

## VR-critical
- **PreWEAPON and PreSHIELD skeleton nodes can CTD in VR.** The engine does a text-contains search for WEAPON/SHIELD and can match the `Pre` prefix. Check node names and rename or remove the prefix only with the owner's go.
- Custom-skeleton VR users often need the XP32 first-person skeleton CTD bugfix (install through the mod manager).

## Tooling notes
This kit does not bundle AutoMod, PyFFI scripts, or Blender add-ons. If those tools are already on the box or PC, use them read-only first.
- AutoMod's `nif` commands cover texture, string and shader work only. They cannot inspect Havok collision (`bhk*`) blocks; use NifSkope or a purpose-built parser for collision.
- PyFFI is for LE `NiTriShape` geometry only. It cannot read SSE `BSTriShape`, and it must not be used to author animation controllers (the file passes PyFFI's own readback and still CTDs the game). Always load an existing valid NIF; building from a fresh `NifFormat.Data()` corrupts the header string table.
- PyNifly reads and writes SSE `BSTriShape` and authors animation/controller blocks correctly. Use the version the toolkit pins and re-verify before adopting a newer one.

## Validate before in-game testing
A crash to desktop should be caught in tooling, not in the headset. In order: (1) parse with PyNifly, an independent and stricter parser, and check the specific subsystem you edited (a geometry-only read passes even when the animation stack is malformed); (2) render to an image if a headless renderer is available; (3) open it in NifSkope; (4) compare the block layout against a NIF known to work in game. Blender shares the nifly library, so it is not an independent parser. PyFFI's own readback is not a valid gate.

A successful parse is not a visual confirmation. Ask the owner to look at the result in game or in NifSkope.

## BodySlide and Outfit Studio (body and outfit meshes)
A BodySlide batch build writes into its settings' output path, or into the game's `Data` folder when none is set, so it lands over the owner's mods with no record. **Always build into a scratch folder**, then have the owner install that folder as a mod in their mod manager:

```
"<BodySlide folder>/BodySlide x64.exe" --groupbuild "<Group>" --preset "<Preset>" --targetdir "<scratch folder>" --quiet
```

- `--groupbuild` takes a comma-separated list in exact case; `--build <outfits>` and `--filter <text>` also start a batch build and exit; `--trimorphs` adds tri morphs; `--quiet` shows no dialogs (failures go only to BodySlide's log, so read it).
- Never run a batch build with no `--targetdir`, or one that resolves into `Data`, the settings folder, or the mod manager's folders. (WingedGuardian toolkit 4.3.0 refuses these with its S-BODYSLIDE-BUILD guard; this kit follows the same rule.) BodySlide's own folder (`CalienteTools/BodySlide`) is a fine target.
- Outfit Studio can run an MCP server (`OutfitStudio --mcp`, loopback port 47823) that has no folder limits of its own. Treat any call that is not a read as a write: do not give it a path inside `Data`, the settings folder or the mod manager's folders, or a relative path whose `..` leaves BodySlide's folder. Loading from `Data` or a mod is fine; save and export into a scratch folder or BodySlide's own folder instead. The toolkit's tool-name list for that server has not been checked against a real server, so read each tool's description before calling it.
- Presets and meshes the owner installed are theirs; do not copy or redistribute them outside their machine.

Attribution: VR-critical and tooling notes, and the BodySlide / Outfit Studio guidance, follow WingedGuardian Skyrim AI Assistant Toolkit v4.4.4 NIF skill docs (MIT; BodySlide section added upstream in 4.3.0). Not bundled as tools.

# FL Bridge — releases

*[Українською](README.uk.md)*

This repository contains **only the built `FLBridge.jar`** (a release may also carry the
`FLCore.jar` and `FLCosmetics.jar` core mods built alongside it). There's no source code here.

Part of [Nyxilum](https://github.com/Faneraiy14/portfolio/blob/main/NYXILUM.md), my personal software brand.

## What it is

FL Bridge is the entry point of the FL Loader mod loader. It replaces the
normal Minecraft launch: it spins up its own class loader, hooks in mods,
and only then hands control over to the game.

No need to download it manually — [FL Launcher](https://github.com/Faneraiy14/fl-launcher)
grabs `FLBridge.jar` from the latest release itself, puts it in `fl-bridge/`
within its own folder, and updates it whenever a newer version comes out.

## Versions

The release tag matches the bridge's version (e.g. `v3.0.3`). The launcher
stores the installed version in `version.txt` next to the `.jar` and checks
it against the latest release.

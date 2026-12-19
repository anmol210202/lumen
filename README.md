<div align="center">
  <img src="res/moon.png" width="76" alt="Lumen">
  <h1>Lumen</h1>
  <p>
    <a href="https://github.com/anmol210202/lumen/releases/latest"><img src="https://img.shields.io/github/v/release/anmol210202/lumen?style=flat-square&amp;label=version&amp;color=2563eb" alt="version"></a>
    <a href="https://github.com/anmol210202/lumen/releases/latest"><img src="https://img.shields.io/badge/platform-Linux%20(x86__64)-2ECF5F?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="platform"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-64748b?style=flat-square" alt="license"></a>
  </p>
</div>

A lightweight, standalone sidecar bridge for [slsteam-moon](https://github.com/anmol210202/slsteam-moon) and [luatools-moon](https://github.com/anmol210202/luatools-moon). Ships as a single static binary that injects the LuaTools frontend and extends the Steam client with an integrated settings interface, per-game fixes menu, manifest and update management, CloudRedirect controls, and Millennium-compatible theme support.

This is the community fork of [swwayps/lumen](https://github.com/swwayps/lumen). Component update checks in Lumen route to `anmol210202` fork releases only and never fall back to upstream's jsDelivr manifest. It tracks upstream v3.2 (SteamUI ES modules/gamepad support, preload lifecycle fixes, menu/theme layout fixes) while keeping the fork release workflow and update routing.

## Install

Lumen is installed and managed automatically by [anmol210202/luatools-moon](https://github.com/anmol210202/luatools-moon). Prebuilt archives are also available on the [releases page](https://github.com/anmol210202/lumen/releases/latest).

## Build

Build a portable binary (`x86_64`, `glibc >= 2.34`) using Podman or Docker:

```bash
scripts/_build-portable.sh
scripts/package.sh
```

Run the test suite:

```bash
bash tools/test_cli.sh
LUMEN_LUA_DIR=lua ./bin/lumen --test tools/test_inject.lua
node tools/test_menu_anchor.js
```

## Credits

- [Millennium](https://github.com/SteamClientHomebrew/Millennium) — theme format reference and integration with the [Steambrew](https://steambrew.app) theme store.
- [CloudRedirect](https://github.com/crghofficial/cloudredirect) by Selectively11 — cloud saves backend managed through Lumen Settings.

## Support

Open an issue in this fork: https://github.com/anmol210202/lumen/issues

Upstream project: https://github.com/swwayps/lumen

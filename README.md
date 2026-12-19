# furrvi-VDK

VODKA build used by the [FurrVI launcher](https://github.com/furrVIco/furrVI-launcher) as the **VODKA** card.

Releases on this repository are consumed by the launcher's VODKA card. The launcher picks the release asset whose
name contains `vodka-win64` and ends in `.zip` (`vodka-win64.zip`), unpacks it, and starts
`vodka.exe run <game> --execute --console <console> ...`. The release tag is the version the card shows
(`v0.8.1` → `0.8.1`), which must match the versions in `VODKA_MENU_VERSIONS` for the FurrVI menu build.

The latest `vodka-win64.zip` includes `D3D12/D3D12Core.dll` (Agility SDK 1.620.2) beside `vodka.exe`.

The `furrVI-vodka-menu-0.8.1.zip` asset is FurrVI's menu build of the game exe for that VODKA version.

This repository is published by furrVIco; VODKA is made by skuza and the larp contributors.

# 3D Skin Layers for LeviLauncher Android

Turn the flat outer layer of your Minecraft Bedrock skin into 3D pixels. Hats, jackets, sleeves, and pants gain real depth without changing the base skin texture. This native Android port adapts the voxel algorithm from [3d Skin Layers](https://github.com/tr7zw/3d-skin-layers) by tr7zw.

> **Compatibility:** The A&S Face Expression Pack is not supported yet.

## Features

- **3D skin layers:** Works with standard Steve and Alex skin layouts, including 64×64, 128×128, and 256×256 skins.
- **Skin packs:** Supports compatible installed skin packs, Marketplace skins, and some Character Creator (Persona) skins. Custom geometry can keep its cosmetics; unsupported parts may stay flat.
- **First-person and inventory views:** Toggle 3D sleeves in first person and 3D layers on the inventory character preview.
- **Visibility and performance:** Set a distance limit, switch to flat layers under armor, or choose presets such as Subtle, Bold, Armor Friendly, and Performance.

## Requirements and compatibility

| Item | v1.6.0 target |
| --- | --- |
| Platform | Android ARM64 (`arm64-v8a`) |
| Launcher | LeviLauncher Android 1.7.3 with Preloader |
| Minecraft Bedrock | 1.26.70.3 and 1.26.66.1 |

The mod checks the exact game build before activating. On unrecognized builds, rendering stays vanilla. The uploaded package and its ARM64 library were checked offline; this README does not claim on-device testing for v1.6.0.

## Installation

1. Download `3DSkinLayers_1.6.0.levipack` from the [GitHub release](https://github.com/RealBatu20/3DSkinLayers-LL-Android/releases).
2. Open the file with LeviLauncher, or import it from the launcher’s mod manager.
3. Enable **3D Skin Layers** and start a compatible Minecraft build.

The dedicated Levi Mod Menu page is hidden in this build. Change settings in the launcher’s config editor or in the mod’s `config/config.json`.

## When a skin stays flat

Some custom skin geometry cannot be converted. Check `skins_report.txt` in the mod’s data folder for the reason. When reporting a problem, include your exact Minecraft and LeviLauncher versions and the relevant lines from the report or the `3D Skin Layers` log.

## Credits and license

Original voxel algorithm by **tr7zw**. The port is distributed under the **tr7zw Protective License**, which includes a non-commercial condition. The package and source archive include license information.

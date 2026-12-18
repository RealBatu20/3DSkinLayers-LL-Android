# 3D Skin Layers for LeviLauncher Android

## Introduction

3D Skin Layers adds depth to the outer layer of player skins in Minecraft Bedrock on Android. It turns the painted pixels on hats, jackets, sleeves, and pant legs into raised geometry while leaving the base skin texture intact. This native port adapts the voxel algorithm from [3d Skin Layers by tr7zw](https://github.com/tr7zw/3d-skin-layers) for [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android).

## What's new in v1.8.1

- Fixed the LeviMC Install button: the corrected catalog package has a root manifest and a new download URL, so the launcher can fetch it instead of reusing the cached v1.8.0 archive. The native library is unchanged.

## From v1.8.0

- Added support for **Minecraft Bedrock 1.26.71.1** with **LeviLauncher Android 1.7.8**.
- Actions & Stuff Face Expressions support and all existing 3D skin layer features are retained.

## From v1.7.0

- **Actions & Stuff Face Expressions are now supported.** Compatible expression skins keep their animated blinks, eye movements, and eyebrows while their outer skin layers render in 3D.
- 3D layers now follow the parts the game or a pack hides, preventing floating sleeves, jackets, and other layers in views that hide those parts.

## Make a skin with animated eyes

Use a compatible Actions & Stuff Expressions skin, or follow [Oreville Studios’ official Expressions guide](https://guides.orevillestudios.com/actions-and-stuff-expressions) to draw your own blink frames, eye movement, and eyebrows. Enable Actions & Stuff and equip your expression-ready skin. 3D Skin Layers preserves the animations; it does not add them to ordinary skins or include Actions & Stuff itself. Persona and premium Marketplace skins that Actions & Stuff does not animate remain unaffected by this feature.

## Showcase

See the **Gallery** tab on [LeviMC Resources](https://levimc.org/mods/github.com/RealBatu20/3DSkinLayers-LL-Android/?tab=gallery) for the v1.7.0 gameplay clip.

## Features

- **3D outer layers:** Adds depth to the head, body, arms, and legs on standard Steve and Alex layouts, including 64×64, 128×128, and 256×256 skins.
- **Skin-pack support:** Works with compatible installed skin packs, Marketplace skins, and some Character Creator (Persona) skins. Unsupported custom parts may stay flat.
- **First-person sleeves:** Toggle 3D sleeves in the first-person view.
- **Inventory preview:** Toggle 3D layers on the inventory character preview.
- **Visibility and performance:** Set a render distance, switch to flat layers under armor, or choose the Subtle, Bold, Armor Friendly, or Performance preset.

## System Requirements

| Requirement | v1.8.1 |
| --- | --- |
| Platform | Android, 64-bit ARM (`arm64-v8a`) |
| Launcher | LeviLauncher Android 1.7.8 with Preloader |
| Minecraft Bedrock targets | 1.26.71.1 and 1.26.70.3 |

This release targets the 1.26.7x series in the launcher, but native support is checked against specific game builds. Unrecognized builds keep vanilla rendering. For Minecraft 1.26.66.1, use the [v1.7.0 release](https://github.com/RealBatu20/3DSkinLayers-LL-Android/releases/tag/v1.7.0).

## Installation

1. Install [LeviLauncher Android](https://github.com/LiteLDev/LeviLauncher-Android/releases).
2. For manual installation, download [`3DSkinLayers_1.8.0.levipack`](https://github.com/RealBatu20/3DSkinLayers-LL-Android/releases/download/v1.8.0/3DSkinLayers_1.8.0.levipack) and import it in the launcher’s mod manager. The [v1.8.1 release](https://github.com/RealBatu20/3DSkinLayers-LL-Android/releases/tag/v1.8.1) provides the `.mcmod` package for LeviMC Resources.
3. Enable **3D Skin Layers**, then launch a supported Minecraft version through LeviLauncher.

## Configuration

The dedicated Levi Mod Menu page remains hidden in v1.8.0. Use the launcher’s config editor or edit the mod’s `config/config.json` to change presets, view toggles, and visibility settings.

## Development Setup

Download `3DSkinLayers_1.8.0_src.zip` from the [v1.8.0 release](https://github.com/RealBatu20/3DSkinLayers-LL-Android/releases/tag/v1.8.0). The archive includes the source, build instructions, and license information.

## Credits & Acknowledgements

- **tr7zw**: Original [3d Skin Layers](https://github.com/tr7zw/3d-skin-layers) voxel algorithm.
- **RealBatu20**: Android port for LeviLauncher.

## Contact & Troubleshooting

If a skin stays flat, check `skins_report.txt` in the mod’s data folder. Custom skin geometry may not support voxel layers. When [opening an issue](https://github.com/RealBatu20/3DSkinLayers-LL-Android/issues), include your Minecraft and LeviLauncher versions, the type of skin you’re using, and the relevant lines from the report or the 3D Skin Layers log.

## License

The port is distributed under the **tr7zw Protective License**, which includes a non-commercial condition. See the license information bundled with the release package and source archive.

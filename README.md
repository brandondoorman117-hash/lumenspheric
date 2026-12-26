<img src="icon.png" width="128" align="right">

# LumenSpheric

**A ray-traced atmospheric overhaul for Minecraft.** Real-time ray-traced light, living weather, wind, wildlife and soundscapes, built on Minecraft's own Vulkan renderer. No Iris, no shader pack.

> **Beta.** Tested so far on an NVIDIA RTX 3080 (Linux, and Windows under Wine). Reports from other GPUs, especially AMD, Intel and Windows with NVIDIA, are very welcome.

## Light

- Ray-traced sun, moon and block-light shadows; stained glass and clear ice cast coloured light
- Global illumination, with optional multi-bounce **Path Tracing**
- Reflections on water, ice, metals and polished blocks, driven by each material's roughness
- Subsurface glow in backlit leaves, snow, slime, honey and wax
- Materials for vanilla's own textures: metals, gems, ores, wet stone and more

## Sky and air

- Volumetric clouds that drift, build into storms and part as you fly through them
- Fog, mist and light shafts; aurora on cold nights; rainbows after rain; shooting stars
- A sky that reflects in water and on glass

## Weather and nature

- Rain, storms, snow, blizzards and sandstorms by biome, with puddles, wet surfaces, snow cover, frost and footprints
- Wind that sways plants, leaves and lanterns, and carries spindrift and seed fluff
- Falling leaves and petals, fireflies, butterflies, dust in the light, smoke and mist

## Sound

- Real recorded ambience that crossfades with the weather and the place: wind, rain on leaves, roofs and glass, surf, streams, caves
- Birds, owls and crickets around you, and thunder delayed by distance

## The Nether and the End

- A Nether glow and haze tinted by biome, embers and ash, heat shimmer over lava
- A haze of its own for the End
- In the deep dark, fog from floor to roof that thickens when a warden is near

## Performance

- **NVIDIA DLSS**: Super Resolution, Ray Reconstruction, and Frame Generation on RTX 40 series and newer
- **AMD FSR 3.1**: upscaling and Frame Generation on any GPU
- Quality presets from Low to Dream, and **every effect has its own switch** (Video Settings → LumenSpheric Settings)

## Requirements

- Minecraft **26.4 or 26.4.1**, **Fabric Loader** 0.20.1+, **Fabric API**, **Java 25**
- **Windows 10/11 or Linux** (x86-64); macOS has no Vulkan ray tracing
- A GPU with **hardware ray tracing**: NVIDIA RTX 20 series or newer, AMD Radeon RX 6000 or newer, or Intel Arc. Without it the mod still runs, with shadow maps and screen-space light and reflections instead.
- Graphics API set to **Default** or **Prefer Vulkan** (LumenSpheric makes Default try Vulkan first)

## First launch

The shaders compile once, in the background from the title screen on, which takes **2–6 minutes**. If a world opens before they're done, its loading screen says **Preparing Shaders**. After that they're cached and load in about a second.

## Known issues

- Not compatible with other rendering mods such as Sodium or Iris.
- Only tested on one NVIDIA GPU so far.

## Download

Not out yet: LumenSpheric will be released on CurseForge, and the link will be here.

## Reporting issues

Open an issue here with:
- what you saw (a screenshot helps), where, and what you did just before;
- a bug report zip: in game, open **LumenSpheric Settings** (from the pause menu), scroll down to **Help** and press **Create Bug Report**. **Open Bug Report Folder** shows you the file. It holds your GPU and driver, settings, mods, logs and the latest crash. Your player name, computer user name and IP addresses are taken out, but have a look through it before you post it.

If the game won't start, attach these from your game folder instead: `logs/latest.log`, the newest file in `crash-reports`, and any `hs_err_pid*.log`. Say which GPU and driver version you have, and whether you're on Windows or Linux. These files aren't cleaned, so check them for private details first.

## Licence

© 2026 ClassyKM, all rights reserved; see [LICENSE](LICENSE). Free to use, and free to include unmodified in modpacks on any platform. Please don't re-upload modified versions. The source code is not public. NVIDIA DLSS and AMD FidelityFX FSR are included under their own licences.

*NVIDIA, DLSS and GeForce RTX are trademarks of NVIDIA Corporation. AMD and FidelityFX are trademarks of Advanced Micro Devices, Inc. Not an official Minecraft product; not approved by or associated with Mojang or Microsoft.*

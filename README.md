<img src="icon.png" width="128" align="right">

# LumenSpheric

A ray tracing and atmospheric mod with distant terrain for Minecraft, built on Vulkan. You don't need Iris or a shader pack.

Ray tracing can be turned off, and a regular shader takes its place. Cards without ray tracing use that one.

**This is a beta.** It has only been tested on an RTX 3080, on Linux and on Windows through Wine. It hasn't been tried on an AMD or Intel card, or on a real Windows PC. If you have one of those, please report how it runs, even if it runs fine.

## What's in it

- **Distant terrain.** You see 512 chunks out by default, and it goes up to 2048. In singleplayer, land you haven't visited is made from the world seed without touching your save. On a server you see the places you've already been, or all of it if you know the seed (`/lumenspheric seed`). It's off by default in the Nether and the End so it doesn't give away fortresses and end cities.
- **Path tracing.** Light bounces up to 4 times. It's off by default because it's heavy.
- **Clouds.** Flying through them leaves a hole that closes after about 15 seconds. There is a setting for blocky, vanilla style clouds.
- **Weather.** Deserts get sandstorms and cold biomes get blizzards. Storm clouds flash from inside. In singleplayer, you can see a storm building before the rain starts. In heavy rain, water drips off roofs and runs down walls. Snow builds up on the ground and on trees, and strong wind shakes it off the branches. There can be a rainbow after rain.
- **Night sky.** Cold, clear nights can have northern lights. In cold places, thin blue clouds sometimes glow after sunset. Now and then there's a meteor shower or a lunar eclipse.
- **Explosions and fireworks.** A blast flattens the grass around it for a moment and leaves dust hanging in the air. Fireworks light up the clouds and leave smoke that drifts with the wind.
- **Sulfur springs.** Steam hangs over the water. In singleplayer, you hear a rumble a few seconds before a geyser erupts.
- **Footprints.** You and mobs leave prints in snow and sand, and they slowly fill back in. Wet feet leave marks on stone and wood until they dry.
- **Caves.** Lush, dripstone and ice caves each have their own look. Amethyst rings when you walk near it, and the echo depends on how big the cave is.
- **The deep dark.** When a sculk sensor picks up a noise, a glow runs through the sculk to the sensor, then on to the shrieker if it wakes one. If you made the noise, the sculk's heartbeat gets loud and fast for about 20 seconds.
- **The Nether.** Each biome has its own haze. Soul sand glows blue where you step.
- **The End.** The sky moves, and there are silent flashes far down in the void.
- **Sound.** Wind, rain, waves, birds, owls and caves use real recordings. Rain sounds different on leaves, roofs, glass and metal. Sounds behind a wall are dull until you open a door or come round the corner.
- **Resource packs.** labPBR packs work, and so do Bedrock's ray tracing packs (.mcpack).
- **HDR.** For screens that have it. It hasn't been tried on one yet.

Every effect has its own switch in Video Settings → LumenSpheric Settings. The Shaders switch at the top turns off all the visual ones at once.

## Frame rate

- Turning ray tracing off helps the most. There are also presets from Low to Dream.
- DLSS and FSR 3.1 upscaling are included, and DLSS Ray Reconstruction for RTX cards.
- Frame generation is off by default. It goes from 2x to 6x, and Auto fits it to your screen. FSR 3.1 does that on other cards too. The DLSS one needs an RTX 40 series card, or a 50 series one to go past 2x, and hasn't been tested on either yet.

## What you need

- Minecraft **26.4 or 26.4.1**
- **Fabric Loader** 0.20.1 or newer, **Fabric API** and **Java 25**
- **Windows 10/11 or Linux**, 64-bit. macOS isn't supported.
- For ray tracing: NVIDIA RTX 20 series or newer, AMD RX 6000 or newer, or Intel Arc
- Graphics API set to **Default** or **Prefer Vulkan**

## The first launch is slow

The shaders have to compile once. It starts at the title screen and took 2 to 7 minutes in testing. If you open a world before it's done, the loading screen says **Preparing Shaders**. After that it takes about a second.

## Known issues

- Doesn't work with other rendering mods such as Sodium or Iris.

## Download

Get it on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/lumenspheric). What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Found a bug?

Open an issue here with:
- what you saw (a screenshot helps), where, and what you did just before;
- a bug report zip: in game, open **LumenSpheric Settings** (from the pause menu), scroll down to **Help** and press **Create Bug Report**. **Open Bug Report Folder** shows you the file. It holds your GPU and driver, settings, mods, logs and the latest crash. Your player name, computer user name and IP addresses are taken out, but have a look through it before you post it.

If the game won't start, attach these from your game folder instead: `logs/latest.log`, the newest file in `crash-reports`, and any `hs_err_pid*.log`. Say which GPU and driver version you have, and whether you're on Windows or Linux. These files aren't cleaned, so check them for private details first.

## Licence

© 2026 ClassyKM, all rights reserved; see [LICENSE](LICENSE). Free to use, and you can put it in any modpack as long as it's unmodified. Please don't re-upload modified versions. The source code is not public. NVIDIA DLSS and AMD FidelityFX FSR are included under their own licences.

*NVIDIA, DLSS and GeForce RTX are trademarks of NVIDIA Corporation. AMD and FidelityFX are trademarks of Advanced Micro Devices, Inc. Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.*

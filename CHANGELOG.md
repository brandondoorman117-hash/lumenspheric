# Release notes

## 0.1.0-beta.6 (2026-12-28)

**Fixed**

- The Warden's heart, mouth and claws no longer turn into black patches in the fog of the Deep Dark. This happened with ray tracing on or off.
- Breezes, slimes and other see-through mobs and items no longer look like dark shapes in fog. Glowing eyes, like a spider's, sit in the fog too.

## 0.1.0-beta.5 (2026-12-28)

**New**

- Mobs, players, chests and dropped items now show in ray traced reflections, even the ones behind you. Light that bounces off them picks up their color.
- In first person you cast a shadow and can see yourself in water.
- Frame generation goes up to 6x. Auto picks the number that fits your screen's refresh rate. With FSR 3.1 it isn't limited to one brand of card. The DLSS one needs an RTX 50 series card to go past 2x.
- HDR output, in Upscaling & Display. It needs a screen and system with HDR turned on. I could only check it on a normal screen, so please report how it looks on yours.
- Resource packs made for Bedrock's ray tracing work. Put the .mcpack file in your resourcepacks folder and turn it on like any other pack. Only its block textures are used.

**Changed**

- Generated frames are spaced more evenly, so 2x looks smoother.

The first launch after updating is slow because the shaders have to compile again. Your settings are kept.

## 0.1.0-beta.4 (2026-12-28)

**Changed**

- Vanilla Style Clouds now replace all the realistic clouds. You get one flat layer of blocky clouds, without the thin high streaks, the smooth clouds on peaks or the glowing night clouds. Rain and storms still change them.

## 0.1.0-beta.3 (2026-12-28)

**Fixed**

- Thick storm clouds no longer have stripes on their dark side, in Vanilla Style too.
- Frozen lakes and rivers no longer show through clouds as blue streaks.
- A thin line no longer crosses the sea where one chunk loaded before the next.
- With ray tracing off, sculk glows. The veins between the blocks still need ray tracing.
- With ray tracing off, the jagged line between shaded and open water is gone, and so is the one at the edge of the screen.

## 0.1.0-beta.2 (2026-12-28)

**Faster**

- Ray tracing runs 15 to 41% faster. On an RTX 3080 at 1080p with path tracing on, DLSS on Performance and frame generation off, a forest went from 63 to 89 fps, an ice field from 91 to 105, a cave from 98 to 116 and a hilltop view from 107 to 134.
- The frame rate drops less while new land loads: 79 fps in the same test, up from 55.
- Path tracing turns on right away. It used to compile for about two minutes first.
- New setting: Fast Leaves. It speeds up ray tracing through leaves and plants a little. It's on by default if your card supports it.

**Fixed**

- Ice in dark caves glowed blue, with bright streaks on it.

**Fixed (with ray tracing off)**

- Water near you could disappear after you travelled far.
- Water in caves glowed bright blue.
- Water under trees had flat blue patches.
- Fog in the deep dark hid the floor.
- Sunbeams came through packed and blue ice into the caves below.

**Known issues (with ray tracing off)**

- A thin jagged line can show where shaded water meets open water.
- Sculk doesn't glow.

The first launch after updating is slow because the shaders have to compile again. Your settings are kept.

# Release notes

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

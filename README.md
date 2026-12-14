# LumiFix

**GTA VI on PC · Vodka · Indoor lighting flicker and a black band at the bottom of the screen**

[简体中文](README.zh-CN.md) · [Source patch](LumiFix.patch) · [Build and undo](BUILD.md)

> I tried this on one PC. It worked in my test scene. If you see the same symptoms, it may be worth trying, but I can’t guarantee a fix on your setup.

In a convenience store, the shadows around the products kept disappearing and coming back even with the camera still. Switching global illumination (GI) to Ultra stopped that flicker, but a dark band covered the floor at the bottom of the screen. I couldn’t reproduce the band outdoors.

**What worked for me** was keeping **3840×2160 output**, setting **GI to Ultra** and using **DLSS at 70.4%**. Vodka rounded that to **2704×1520 internally**. The stock Ultra grid stayed at `8 × 1`. Both problems disappeared in that store.

## Try it

1. Note your current settings. Keep 4K output and the rest of your settings unchanged. Close the game between tests.
2. **With stock Vodka**, try **DLSS Quality** and **Global illumination quality → Ultra**. This gives 2560×1440 internally at 4K. It’s a quick comparison that needs no rebuild. I haven’t verified that it gives the same result.
3. **For the exact scale**, [build with LumiFix](BUILD.md) and choose **DLSS → Quality Plus** with **Ultra GI**. Leave **LumiFix adaptive GI grid** off. Check the render size on the overlay.
4. Return to the same shelf. Hold the camera still, look down at the floor, then step outside. If the image gets worse, restore your previous settings and restart.

## What I saw at 4K

| Internal render size | GI | Grid pair | Result in my store scene |
| --- | --- | --- | --- |
| 2960×1664 | High | Stock | Flicker, clear floor |
| 2960×1664 | Ultra | Stock `8 × 1` | Steady shelves, black band indoors |
| 2960×1664 | Ultra | Experimental `16 × 1` | Band gone, some flicker remained |
| **2704×1520** | **Ultra** | **Stock `8 × 1`** | **No visible flicker or band** |

Windows PC, RTX 5090 32 GB, custom Vodka v0.7.0 build, Series X profile, game build 1.0.2.1, DLSS with ray reconstruction and 3× frame generation. The public patch was checked separately offline. Other GPUs, profiles and scenes may behave differently.

### Before only

**This original screenshot shows only the black band before the workaround.** Look across the bottom edge behind the character’s feet. A still image can’t show flicker. I don’t have a matching after shot.

[![Before only. A black band obscures the store floor across the bottom of the screen.](docs/before-ultra-gi.png)](docs/before-ultra-gi.png)

## Why this might help

Following [Jaerin’s work on the lighting grid](https://github.com/skuza-oss/vodka/pull/1123), I tried counting cells using the first value as pixel spacing. At spacing 8, the estimated count falls from **370 × 208 = 76,960** to **338 × 190 = 64,220**. That crosses **65,535**, a possible threshold. The numbers fit this observation, but I haven’t confirmed an engine limit or established the root cause.

The optional adaptive grid tries wider spacing at higher counts. It can bring some flicker back. [Technical details and limits](BUILD.md#adaptive-grid).

## Credits

- **JokerXue** — scene selection, in-game testing, screenshot and tuning.
- **Iris (ChatGPT by OpenAI)** — code, offline checks and documentation assistance.
- Thanks to [Rekiex for the original report](https://github.com/skuza-oss/vodka/issues/764), [Jaerin for the grid observations](https://github.com/skuza-oss/vodka/pull/1123#issuecomment-7660799592) and the [Vodka and larp contributors](https://github.com/skuza-oss/vodka#license-and-credits).

Independent, unofficial PC experiment. The source patch is [GPL-3.0-or-later](LICENSE). The gameplay screenshot is separate from the code license. Game content belongs to its respective rights holders.

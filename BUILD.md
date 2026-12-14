# Building LumiFix on Windows

[Back to the field report](README.md) · [中文](README.zh-CN.md)

The [patch](LumiFix.patch) contains six Rust file changes. This repository ships source only. Start in an empty working folder and keep your working installation and settings backed up.

## Apply and build

Follow [Vodka’s Windows build prerequisites](https://github.com/skuza-oss/vodka/tree/v0.7.1#build-from-source), including those for its launcher. In PowerShell, use a fresh checkout so the launcher and runtime both know the new choices.

```powershell
git clone https://github.com/bunniejin-joker/LumiFix.git
git clone --depth 1 --branch v0.7.1 https://github.com/skuza-oss/vodka.git vodka-lumifix
Set-Location .\vodka-lumifix
git apply --check ..\LumiFix\LumiFix.patch
if ($LASTEXITCODE -ne 0) { throw "Patch check failed. Check the Vodka tag and checkout." }
git apply ..\LumiFix\LumiFix.patch
if ($LASTEXITCODE -ne 0) { throw "Patch did not apply." }
.\scripts\build-release.ps1 -AllowDirty
```

You can substitute `v0.7.0` for `v0.7.1`. The upstream packaging script writes to the checkout’s distribution folder. Extract the resulting package separately. Keep the original install available for rollback.

Set **Upscaler** to **DLSS**, **Upscaler mode** to **Quality Plus**, and **Global illumination quality** to **Ultra**. Leave **LumiFix adaptive GI grid** off. The F10 menu groups the first two settings under **Picture** and GI under **Untested**. Restart after configuring. The 2704×1520 figure assumes 3840×2160 output.

## Undo

Restore your original graphics choices, turn the adaptive option off, then exit and relaunch the original build. If both builds use the same settings folder, restore the settings backup if needed. The optional grid adjustment lives only in the running process.

To revert the source in the patched checkout, run the following before making other changes.

```powershell
git apply --reverse --check ..\LumiFix\LumiFix.patch
if ($LASTEXITCODE -ne 0) { throw "Check the working copy before reverting." }
git apply --reverse ..\LumiFix\LumiFix.patch
```

## Adaptive grid

**Experimental, off by default.** Quality Plus works independently of this option. The optional check uses the first settled output size and the selected DLSS scale at startup. With the option enabled, changes to GI, upscaler or scale wait for a restart.

- Only the verified Series X 1.0.2.1 image hash, an explicit DLSS selection and Ultra GI can trigger a change. The code skips the change if the internal render size is unavailable.
- Estimate grid cells as `ceil(width / pitch) × ceil(height / pitch)` using the internal size. The working budget of 65,535 is speculative.
- If pitch 8 exceeds the budget and pitch 16 fits, try replacing the stock Ultra pair `8 × 1` with `16 × 1` once in memory. A non-stock pair is left alone. Lower quality rows stay untouched. If neither pitch fits, the grid stays unchanged.
- A wider pitch may reduce the black band at the cost of less stable shadows. At 2704×1520 the option leaves the original pair alone. The test scene looked best with that pair.
- Other game builds and third-party render-pool overrides are unverified. The check does not track live changes to render size.

## Verification and provenance

Tested against [v0.7.0 at ad61e45](https://github.com/skuza-oss/vodka/commit/ad61e45734ef790fe2de3f16e425eb566e48fc2d) and [v0.7.1 at 0585b40](https://github.com/skuza-oss/vodka/commit/0585b4086b34ce767e0e2e16274ddab240ceba9a). The patch applied and reversed on both LF and CRLF checkouts. Both Windows debug runtime builds and the non-ignored app, game, GPU and HLE unit tests passed. The offline DLSS test ran separately on a compatible GPU against synthetic rows. Full release packaging and in-game testing of the standalone patch are still unverified.

```powershell
cargo test --locked -p larp --bin vodka lumifix:: -- --test-threads=1
# Optional, requires a working local DLSS runtime and DirectX dependencies
cargo test --locked -p larp --bin vodka lumifix::tests::offline_dlss -- --ignored --exact --test-threads=1
```

Changes by JokerXue with Iris (ChatGPT) on 2026-12-14, under [GPL-3.0-or-later](LICENSE). The patch modifies settings in `larp-game` and `larp-hle`, adds a size query in `larp-gpu`, and connects the new `lumifix.rs` module through `apps/larp/src/main.rs` and `hooks.rs`. Vodka and its dependencies retain their [upstream credits and licenses](https://github.com/skuza-oss/vodka/tree/v0.7.1#license-and-credits).

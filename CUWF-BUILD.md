# CUWF build — v0.8.1 branch

[English](CUWF-BUILD.md) · [简体中文](CUWF-BUILD.zh-CN.md)

This branch is a personal build of VODKA based on upstream **v0.8.1** (`da4549a`) with the
localization/input work from PR #4336 and a set of open upstream performance PRs merged in.
The F9 performance overlay header is labelled `VODKA-CUWF-Build` to distinguish this build
from upstream releases.

## Local changes

- **Chinese IME fix** — disables the IME and swallows IME window messages for the game
  window (`larp-hle`), so the composition box no longer appears over the game.
- **F10/F9 display-language switching** — ported `larp-core::i18n` and all 11 locale
  catalogs (English, Simplified/Traditional Chinese, German, French, Spanish, Italian,
  Polish, Brazilian Portuguese, Russian, Turkish) to the v0.8.x overlay, including the new
  `larp-overlay` text renderer with runtime CJK font fallback, `LARP_LANGUAGE` setting,
  language selection in the overlay and launcher, and translations for the new v0.8.0
  strings.
- **Review fixes** from PR #4336 (format-template escaping, selected-catalog lookup, UI
  text behavior in English).
- **F9 performance overlay branding** — header shows `VODKA-CUWF-Build`.
- **Rain Fix atmosphere sync** — when Rain Fix points a wet weather type at a rainy base type, it also replaces the type's `ModAtmosphere` hash (`W_MOD_atmos_Hipr` / `W_MOD_atmos_Clear` clear-sky modifiers) with the base type's value, so rain no longer falls under a sunny atmosphere. The original hash is restored atomically on weather changes, missions and when the fix is disabled.
- **Rain Fix precipitation sync** — shower weather types carrying `W_MOD_precip_60/80/100_rain` map to the RAIN base type, `HeavyRain` tags map to THUNDERSTORM and `40_rain` to DRIZZLE, and the falling-rain intensity follows the tag's 20–100 strength. Visible rain now matches the rain audio instead of leaving a faint 0.2 shower under full rain sound.

## Merged upstream PRs

| PR | Author | Content |
|---|---|---|
| #3688 | @hodenbaer | Trim unused mip textures after large streaming releases near the VRAM target |
| #3687 | @hodenbaer | Scale ray tracing instance table reserves and retire idle slab cursors |
| #3033 | @fantastic-candy | Skip guides for rejected Ray Reconstruction requests |
| #1666 | @hodenbaer | Release idle DLSS features before allocating replacements on mode changes |
| #3758 | @SlickAmogus | Place copy-slab slots under 64 KiB on 4 KiB pages with tight alignment (manually resolved against v0.8.1 `directslab`/`readback`) |
| #3819 | @MrHumanRebel | Cap streamed textures by size, automatically by the card's memory; launcher/overlay choices updated |
| #3896 | @subbon | Reduce commit pressure from uploaded texture pages and decoded blocks; `LARP_TEXTURE_PAGE_DECOMMIT=1` opt-in texture page decommit |
| #3427 | @fantastic-candy | Release idle mip read buffers under RAM pressure |
| #3020 | @fantastic-candy | Release idle GPU upload arenas under RAM pressure |

### Build-specific tuning

- `texture_detail` defaults to **Auto (by VRAM)** on tight-budget cards (< 7 GiB card
  budget caps streamed textures at 2048 px). It can still be changed in the overlay or
  launcher.
- Fixed a merge mismatch in `pager.rs` so `retire_pages` receives the accounted page count
  from the v0.8.1 `resting_small` path.
- `LARP_TEXTURE_PAGE_DECOMMIT=1` enables 64 KiB texture-only arena page decommit; it is off
  by default.
- Experiments that were tried and reverted are not part of this branch: 16 MiB texture pool
  blocks and a 16 MiB kept copy-slab slack/trim change (16 MiB blocks did not lower VRAM;
  aggressive heap trimming caused streaming stutter).

## Using this build on an existing VODKA v0.8.1 install

1. Close the game and the launcher.
2. Open your VODKA installation folder (the one containing `vodka.exe` and `vodka-launcher.exe`) and
   back up the original `vodka.exe` (for example rename it to `vodka.exe.stock-0.8.1.bak`).
3. Download `vodka-0.8.1-cuwf-build.exe` from the release and put it in the same folder.
   Either rename it to `vodka.exe` (the launcher uses the bundled `vodka.exe` by default), or keep
   its name and select it in the launcher under **Settings → Launcher → Folders → VODKA core**.
4. Leave `vodka-launcher.exe`, `shader-replace\`, `scripts\`, runtimes, `settings.ini`, saves and
   caches in place. Do not copy just the EXE into an empty folder: it needs the v0.8.1 installation
   files around it.
5. Start the launcher and press **Play**. The F9 overlay header should read `VODKA-CUWF-Build`.
   The first launch may take longer while shader/pipeline caches refresh; keep the cache.
6. Do not use the launcher's **Check for updates / Other versions** while running this build: it
   downloads the upstream core and replaces `vodka.exe`. To go back to stock v0.8.1, restore the
   backed-up `vodka.exe`.

Optional: set the user environment variable `LARP_TEXTURE_PAGE_DECOMMIT=1` to enable 64 KiB
texture-page decommit; remove it to disable. Verify the download with SHA-256
`32f8a5077ab590f49b84e6d15015f1095c52fb243172a7e87b15d662433da79f`.

## Notes

- PR #4336 (`feat/v0.8.1-ime-lang`) remains the clean upstreamable subset (IME + language
  work); this branch additionally contains the merged performance PRs and build-specific
  tuning above.
- No binaries, personal settings, caches or local paths are committed here.

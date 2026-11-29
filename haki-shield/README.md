# Haki Shield

Ad blocker for Chromium-based browsers. Built and tested in Brave. Version **1.9.6**.

The toolbar icon, popup and settings page now use the shared Haki brand: deep-violet-to-cyan gradient, dark cards and the small H⁴ mark. The shield glyph keeps the blocker identity while sharing the same tile, colours and small `4` as the other projects. Filtering logic is unchanged.

## What it blocks

- Network ads: 47 hand-written rules in `rules.json`.
- Web ads: 25,000 host rules in `universal.json`, converted from EasyList with the included converter. Twitch, TradingView, YouTube and Kleinanzeigen are excluded.
- Video ads: `playerads.json` blocks VAST requests and rejects foreign `video.src` swaps after a normal source has loaded.
- Twitch stream ads: hooks the blob worker, removes stitched ad segments, shortens pre-roll metadata and answers client-side (CSAI) ad decisions with an empty ad list.
- Banners: high-precision CSS for Twitch and TradingView.

`remote_control.php` is never blocked. It is part of Twitch stream control.

## Controls

The popup has independent switches for network ads, web ads, video ads and banners. It also shows blocked requests for the current site. Counters are saved locally and survive a browser restart; no URLs or history are stored. The options page has the same switches, active rule sets and a per-site exclusion list.

## Install

1. Open `chrome://extensions` or `brave://extensions`.
2. Enable developer mode.
3. Choose **Load unpacked** and select this folder.

No build step is needed to use the extension.

## Updating filters

`tools/update-easylist.mjs` checks EasyList once a week. On a change it backs up, rebuilds `universal.json`, validates the rulesets, bumps the version and writes to `logs/easylist-update.log`. Reload the unpacked extension after a version bump.

## Attribution

EasyList data is used under CC BY-SA 3.0. See `THIRD-PARTY.md`.

## License

MIT. See `LICENSE` in the repository root.

# Playthrough Ledger

A phone app for game playthroughs, so you don't miss anything. It starts with **Red Dead Redemption 2**:

- **Right now:** pick your chapter and see what you lose if you move on, what's due next chapter, and which collections are open.
- **Missables:** everything that can be permanently missed, grouped by when it's gone.
- **Collect:** legendary animals and fish, gunslingers, Algernon's exotics, dreamcatchers, dinosaur bones, rock carvings, cigarette cards and treasure hunts.
- **Search:** "What do I look for?" checks everything at once.

## Install on Android

1. Open the site in Chrome.
2. Tap the ⋮ menu → **Install app** (or **Add to Home screen**).
3. It opens full screen from its own icon and works offline.

## Your progress

Ticks are saved on the phone only. Open the game menu (tap the game title) → **Copy backup code** now and then, and keep the code somewhere safe. **Restore from code** brings it back.

## Files

- `index.html`: the whole app (guide data is the `GAME` object near the top of the script)
- `sw.js`: offline support. Bump `VERSION` when files change.
- `manifest.webmanifest` and `icons/`: what Android uses to install it

Guide details were gathered from community guides in December 2026. Items tagged "Guides vary" differ between sources, so trust the in-game map.

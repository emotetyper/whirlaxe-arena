# Whirlaxe Arena

A retro pixel-art survival game. You are Brannoch, the last axe-warden of Emberfall. Spin your axes, cut down demons, and fight through ten realms and face the Devil to take back the stolen Sunstone.

Plays in any browser, on desktop and phone. No build step and no dependencies.

## Features
- Auto-spinning axes. Temporary axe edges (fire, frost, storm, great blade) drop during waves.
- Stacking level-up upgrades and evolutions.
- 10 demon types with a new one every wave, plus a hand-designed boss with its own mechanics every 10 waves (10 bosses, then the Devil).
- 12 pixel-art biomes, a new huge map every 10 waves, up to wave 100.
- A story in five acts, with Emberfall relics hidden on every map.
- Towers, healing shrines and altars. Rift portals (about 50% of maps) lead to a three-round treasure dungeon with special run-long items.
- Original sound effects and music made in code (Web Audio), with a mute button.
- Touch controls with a floating joystick and a dash button. Installable as a PWA.

## Controls
- Desktop: WASD or arrow keys to move, Space to dash, P to pause.
- Phone: drag anywhere to move, tap DASH to dodge.

## Run it
Open `index.html` in a browser. To test the install and offline parts, serve the folder over https, or with a local server:

```
python3 -m http.server 8000
```

## Publish with GitHub Pages
In the repository settings, open Pages, choose "Deploy from a branch", pick `main` and the `/ (root)` folder. The game will be live at `https://<your-username>.github.io/<repo-name>/`. All paths are relative, so it works under that sub-path.

## Files
| File | What it is |
| --- | --- |
| `index.html`, `style.css`, `game.js` | the game |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | PWA install and offline support |
| `single-file/whirlaxe.html` | the whole game in one self-contained HTML file |

Tweak the game in `game.js`: `TYPES` (enemies), `BIOMES` (maps), `TR` (axe edges), `UP` and `EVO` (upgrades), `RELICS`, `ITEMS`, `MECH` (boss mechanics).

## Saves
Best wave and a checkpoint at the start of each 10-wave map are kept in the browser's localStorage.

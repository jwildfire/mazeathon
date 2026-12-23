# MazeAThon

A pocketful of shapes. Three curious mazes. Some very cute monsters.

**Play:** https://jwildfire.github.io/mazeathon/

Made by Ryan and the kids. Part of the [GameOn arcade](https://jwildfire.github.io/gameon/).

![MazeAThon](share.png)

## How to play

Collect the shapes, open the matching rooms, and find the way out of three mazes.

- Move with the **arrow keys**, **WASD**, or the on-screen arrows on a phone or tablet.
- **M** opens the explored map. **H** shows a short trail to a missing shape or the exit.
- **P** or **Escape** pauses. Switching tabs also pauses the game.
- Collect the circle, triangle, diamond, and star in each of the three sections. All twelve shapes are required to finish.
- Shape keys are reusable. Walk into a matching door to open its boost room. Collected shapes, open doors, and map discoveries survive a catch.
- X-ray, invulnerability, and speed start when you pick them up and last 14 seconds (up to 24 seconds when stacked). Map reveal uncovers the whole section. Boost rooms recharge after 30 seconds.
- Small monsters chase for 3.8 seconds after seeing you, then go home. Big monsters give a warning before a short attack. Walls block sight. A catch sends you back to the start of the section, with a short safety shield.
- Progress saves by itself in this browser. Continue from the title screen; starting fresh asks before replacing your adventure.
- Sound is off until you turn it on.

## Notes for builders

- No build step, server, internet connection, or downloaded assets. Open `index.html` straight from this folder.
- `world.js`: maze generation from a seed, collision, line of sight, monsters, boosts, progress, and save checks. It never touches the page.
- `game.js`: canvas art, camera, controls, dialogs, sound, and saves.
- `index.html`, `style.css`, `icon.svg`: the page around the game.
- Every new adventure makes three new mazes. `?seed=2026` gives the same mazes every time. Four boost rooms are scattered through each map; every key and the exit can be reached while the rooms are still locked.
- Save names start with `gameon.mazeathon.` in the browser. Keep them, so nobody loses an adventure.
- Rules test: `node --test world.test.cjs`.
- Browser test, a full playthrough with real key presses plus phone layouts: `node browser.test.cjs`. It needs [Playwright](https://playwright.dev) with Chromium; `NODE_PATH=/folder/node_modules` can point at a copy you already have. Add `--ui-only` to skip the long playthrough.
- `MazeAThon.inspect()` gives tests a read-only look at the game. It cannot change anything.

# Live events setup (GitHub Pages)

## One-time setup
1. On GitHub, create a new **public** repository named `lemon-updates`.
2. Upload `update.json` and `christmas-1.2.json` to it (Add file > Upload files).
3. Go to Settings > Pages. Under Source choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
4. After a minute your files are live at `https://YOUR-USERNAME.github.io/lemon-updates/update.json`. Open that address in a browser to check it shows the file.
5. In the game's `index.html` (inside the caproj, in CodeAssist), find this line and put in your real GitHub username:
   `const UPDATE_URL = 'https://YOUR-USERNAME.github.io/lemon-updates/update.json';`
6. Build the APK once. After this you never have to rebuild for an event.

## Adding or changing an event later
- Upload a new pack file (copy `christmas-1.2.json` and change it) to the repository.
- Add it to the `events` list in `update.json` with an `id`, the `pack` file name, a `start` date and an `end` date.
- Players get it within about 5 minutes if the game is open, or when they next open the game.
- To stop an event early, set `"enabled": false` or change its `end` date.

## What a pack can change
- `announcement`: the popup title, text and button.
- `bonusCash`: a one-time gift, given once per player.
- `weather`: sky and ground colours, light, snow or other particle mode, and an income or price multiplier.
- `hats`: a hat colour for the player and workers.
- `props`: decorations built from simple shapes. Each part is a list: `["b", w, h, d, color, x, y, z]` for a box, `["c", topRadius, bottomRadius, height, color, x, y, z]` for a cylinder or cone, and `["s", radius, color, x, y, z]` for a ball. Add `"solid": radius` to make a prop block movement.

New game features, like a new type of building or a new mechanic, still need a normal APK update.

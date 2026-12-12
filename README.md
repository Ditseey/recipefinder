# Valheim Recipe Finder

A simple, fast way to look up Valheim crafting recipes and building pieces without digging through the in-game menu.

## What it does

The page is styled after Valheim's own crafting menu: the recipe list on the left, details on the right, and ingredient slots along the bottom.

- **Search** by item name or by ingredient (type "bear hide" to see everything that uses it).
- **Click any ingredient slot** to list every recipe that uses exactly that ingredient.
- **Filter** by category (Weapons, Armor, Food, Meads, and so on), with sub-filters for weapon and armor types.
- **Star your favorites** with the ☆ next to an item's name. Starred recipes sit at the top of the list, and the big gold star in the corner shows only your favorites.
- **Save / load** gives you a code to carry your favorites to another browser or device.
- **Three tabs:**
  - **Cook:** food and mead bases, with filters for "Ready to eat", "Needs cooking after", "Mead base (ferment)" and "Ready to drink".
  - **Craft:** weapons, armor, shields, ammo, tools, trinkets, bombs, casts, fishing bait and materials.
  - **Build:** hammer pieces (walls, roofs, furniture, crafting station upgrades, and more).
- **Tab numbers:** while you search, each tab shows how many matches it has, and your search stays in place when you switch tabs.
- **Quality buttons** show the upgrade cost for each quality level.
- **Arrow keys** move up and down the list; press `/` to jump to the search box.
- **Open on wiki** jumps to that item on the Valheim Fandom wiki.

Favorites are saved in your browser on each device. Nothing is sent anywhere.

## Files

| File | What it is |
|---|---|
| `index.html` | The page itself |
| `data.js` | All recipe and building data |
| `icons.webp` | Every item icon, packed into one image |
| `fonts/` | The two fonts the page uses (free, open-license) |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Putting it on GitHub Pages

1. Sign in to GitHub and click **New repository**. Name it something like `valheim-recipes`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**.
3. Drag in everything from this folder, including the `fonts` folder (`index.html`, `data.js`, `icons.webp`, `README.md`, `fonts`, and `.nojekyll`). Then click **Commit changes**.
   - `.nojekyll` is a hidden file on most computers. If you can't see it, it's fine to skip it; the site works without it.
4. Go to **Settings** → **Pages** (in the left sidebar).
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, and click **Save**.
6. Wait a minute or two, then refresh the Pages settings screen. Your link will appear at the top, something like `https://your-username.github.io/valheim-recipes/`.

To update the site later, upload the new file(s) the same way; GitHub replaces the old ones and the site refreshes within a couple of minutes.

## Data source

Recipes, building costs, and icons come from the Jötunn data export of the game files (github.com/Valheim-Modding/Jotunn): Valheim 1.0.7 for items and 1.0.12 for building pieces. Fonts: Averia Serif Libre and Uncial Antiqua (SIL Open Font License, included in `fonts/`). Valheim content belongs to Iron Gate AB; this is a fan-made reference.

Crafting station requirements aren't in the export, so the **Open on wiki** link is the place to check which station (and station level) an item needs.

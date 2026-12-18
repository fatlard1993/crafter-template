# Crafter Template

<a href="https://fatlard1993.github.io/ender-index/mod/github/fatlard1993/crafter-template"><img src="https://fatlard1993.github.io/ender-index/badge.svg" alt="Get it on ender index"></a>

The crafter stops one item short, so its recipe stays in the grid.

![A crafter stopped with one plank left in each slot, its stick recipe kept as a template](screenshots/crafter-template-grid.png)

## How it works

Put a recipe's ingredients in a crafter with **at least 2 of each**. It crafts as usual until any slot is down to 1, then stops, with the fail click a crafter makes when it cannot craft, and that last item stays behind as the template.

**Example:** 10 planks in one slot and 5 in the slot below make sticks. The crafter crafts until the lower slot has one plank left, then stops, and the planks left in the grid keep it set for sticks.

### Why this is useful

- **The recipe stays set**: the template items keep other recipes from being crafted by accident.
- **Automation**: hoppers feed it, the output goes out, the template stays put.

### Good to know

- **Any** slot holding exactly 1 item blocks crafting, not only the slots in the recipe. Keep unused slots empty or disabled.
- Loading exactly 1 of an item means the crafter never crafts with it; you need at least 2 to start.
- Unstackable items (tools and the like) are always 1, so they always block crafting.
- Disabled slots are unaffected and work as normal.

## Learning it

The whole mod is one changed rule and it is invisible: a crafter looks like a crafter, behaves like a crafter, and simply stops one item short. Anyone who does not already know will read that as the crafter being broken, or as their own counting being wrong.

With [Block Tip](https://github.com/fatlard1993/block-tip) installed, looking at a crafter says so: *"Keeps a template"*.

It also shows what that particular crafter is for, as a picture of the item its loaded pattern makes. This is only possible because of the rule: the template stays in the grid, so a crafter here always knows what it is for, and a wall of identical crafters stops being a wall of identical crafters.

## For server owners

### Installing

Server-side only, with [Fabric API](https://modrinth.com/mod/fabric-api) beside it. Pandorical is not needed: players connect with an unmodified client. Singleplayer works too.

### Development

Installing is in [DEVELOPMENT.md](DEVELOPMENT.md).

### License

MIT, see [LICENSE](LICENSE).

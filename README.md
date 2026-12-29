# Animal Tags

A [Vintage Story](https://www.vintagestory.at/) mod for telling your livestock apart. Clip a coloured
leather tag to an animal's ear and you'll always know which sheep is your best breeder. Or use a metal
tag, which also stops players from hurting the animal wearing it.

![A goat wearing a purple tag on one ear and a green tag on the other](docs/images/tagged-goat.webp)

## Features

- **Ten leather colours and eighteen metals.** Each animal can wear two tags, so there are plenty of
  combinations.
- **Metal tags protect.** Players can't harm an animal wearing one, whether by blade, fist or arrow.
  Predators, falls and other dangers still can.
- **Leg bands for chickens.** The same tags wrap around a chicken's leg instead.
- **Tags aren't used up.** Take one off and you get it back. If a tagged animal dies, its tags drop.
- **Stack them on the ground** in piles of up to 32.
- **In-game guide.** Look for *Husbandry: Animal Tags* in the handbook.

## Installation

Put the mod's zip file in your `VintagestoryData/Mods` folder, without unzipping it. In multiplayer,
the server and every player need it.

Requires Vintage Story 1.22.

## Using tags

To tag an ear, hold the tag in your main hand and a **chisel in your offhand**. Chicken leg bands don't
need a chisel. Tagging doesn't hurt the animal or wear down the chisel.

| Action | Controls |
| --- | --- |
| Tag the first free ear or leg, left side first | Right-click |
| Tag the right ear or leg | Shift + right-click |
| Remove a tag, right side first | Shift + right-click with an empty hand |
| Stack tags on the ground | Shift + right-click the ground |

Look at an animal with a metal tag and you'll see **protected** under its name. To cull it, take the
metal tag off first.

## Crafting

### Leather tags

Combine these anywhere in the crafting grid to make **8 tags** in the colour of the leather:

- a knife (not used up)
- 1 dyed leather: black, blue, gray, green, orange, pink, purple, red, white or yellow
- **one** of: beeswax, rendered fat, or 0.25 L of oil in a bowl, bucket or jug

Flax and olive oil both work, as do the cooking oils from Expanded Foods.

### Metal tags

Smith a hot ingot on an anvil to make **4 tags**:

```
# # . # #
# # . # #
. . . . .
# # . # #
# # . # #
```

Works with bismuth, bismuth bronze, black bronze, brass, copper, cupronickel, electrum, gold, iron,
lead, meteoric iron, molybdochalkos, nickel, silver, steel, tin, tin bronze and zinc.

## Supported animals

| Animal | Types |
| --- | --- |
| Sheep | Bighorn, mouflon |
| Pigs | Eurasian, red river, warthog |
| Goats | All eleven types |
| Chickens | Hens, roosters and poults |

Lambs, kids, piglets and chicks can't be tagged until they're older. Poults can, and they keep their tags
when they become adults.

## Settings

Install [ConfigLib](https://mods.vintagestory.at/configlib) to change these in-game, or edit
`assets/eartags/config/settings.json` inside the mod. Reload the world for changes to take effect.

| Setting | Default | What it does |
| --- | --- | --- |
| `metalTagProtectsAnimals` | On | Metal tags protect animals from players |
| `requireChiselForEarTags` | On | Tagging an ear needs a chisel in the offhand |
| `tagMessages` | Off | Shows a chat message when you add or remove a tag |

## Works well with

- **ConfigLib**, for in-game settings.
- **Expanded Foods**, whose oils work in the leather tag recipe.
- **Trough Tamed**, which adds each animal's taming status next to **protected**.

None of these are required.

---

Curious how it works, or want to add another animal? See the [developer notes](docs/DEVELOPMENT.md).

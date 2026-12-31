# Rug

An adjustable pile rug for Blender, from a small mat to a shaggy rug, with five patterns and six colours.

![A navy rug with a cream and blue border](images/preview.jpg)

- **Real yarn:** over a million strands on a 4 by 6 ft rug at Hero
- **Five patterns and six colours,** square or round
- **Flat or shaggy:** set the pile height
- **Strands or solid tufts:** solid ones suit exports that can't use hair
- **Lived in:** trodden places, gentle waves and curled corners
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds, built when you need them
- **CC0:** free for anything, with no credit needed

## Quick start

The parts and materials come from other repositories, so those folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/rug
python3 asset-format/asset_tool.py fetch rug
```

Then link or append the **Rug** collection from `Rug.blend`. It has no scripts inside.

It starts at 1.83 × 1.22 m, with pile about 10 mm high. Move or turn it with its **Rug** empty, in the middle of the underside. Made and tested in Blender 5.3. Older versions haven't been tested.

## Changing it

Open `Rug.blend`, select the **Rug** empty and change its custom properties:

| Setting | Starts at | Range |
|---|---|---|
| Length | 1.83 m. 1.83 by 1.22 is a 4 by 6 ft rug | 0.3 to 5 m |
| Width | 1.22 m | 0.3 to 4 m |
| Round | 0 | 0 is off, 1 is on |
| Pattern | 1 | 0 is plain, 1 is border, 2 is stripes, 3 is blocks, 4 is diamonds |
| Colour | 0 | 0 is navy, 1 is red, 2 is green, 3 is natural, 4 is grey, 5 is bright |
| Pile height | 0.0095 m. Over 25 mm it turns shaggy | 0.004 to 0.05 m |
| Trodden | 0.35. Places pressed flat by feet | 0 to 1 |
| Wear | 0.25 | 0 to 1 |
| Solid pile | 0. Solid tufts in place of strands | 0 is off, 1 is on |

![Close-up of a striped mat, with every strand showing](images/pile.jpg)

![A round red rug with diamonds, a shaggy beige one and a striped grey mat](images/kinds.jpg)

**For exports such as glTF or FBX, turn on Solid pile.** They leave hair strands out, so the rug would arrive bald. Up close, strands look finer.

![The same rug with strands on the left and solid tufts on the right](images/solid.jpg)

## Where the design comes from

The sizes and pile height are in line with shop listings of small rugs. The patterns and colours were made up for this.

## What it's made from

| Part | Repository |
|---|---|
| Ground and edge | [Rug base](https://github.com/StoryUniverseStudio/rug-base) |
| Pile | [Rug pile](https://github.com/StoryUniverseStudio/rug-pile) |
| Materials | [Rug yarn](https://github.com/StoryUniverseStudio/rug-yarn) and [Canvas](https://github.com/StoryUniverseStudio/canvas) |

## Rebuilding it

You only need this if you change the design. Everything is described in one file, `Rug.json`, which lists its settings, its parts and where each piece goes. There are no scripts here. The shared compiler in [asset-format](https://github.com/StoryUniverseStudio/asset-format) builds the Blender files from it:

```
python3 asset-format/asset_tool.py fetch rug --build
blender -b --factory-startup --python-exit-code 1 -P asset-format/compile.py -- "rug/Rug.json" --make adjustable
```

## Ready-made versions

These are plain meshes that can't be adjusted, for finished scenes. They aren't stored here. Build one with `--make`, such as `--make "Rug:Standard"`, or leave out `--make` to build everything.

| Name | What it is | Strands: Hero, Standard, Background |
|---|---|---|
| Rug | 4 by 6 ft, navy with a border | 1.16 million, 202,000, 10,800 |
| Rug round diamonds | 1.2 m across, red | 750,000, 130,000, 6,900 |
| Rug shaggy | 1.5 × 0.9 m, plain beige | 391,000, 68,000, 2,200 |
| Rug mat stripes | 0.9 × 0.6 m, grey | 281,000, 49,000, 2,600 |

| Name | What it is | Faces, with the ground: Hero, Standard, Background |
|---|---|---|
| Rug solid | The first one, with solid tufts | 8.4 million, 746,000, 44,000 |
| Rug shaggy solid | The shaggy one, with solid tufts | 4.7 million, 385,000, 9,300 |

On the ones with strands, the ground adds up to 306,000 faces at Hero.

How recipes work is explained in [RECIPES.md](https://github.com/StoryUniverseStudio/asset-format/blob/main/RECIPES.md).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the recipe and the program that builds it, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, its colour matches Hero and its thin border line is back. Hero and Standard are the same as before
- **1.1.0:** added **Solid pile**. Rugs with strands are the same as before
- **1.0.0:** first version

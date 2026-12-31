# Rug: notes for AI agents

An assembly of separate objects that follow one control object. The pieces come from other repositories. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Rug.json` | The recipe: every setting, part and position. **This is the master** |
| `Rug.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** the **Rug** empty is in the middle of the underside. **Length** is along X.
- **Pieces:** `Rug, base` is a mesh. `Rug, pile` is hair curves that grow on it.
- **The pattern** is on the ground, and the pile copies it.
- **The pile has two pieces,** `pile` with strands and `solid pile` with a mesh. `Solid pile` shows one of them. Use the solid one for any export that can't use hair.

## Known traps

- **The pile is hair,** so exports that only take meshes leave it out.
- **Lift it about 1 mm** on a floor that isn't perfectly flat.
- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.
- **Unused pieces are hidden, not deleted.** In `Rug.blend`, drivers set `hide_render` and `hide_viewport`.

## Change it

Edit `Rug.json` and build it again. Look at it close up and in sunlight.

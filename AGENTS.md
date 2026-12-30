# Felling axe: notes for AI agents

A head, a handle and a wedge, put together. This repository holds the layout, not the shapes. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. If `asset-format` is beside this folder, it's `../asset-format/AGENT_GUIDE.md`. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Felling axe.json` | A recipe: every setting, part and position. **This is the master** |
| `Felling axe.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `Later felling axe.json` | A recipe: every setting, part and position. **This is the master** |
| `Later felling axe.blend` | The adjustable assembly, built from the recipe. Don't edit it by hand |
| `asset.json` | The version, its settings, and which other repositories it needs |

## What to rely on

- **Origin:** an empty with the collection's name, in the middle of the eye. The edge faces +X and the handle runs down -Z. Parent a hand or a rig to it.
- **Objects:** `Felling axe, head`, `Felling axe, handle` and `Felling axe, wedge`. The head is in its own collection, `Felling axe metal`, because the dirt looks for metal there.
- **Nothing is automatic between pieces.** There are no drivers, and changing the head doesn't change the handle. They fit because the numbers match: Eye length, Eye width and Eye point on both, and the head's Body height with the handle's Eye depth.
- **The wedge overlaps the handle** on purpose. There's no slot modelled under it.
- **Later felling axe** has the same layout, with its own names, in its own file.

## Known traps

- **Ready-made versions aren't stored here.** Build them with `--make`, and don't commit them.

## Change it

Edit `Felling axe.json` or `Later felling axe.json`, then follow the shared guide. Check that the handle still fits the head, including where it comes through the top.

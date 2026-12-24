# Example: Shapeshifter

A hero with two forms. Hurting enemies fills essence (motor state, so the owner's prediction knows it);
with enough of it they turn into a walking machine for as long as they like, and back. Shows AbilityDef.can_use,
a character that cannot be picked, World.set_character with keep_items and a status effect that carries stats.

One of the example mods of the game Direction Down: play it, take it apart, start your own from it.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-example-shapeshifter`.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/example_shapeshifter.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

A tag `v` and the `version` of `mod.json` releases the mod: the workflow packs it and attaches the pack.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.

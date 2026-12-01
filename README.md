# Skip Cinematics

A mod for The Crust that skips cutscenes. Hold `Space` while a cutscene plays: a gauge fills on screen and the cutscene stops when the gauge is full.

Nexus Mods: https://www.nexusmods.com/thecrust/mods/54

## What it does

- Skips every video in the game.
- Skips in-game cutscenes in After Explosion, random POI starts, sandbox mode, and the tutorial.
- Requires a key press; nothing is skipped automatically.

## Requirements

- The Crust.
- Vortex for the managed install, or manual access to the game's `Paks` folder.

## Installation

With Vortex, install the archive from the Releases page, enable the mod, then deploy.

Manually, copy `zzzzzzzz_SkipCinematics_P.pak` into:

```text
The Crust\TheCrust\Content\Paks\~mods\
```

Create the `~mods` folder if it does not exist. Choose one method; using both leaves two copies and Vortex will not remove the manual one.

## Uninstall

Delete the `.pak` from `~mods`, or disable the mod in Vortex and deploy.

## Compatibility

Some cutscenes are not covered because their files were not available. The mod only ships modified game data and no original content.

## Development

Modified game files are in `sources/`. Rebuild the pak with:

```bash
python tools/build_pak.py
```

The reasoning behind the fix, including what was tried and rejected, is in `docs/SKIP_CINEMATICS.md`. JSON conversion uses UAssetGUI: https://github.com/atenfyr/UAssetGUI

## License

MIT. See LICENSE. The `.pak` files only override a few gameplay assets; no original game content is redistributed. The Crust is made by VEOM Studio.

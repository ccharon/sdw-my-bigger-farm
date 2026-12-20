# Editing the map with Tiled

The map is `[CP] Expanded Normal Farm/Assets/Maps/Farm.tmx`. Tiled needs the game's tilesheets next to it. They belong to ConcernedApe, so `.gitignore` keeps them out of this repository.

The commands are for Linux with the Steam version of the game. Run them in the root folder of this repository. Set these variables first in every new terminal, and adjust the first line if the game is installed elsewhere:

```
GAME="$HOME/.local/share/Steam/steamapps/common/Stardew Valley"
MAPS="[CP] Expanded Normal Farm/Assets/Maps"
```

## Setup (once per clone)

1. Install [Tiled](https://www.mapeditor.org/).
2. Download [xnbcli](https://github.com/LeonBlade/xnbcli/releases) and unzip it. Set its folder:

   ```
   XNBCLI="$HOME/Downloads/xnbcli"
   ```

3. Unpack the four tilesheets and copy them next to the map:

   ```
   mkdir -p "$XNBCLI/packed" "$XNBCLI/unpacked"
   for name in paths spring_outdoorsTileSheet spring_outdoorsTileSheet2 spring_outdoorTileSheet_extra; do
       cp "$GAME/Content/Maps/$name.xnb" "$XNBCLI/packed/"
   done
   (cd "$XNBCLI" && ./xnbcli unpack ./packed ./unpacked)
   for name in paths spring_outdoorsTileSheet spring_outdoorsTileSheet2 spring_outdoorTileSheet_extra; do
       cp "$XNBCLI/unpacked/$name.png" "$MAPS/$name"
   done
   ```

   The copies have no `.png` extension, because the map refers to them without one.

4. Open `Farm.tmx` in Tiled. If tiles are shown as red crosses, a tilesheet is missing or has the wrong name.

## Layers

| Layer | Content |
|---|---|
| `Back` | Ground, water, paths |
| `Buildings` | Anything the player can't walk through, e.g. cliffs and fences |
| `Paths` | Markers for what the game places on a new farm, e.g. trees, stones and grass. Not visible in the game. |
| `Front` | Drawn over the player if the player stands behind it |
| `AlwaysFront`, `AlwaysFront2` | Always drawn over the player, e.g. treetops |

Each tile layer has an object layer with the same name. Its objects set properties for single tiles:

- The object is named `TileData`, is 16 x 16 pixels, and is aligned to the grid (`View > Snapping > Snap to Grid`).
- Its custom properties are the tile properties, e.g. `NoSpawn` = `All` on `Back`.

## Map properties

`Map > Map Properties` contains the entrances and exits. Update them if you move an exit or change the map size:

| Property | Format | Effect |
|---|---|---|
| `Warp` | `fromX fromY location toX toY`, repeated | Exits. `fromX` and `fromY` are one tile outside the map at its edges. |
| `BusStopEntry` | `x y` | Where players arrive from the bus stop. The game moves them inward from the edge of the map. |
| `ForestEntry` | `x y` | Where players arrive from the forest |

The map has no property for the farmhouse, greenhouse, shipping bin, pet bowl, farm cave, backwoods entrance, grandpa's shrine and the target of the farm warp totem. They are at the same coordinates as on the standard farm, so keep the top left part of the map compatible.

## Rules

- Leave `Infinite` off and `Layer Data Format` (`Tile Layer Format` before Tiled 1.12) on `Base64 (zlib compressed)`.
- Embed new tilesets in the map (`Embed in map`). The game can't read external `.tsx` files.
- Keep the `spring_` prefix of tilesheets. The game replaces it with the current season.

## Testing in the game

Copy only the map into the installed mod. This needs the variables from the top of this page. Adjust `MOD` if its folder has another name:

```
MOD="$GAME/Mods/[CP] Expanded Normal Farm"
cp "$MAPS/Farm.tmx" "$MOD/Assets/Maps/"
```

Don't copy the tilesheets into the `Mods` folder. The game would use them instead of its own, and the farm would fail to load its seasonal graphics.

Then restart the game. The map also changes in existing saves with this farm. Back up a save before testing with it.

## Building a release

Set the new version in `manifest.json` and commit it. Then create the zip from the commit, which leaves out the tilesheets:

```
git archive -o ExpandedNormalFarm-1.0.0.zip HEAD "[CP] Expanded Normal Farm"
```

Publish it as a GitHub release with the version as the tag, e.g. `v1.0.0`. SMAPI uses the latest release for its update alerts.

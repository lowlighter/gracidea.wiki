### Start mapping

To help us with the *Pokémon* world mapping, you'll need to download and install [Tiled editor](https://www.mapeditor.org/).

Start by cloning the repo and editing [maps/overworld/map.tmx](https://github.com/lowlighter/gracidea/tree/master/maps/overworld) with *Tiled*. You'll need to export the map in `.json` format (`File > Export as`) to update your editions. Once you're ready to publish your work, just open a pull request, label it with the correct regions, and wait for it to be approved by reviewers.

Don't forget to check [map revision](https://github.com/lowlighter/gracidea/labels/map%20revision) labelled pull requests to avoid redoing the same job as someone and prevents conflicts.

The [@botlighter](https://github.com/botlighter) will post the diffs between your pull request change and the master branch with an additional link to visualize map diffs online.
It will then be merged to the *master* branch when everything is ready. 

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/tiled-editor.png)

### Layers

The following conventions are used to order tiles per layer and categorie :

| Layer name                     | Description and usage                                        | Example tiles          |
| ------------------------------ | ------------------------------------------------------------ | ---------------------- |
| 00-boundaries                  | Used to know world limits (not rendered)                     | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/00-boundaries-tiles.png)                     |
| 01-ground                      | Terrain type (grass, sand, etc.)                             | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/01-ground.png)                 |
| 02-ground                      | Paths, delimitations between terrains, or relief             | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/02-ground.png)               |
| 03-ground                      | Alternative ground layer                                     | ![](https://github.com/lowlighter/gracidea/tree/master/.github/WIKI/imgs/03-ground.png)                |
| 11-elements                    | Ground-level tiles (flower, grass, etc.)                     | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/11-elements.png)                |
| 12-elements                    | Lower-level tiles (most of the tiles)                        | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/12-elements.png)                 |
| 13-elements                    | Upper-level tiles (roof tiles, treetops, etc.)               | ![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/13-elements.png)                 |

The sea is a special layer which is rendered through code rather than through the map definition, as it is costly to render such a big map with a lot of animated tiles. This is why it isn't present in the map file.
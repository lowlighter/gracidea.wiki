### Creating sprites for overworld

*Gracidea* works through spritesheets which have been ripped, reorganised and edited.
If you want to help with providing sprites, here the things you'll need to know.

Spritesheets have the following properties : 
* PNG format
* 2px margin
* 2px spacing
* Tileset are stored [maps/*/tileset.textures.raw.png](https://github.com/lowlighter/gracidea/blob/master/maps/overworld/tileset.textures.raw.png)

*Exemple of tileset :*

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/example-tiles.png)

The missingno tiles (purple squares) represent each tile slot, that you can edit to create a new sprite.
When this one has transparent pixels, it is required to clean up the missingno texture below.

To prevent tile bleeding, [utils/tileset.js](https://github.com/lowlighter/gracidea/blob/master/utils/tileset.js) has been created which will extrude tiles and recompose the tileset.

*Exemple of extruded and recomposed tileset :*

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/example-tiles-extruded.png)

To run this utilitary, you'll need to do the following : 
```bash
npm install                  # Only needed the first time, to install dependancies
npm run build-tileset-sprite # Alias to build tileset
```

This will output something like below (this may take a bit of time) :
```js
tile => {
  width: 16,
  height: 16,
  spacing: 2,
  extrusion: 1,
  spaced: { width:  18, height:  18 },
  extruded: {
    width:  18,
    height:  18,
    spaced: { width:  20, height:  20 }
  }
}
tileset => {
  max: { size: 2048 },
  margin: { full: 2, half:  1 },
  tiles: { x:  113, y:  113, total:  12769 },
  width:  2036,
  height:  2036,
  source:  'E:\\Users\\lecoq\\Documents\\GitHub\\gracidea\\maps\\overworld\\tileset.textures.raw.png',
  destination:  'E:\\Users\\lecoq\\Documents\\GitHub\\gracidea\\maps\\overworld\\tileset.textures.png',
  options:  { mime: 'image/png', margin: 2, spacing: 2, extrusion: 1 }
}

TILESET-SPRITE :
Extruding       Done
Composing       Done
Saving          Done
```

Since rebuilding tilesets is expensive, the hash of the previous generation is stored in metadata to avoid the script running when nothing has changed.

Note that handling conflicts for tiles spritesheet can be a bit though, so always keep a backup of what you modified, just in case.
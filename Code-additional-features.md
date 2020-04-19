## Start coding

To help us with improving *Gracidea*, start by cloning this repository and editing the files where you need to update code. 

Once you're ready to publish your work, commit your changes on a new branch and just open a pull request.  After it has been reviewed and approved by at least one trusted contributor, it will be merged to the *master* branch when everything is ready.

Don't forget to check other pull requests to avoid redoing the same job as someone and prevents conflicts.

## Coding rules

* 2-spaced indentation
* No semi-colon (`;`) unless explicitly required, and no uneeded brackets (`{` and `}`) for simple conditions and loops
* Simple names for variables, properties and methods. Why name it `renderThisWorldChunk()` in `Chunk.js` whereas `render()` do the trick ? One well-chosen word worths a thousand words. If this cannot be applied, maybe the code it means that your code is too complex and could be splitted in simpler pieces ? Use camel case in last resort.
* Always use destructuring operator (`{...}`) for function and methods arguments, unless only one argument is expected. This avoids ordering problems.

## Project structure

Here is how the project is organized :  
```
gracidea
├── client                             │ Files related to client 
│   ├── css                            │ Styling files
│   ├── imgs                           │ Images
│   ├── js                             │ (output of "npm run build")
│   ├── lang                           │ Localization files
│   └── src                            │ JavaScript source files
├── maps                               │ Maps data
│   └── *                              │ 
│   │   ├── locations.json             │ Data about regions and locations, displayed on mini-map
│   │   ├── map.json                   │ (output of "export as json from tiled")
│   │   ├── map.tmx                    │ Tiled map file
│   │   ├── tileset.textures.json      │ (output of "npm run jsprite-*")
│   │   ├── tileset.textures.png       │ (output of "npm run usprite-*")
│   │   ├── tileset.textures.raw.png   │ Unformatted spritesheet
│   │   └── tileset.tmx                │ Tileset tileset file
├── server                             │ Files related to server
└── utils                              | Utilitaries scripts
```
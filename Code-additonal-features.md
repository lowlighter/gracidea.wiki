# Helping with coding
To help us with improving *Gracidea*, start by cloning this repository.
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


Start by cloning the repo and editing the files where you need to update code. Once you're ready to publish your work, just open a pull request and wait for it to be approved by reviewers. 

Don't forget to check [enhancement](https://github.com/lowlighter/gracidea/labels/enhancement) labelled pull requests to avoid redoing the same job as someone and prevents conflicts.

It will then be merged to the *master* branch when everything is ready. 
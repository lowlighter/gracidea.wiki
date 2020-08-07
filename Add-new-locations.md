### Register new location of interests points

*Gracidea* featues an world map which display the currently mapped regions and shortcuts to access them. 
Clicking on a given location will teleport in front of the *Pokémon center* (when applicable) or at the entrance of it. 

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/world_map.png)

These specific points are stored in [maps/overworld/locations.json](https://github.com/lowlighter/gracidea/blob/master/maps/overworld/locations.json) and look like below :
```json
[
  {
    "id":"hoenn",
    "css":{"x":100, "y":260},
    "locations":[
      {"id":"petalburg", "type":"city", "x":264, "y":-966, "css":{"x":12, "y":58}}
    ]
  },
  {
    "id":"faraway_island", 
    "css":{"x":100, "y":420},
    "locations":[
      {"id":"faraway_island", "type":"interest", "x":-14, "y":65, "css":{"x":0, "y":40}}
    ]
  }
]
```

It is a JSON array which contains one object per region which list the locations inside.
The `css` coordinates indicates where locations should be shown on the world map whereas the `x` and `y` coordinates indicates their emplacement on the map, which can be retrieved through *Tiled*.

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/world_map_new_location.png)

### Update langs file

Because *Pokémon* has been translated all over the world, names may differ between languages.
Don't forget to lookup on [bulbapedia](https://bulbapedia.bulbagarden.net/) or [poképédia](https://www.pokepedia.fr/) to find the translation of each location and update them accordingly in [client/lang](https://github.com/lowlighter/gracidea/tree/master/client/lang).

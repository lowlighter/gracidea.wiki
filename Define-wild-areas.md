### Create wild areas

To make the map more lively, *Gracidea* generates *Pokémon* in wild areas. 

These spawns areas are defined through object layer `21-wild` with polygons.

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/wild_areas.png)

Each wild area object must have the following properties :
* Name, formatted as `[GENERATION]-[ROUTE]` (e.g. `3-101` for a wild area of route 101 of generation 3 game)
* Type set to `wild`
* Probabilities of spawn for each *Pokémon*, prefixed with `pk_*` (e.g. `pk_pikachu: 0.05` to spawn *Pikachu* with a 5% probability) 

You can use the special property `max_creatures` to limit spawns.

When defining multiples areas in a same zone which have the same properties, you can just name them identically and define properties only once.
Same name areas properties are shared.

Note that dealing with complex polygons can be quite costly in terms of computations. To avoid performances issues, it is recommended to make simpler and smaller shapes when possible. This is especially true for sea roads.

### Watered wild areas

For watered wild areas, you can use the following multipliers to scale probabilities for *Pokémon* which are normally encountered through fishing : 
| Type      | %    |
| --------- | ---- |
| Surf      | 0.85 |
| Old rod   | 0.09 |
| Good rod  | 0.05 |
| Super rod | 0.01 |

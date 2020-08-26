### Create trainers areas

To make the map more lively, *Gracidea* generates trainer areas. 

These areas are defined through object layer `22-trainers` with polygons.

![](https://github.com/lowlighter/gracidea/blob/master/.github/WIKI/imgs/trainer_areas.png)

Each trainer area object must have the following properties :
* Type set to `trainer`
* Categorie property which contains the trainer class (you can check supported classes in [maps/trainers/raw](https://github.com/lowlighter/gracidea/tree/master/maps/trainers/raw))
* Path property which is either `"wander"` (wander randomly in defined zone), `"lookaround"` (look around randomly without moving), `"loop"` (follow polygon track and loop), `"patrol"` (follow polygon track but go back instead of looping) or `"fixed"` (not moving)

You can use the special properties `no_looking_left`, `no_looking_right`, `no_looking_up` and `no_looking_down` to control `lookaround` paths.

Note that dealing with complex polygons can be quite costly in terms of computations. To avoid performances issues, it is recommended to make simpler and smaller shapes when possible.

`Section` is an abstract class. `Map`, `Biome`, `Landform` and `MetaLandform` derive from this class and give access to common properties :
* `IReadOnlyList<Tile> Tiles` : all tiles of the section
* `int Size` : number of tiles in this section
* `IReadOnlyCollection<Coords> LimitsCoords` : the tiles constituting the inner border of this section.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/limits_coords.png)  
Illustration of the `LimitsCoords `property of a landform.
# Definition

The tile is the basic unit of Hexamap. A tile is defined by its coordinates (the `Coords` structure) and belongs to one and only one `Landform`.  

# Properties

* `public Coords Coords [...]` : the coordinates of the tile (X, Y)
* `public object GameEntity [...]` : this property is the bridge between the Unity GameObject and the Hexamap's model. You have to cast this property before using it like so : `((GameObject) tile.GameEntity).transform`
* `public IReadOnlyDictionary<CompassPoint, Tile> Neighbours` : the other tiles surrounding the tile (see below for full explanations)
* `public Map Map` : the map which contains the tile
* `public Biome Biome` : the biome which contains the tile 
* `public Landform Landform` : the landform which contains the tile  

# Neighbours

The `Neighbours` property is a `IReadOnlyDictionary<CompassPoint, Tile>`. It associates the position of the neighbour (relative to the tile) and the neighbour's tile.  

`CompassPoint` is an enumeration with values : `N, NE, SE, S, SW, NW`.

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/tile-neighbours.png)  

The image above shows the `Neighbours` of the orange tile. To access the north neighbour of a tile for example, use `tile.Neighbours[CompassPoint.N]`.  

Note : you probably don't want to work with coordinates directly since the coordinates of each tile is defined by how the shape of the map is built, instead please use the neighbours system.
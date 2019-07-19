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

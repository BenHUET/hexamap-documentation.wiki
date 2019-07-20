# Properties

* `IReadOnlyList<Biome> Biomes` : biomes of this map
* `IReadOnlyList<Landform> Landforms` : landforms of this map
* `IReadOnlyList<MetaLandform> MetaLandforms` : metalandforms of this map
* `int Seed` : seed of the map. A map with the same settings and seed will always be identical
* `Random RandomObject` : the RNG used for **every** random parts of the asset, sourced by the `Seed`. Please, work with this object if you need randomness in order to not break the seed mechanic

# Utility Methods

This class also contains utility methods to simplify working with the asset.  

```csharp
public Tile GetTileFromCoords(Coords coords)
```
Retrieves the tile at the specified coordinates.  

```csharp
public List<Tile> GetTilesInRange(Tile tile, int range, bool excludeWorldLimits = false)
```
Retrieves all tiles in range of a tile. `tile` is the center, `range` is the radius and `excludeWorldLimits` is to avoid returning tiles that are part of the world limits.  

```csharp
public List<Tile> GetTilesInRange(Type landformType, Tile tile, int range);
```
Same as above but you can specify a type of landform and return only tiles belonging to this type.
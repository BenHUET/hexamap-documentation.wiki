A `MetaLandform` is a cluster of **adjacent** landforms of the **same type** and is accessible at the Map or Landform level. 
* `Map` : `public IReadOnlyList<MetaLandform> MetaLandforms [...]`
* `Landform` : `public MetaLandform MetaLandform [...]`

Since landform are generated at the biome level, this entity make it easy to work with landforms in your project without considering biomes.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/metalandforms.png)  

The grouping of landforms in metalandforms is done internally/automatically by the asset.
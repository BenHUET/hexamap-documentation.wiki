# Overview
* Top level object : **Map**
* A **Map** has many **Biome**
* A **Biome** has many **Landform**
* A **Landform** has many **Tile**
* A **Map** has many **MetaLandform**
* Everything above (except Tile) is a **Section**  

# Landforms
A landform is at least one tile representing something interesting on the map (a city, a chain of mountains, a lake, a farm...). A landform belongs to a biome but at the map level, adjacent landforms are grouped inside metalandforms.   

At the core level there is actually 4 types of landforms, they define how the landform will be handled internally by the biome : 
* Distribution : landform will take X percent of space allocated to the biome
* Quantity : there will be X tile of this landform
* Adaptable : this landform can take whatever space it needs
* Filler : this landform will fill all space available  

You should not work directly with these classes unless you are creating your own templates.  

# Metalandforms
A `MetaLandform` is a cluster of **adjacent** landforms of the **same type** and is accessible at the Map or Landform level. 
* `Map` : `public IReadOnlyList<MetaLandform> MetaLandforms [...]`
* `Landform` : `public MetaLandform MetaLandform [...]`

Since landform are generated at the biome level, this entity make it easy to work with landforms in your project without considering biomes.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/metalandforms.png)  

The grouping of landforms in metalandforms is done internally/automatically by the asset.
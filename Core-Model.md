# Overview (Assets/Hexamap/Core/)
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
* Adaptable : this landform can take whichever space it needs
* Filler : this landform will fill every space available  

You should not work directly with these classes unless you are creating your own templates.
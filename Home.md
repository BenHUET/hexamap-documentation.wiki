# Hexamap Wiki

## What
Hexamap is an asset for Unity. It is providing **fast, extensible, procedural** world generation for **hexagonal-tile-based** projects.  
_TODO: Add promotional video and GIFs._

## Where
The package is available on the Unity Asset Store.  
_TODO: Add link when the package is published._

## How

### Demo
* Grab the package from the Unity Asset Store
* Open the **Assets/Hexamap/_DEMO/\_DEMO\_SCENE\_** scene
* Play  
* Open the Hexamap settings object of the demo scene (Assets/Hexamap/_DEMO/HexamapSettings) to customize
    * You probably don't want to make changes to anything related to prefabs here for now if you are just discovering the asset
    * But you can play with biome's sizes, distributions of landforms, map's seed, tiles' padding...

### Core Model (Assets/Hexamap/Core/)
* Top level object : **Map**
* A **Map** has many **Biome**
* A **Biome** has many **Landform**
* A **Landform** has many **Tile**
* A **Map** has many **MetaLandform**
* Everything above (except Tile) is a **Section**  
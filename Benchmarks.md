# Context 

The base configuration is as follow : 
* Number of runs : 25
* Shape : Hexagonal
* World size limits : 1
* Number of biome : 1
* Landforms (in this order) : 
    * Mountains : 15%
    * Lakes : 15%
    * Forests : 15%
    * Cities : 5
    * (Roads)

Landforms based on `LandformTemplateConnection` (roads and rivers) are using A* pathfinding algorithm which is quite consuming. That's why 2 tests are run for every size : with and without roads.  

Results are gathered from standalone application and not from the Editor. Speeds are drastically increased outside of the Editor and reflect the user experience.

# Results

For reference, the demo scene you see in the overview video is about 2k5 tiles with roads AND rivers.

CPU tested :
* [i7-8650U](https://www.cpubenchmark.net/cpu.php?cpu=Intel+Core+i7-8650U+%40+1.90GHz&id=3070)
* [AMD Ryzen 7 1700X](https://www.cpubenchmark.net/cpu.php?cpu=AMD+Ryzen+7+1700X&id=2969)

## Average

| Min. Tiles Count 	| Roads 	| i7-8650U (Avg. (s)) 	| AMD Ryzen 7 1700X (Avg. (s)) 	|
|------------------	|-------	|---------------------	|------------------------------	|
| 1k               	| no    	| 0.05397146          	| 0.048560884                  	|
| 1k               	| yes   	| 0.10616856          	| 0.08663912                   	|
| 5k               	| no    	| 0.44633312          	| 0.51510506                   	|
| 5k               	| yes   	| 0.98927668          	| 1.22008184                   	|
| 15k              	| no    	| 2.56602979          	| 3.10652341                   	|
| 15k              	| yes   	| 9.02854362          	| 7.81065759                   	|
| 30k              	| no    	| 11.5849999          	| 11.643026                    	|
| 30k              	| yes   	| 25.0681232          	| 28.4373581                   	|
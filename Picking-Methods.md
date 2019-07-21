The picking method of a landform decide which and how its prefabs are positioned in the scene once generated.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/picking_method_illu.png)  

3 picking methods are shipped with this asset.

# First
The first prefab of the list will always be picked. 

# Random
A random prefab from the list will be picked.

# Connections
This picking method should only be used with landforms derived from `LandformTemplateConnection` (roads, rivers). When using this picking method, you should keep the `Rotate` field to `By 0` since the picking method will handle the rotation.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/picking_method_connections.png)  

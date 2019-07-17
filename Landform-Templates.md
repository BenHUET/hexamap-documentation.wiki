Some templates are provided with the asset to quickly start working with it. This is also possible to create your own templates.

# LandformTemplateConnection
![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/template_connections.png)
* Examples included : roads, rivers
* This template tries to connect landforms of the same type in a biome together by using the A* pathfinding algorithm
* This template can quickly blow generation times, see the "travelling salesman problem" on google
* This template should be used with the dedicated picking method "PickingMethodConnections" in order to give good visual results

# LandformTemplateNoise
* This one is a template of templates
* Based on https://github.com/Auburns/FastNoise_CSharp 
* Provide simple integration of a lot of different noises  

# LandformTemplateNoisePerlin
![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/template_perlin.png)
* Examples included : mountains, forests
* Based on LandformTemplateNoise
* Use Perlin noise to draw landforms

# LandformTemplateNoiseCubic
![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/template_cubic.png)
* Example included : lakes
* Based on LandformTemplateNoise
* Use cubic noise to draw landforms

# LandformTemplateSpreadPoints
![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/template_spreadpoints.png)
* Example included : cities
* Ensures every picked tile are evenly distributed

# LandformTemplateRandomPoints
![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/template_random.png)
* Example included : none
* Totally random
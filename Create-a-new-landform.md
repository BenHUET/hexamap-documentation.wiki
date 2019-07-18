Let's create a new landform called "Rocks" for this example which depends on Mountains (meaning, it's not possible to have rocks without mountains). Our new landform will be based on the `LandformTemplateRandomPoints `(derived of `LandformQuantity`).  

Create a new C# Script wherever you want inside your project called `LandformRocks` and open it for edition.  
 
Add a new using directive at the top of the file `using Hexamap;` and make your class derives from the class `LandformTemplateRandomPoints`.  

We now add 2 attributes to our class : `LandformName` and `LandformDependency` (class attributes have to go before the class declaration) in order to specify the name and the dependency of our landform. After that we add the constructor of the landform based on the constructor of the template.  

```csharp
using Hexamap;
using System.Collections.Generic;

[LandformName("Rocks")]
[LandformDependency(typeof(LandformMountains))]
public class LandformRocks : LandformTemplateRandomPoints
{
    public LandformRocks(Biome biome, IEnumerable<Coords> allocatedCoords, int maxQuantity) 
        : base(biome, allocatedCoords, maxQuantity)
    {
    }
}
```  
  
That's it ! Go back to the settings of the map and you will be able to select your new landform.  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/create_landform_rocks.png)  

This is, of course, a basic example of how to start making your own landforms with Hexamap. Creating landforms from template should always be this simple. For the other templates, please refer to the corresponding provided example in the source code.

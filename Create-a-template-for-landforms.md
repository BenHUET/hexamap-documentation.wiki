For this example, let's say we want to add some farms to our maps ! We want our farms to look like small circles. We could directly create a new landform but maybe we will want to reuse this shape in the future for another landform so, we will create a template.  

As usual, start by creating a new C# Script in the project and call it `LandformTemplateRound`. Now we have to decide which type of landform to derive from, as stated in the [landform section of this wiki](https://github.com/BenHUET/hexamap-documentation/wiki/Landform), there is 4 of them : 
* Adaptable
* Distribution
* Quantity
* Filler

In our example, the best will be `Distribution` so we derive our class from `LandformDistribution`. Then we add the constructor : 

```csharp
protected LandformTemplateRound(Biome biome, IEnumerable<Coords> allocatedCoords, int maxSize) 
    : base(biome, allocatedCoords, maxSize, true)
{
    
}
```

Notice the `true` in the call of the base constructor, this boolean indicates if the landforms using this template should be subdivided after generation or not. This flag allows you more flexibility when creating templates, you can, for example, either decide to create all the farms in one call or create a farm each call. If you chose the first option, you will want to let the core subdivide the output of your template call in order to not break other features like adjacent landforms.  

Now we add the method in charge of allocating the landform : 
```csharp
protected override IEnumerable<Coords> AllocateLandform()
{
    Coords center = AllocatedCoords.ElementAt(Map.RandomObject.Next(0, AllocatedCoords.Count));
    var landform = Coords.Expand(center, 1).Intersect(AllocatedCoords);
    return landform;
} 
```

This code pick a random available coordinates (AllocatedCoords), expand it by 1 using an utility method of the `Coords` class and then intersect the result with the available coordinates.  

Here's the full class : 
```csharp
using Hexamap;
using System.Collections.Generic;
using System.Linq;

public abstract class LandformTemplateRound : LandformDistribution
{
    protected LandformTemplateRound(Biome biome, IEnumerable<Coords> allocatedCoords, int maxSize) 
        : base(biome, allocatedCoords, maxSize, true)
    {
        
    }

    protected override IEnumerable<Coords> AllocateLandform()
    {
        Coords center = AllocatedCoords.ElementAt(Map.RandomObject.Next(0, AllocatedCoords.Count));
        var landform = Coords.Expand(center, 1).Intersect(AllocatedCoords);
        return landform;
    }
}
```  

Good ! [We can now create our farm landform using this new template ](https://github.com/BenHUET/hexamap-documentation/wiki/Create-a-new-landform) : 
```csharp
using Hexamap;
using System.Collections.Generic;


[LandformName("Farms")]
public class LandformFarm : LandformTemplateRound
{
    public LandformFarm(Biome biome, IEnumerable<Coords> allocatedCoords, int maxQuantity) 
        : base(biome, allocatedCoords, maxQuantity)
    {
    }
}
```  

Here's the result : 

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/landform_farms.png)  
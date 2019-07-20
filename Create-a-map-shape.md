Let's create a circle-shaped map ! The first step is to create a new C# Script called `MapCircle` in the project and to edit it.  

Now add the class attribute `[MapShapeName("Circle")]` in order to name the shape. Then, the class should derive from `Map`. Once it is, Visual Studio should point you to create an override method in the class and the constructor.  

```csharp
using Hexamap;
using System;
using System.Collections.Generic;

[MapShapeName("Circle")]
public class MapCircle : Map
{
    public MapCircle(SettingsMap settingsMap) : base(settingsMap)
    {
    }

    protected override IEnumerable<Coords> AllocateMap(int size)
    {

    }
}
```  

The `AllocateMap` method is where the shape is built. You can do whatever you want in this method but you have to return an `IEnumerable<Coords>` containing, at least, `size` coordinates.  

Here is our class filled with the logic to build a circle :  

```csharp
using Hexamap;
using System;
using System.Collections.Generic;

[MapShapeName("Circle")]
public class MapCircle : Map
{
    public MapCircle(SettingsMap settingsMap) : base(settingsMap)
    {
    }

    protected override IEnumerable<Coords> AllocateMap(int size)
    {
        var allocatedCoords = new List<Coords>();

        int radius = (int)Math.Ceiling(Math.Sqrt(size / Math.PI)) + 1;

        for (int y = -radius; y <= radius; y++)
            for (int x = -radius; x <= radius; x++)
                if (x * x + y * y <= radius * radius)
                    allocatedCoords.Add(new Coords(x, y));

        return allocatedCoords;
    }
}
```  

After saving this file, go back to the settings of the map and you will now be able to select your new shape !  

![](https://github.com/BenHUET/hexamap-documentation/blob/master/images/mapshape_circle.png)
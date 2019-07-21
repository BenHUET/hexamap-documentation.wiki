# Shape

Let's create a circle-shaped map ! The first step is to create a new C# Script called `MapCircle` in the project and to edit it.  

Now add the class attribute `[MapShapeName("Circle")]` in order to name the shape. Then, the class should derive from `Map`. Once it is, Visual Studio should point you to create an override method in the class and the constructor.  

```csharp
using System;
using System.Collections.Generic;
using Hexamap;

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

# World Limits

As you can see in the previous screenshot, there is a border around our circle, the world limits. Coordinates of the tiles of this border are found by the asset by expanding the shape by the size of the world limits you define in the settings of your map. Expanding means growing a cluster of tile by propagating the selection to every neighbours of every tile, this operation can be costly when working with huge number of tiles.  

If you have a smarter way to find these coordinates, you can also implement another method in this class : 

```csharp
protected override IEnumerable<Coords> AllocateWorldLimits()
{
    var worldLimitsCoords = new List<Coords>();

    [...]

    return worldLimitsCoords;
}
```

The thickness of the world limits is the value of the property `WorldLimitSize`. Check `MapSquare` for example.  

# Limits

Same spirit as above, the limit of your shape is the coordinates of all tiles constituting its inside border. You can define your own method to find these coordinates : 

```csharp
protected override IEnumerable<Coords> FindLimits()
{
    var limits = new List<Coords>();

    [...]

    return limits;
}
```  

Please see `MapSquare` for an example.
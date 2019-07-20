Let's create a circle-shaped map ! The first step is to create a new C# Script called `MapCircle` in the project and to edit it.  

Now add the class attribute `[MapShapeName("Circle")]` in order to name the shape. Then, the class should derive from `Map`. Once it is, Visual Studio should point you to create an override method in the class and its constructor.  

```csharp

    [MapShapeName("Circle")]
    public class MapCircle : Map
    {
        public MapCircle(SettingsMap settingsMap) : base(settingsMap) { }

        protected override IEnumerable<Coords> AllocateMap() { }
    }
```
To ignore properties/fields for a diff there are several options. You can do so explicitly, or using decoration by attributes.

Explicit property ignores using lambda syntax:

```csharp
var object1 = new MyComplexObject(1, "A string", true);
var object2 = new MyComplexObject(1, "A different string", true);
// ignore the Name property
var diff = object1.Diff(object2, x => x.Id, x => x.Name);
Assert.AreEqual(diff.Count, 0);

public class MyComplexObject
{
  public int Id { get; }
  public string Name { get; }
  public bool IsEnabled { get; }
}
```

You can also pass a list of property/field names by string:

```csharp
var object1 = new MyComplexObject(1, "A string", new Point(10, 20));
var object2 = new MyComplexObject(1, "A different string", new Point(50, 100));
// ignore the Name and Location properties by name
var diff = object1.Diff(object2, "Name", "Location");
Assert.AreEqual(diff.Count, 0);

public class MyComplexObject
{
  public int Id { get; }
  public string Name { get; }
  public Point Location { get; }
}
```

Ignoring by the full path to a property/field:

```csharp
var object1 = new MyComplexObject(1, "A string", new Point(10, 20));
var object2 = new MyComplexObject(1, "A different string", new Point(50, 20));
// ignore the Name and Location.X property specifically by path
var diff = object1.Diff(object2, ".Name", ".Location.X");
Assert.AreEqual(diff.Count, 0);

public class MyComplexObject
{
  public int Id { get; }
  public string Name { get; }
  public Point Location { get; }
}
```

Ignoring by attribute is supported by any of these attributes: `[IgnoreDataMember]`, `[NonSerializable]`, `[JsonIgnore]`

```csharp
var object1 = new MyComplexObject(1, "A string");
var object2 = new MyComplexObject(1, "A different string");
Assert.AreEqual(diff.Count, 0);

public class MyComplexObject
{
  public int Id { get; }
  [IgnoreDataMember]
  public string Name { get; }
}
```
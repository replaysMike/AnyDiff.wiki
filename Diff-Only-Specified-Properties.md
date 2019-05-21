It is possible to only diff specified properties of an object. It works using the same syntax as ignoring properties but passing the ComparisonOption value `AllowCollectionsToBeOutOfOrder`.

Explicit property ignores using lambda syntax:

```csharp
var object1 = new MyComplexObject(1, "A string", true);
var object2 = new MyComplexObject(1, "A different string", false);
// ignore the Name property
var diff = object1.Diff(object2, ComparisonOptions.All | ComparisonOptions.AllowCollectionsToBeOutOfOrder, x => x.Id);
Assert.AreEqual(diff.Count, 0);

public class MyComplexObject
{
  public int Id { get; }
  public string Name { get; }
  public bool IsEnabled { get; }
}
```
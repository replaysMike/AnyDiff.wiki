Using the extensions is the most straightforward to perform diffs:

```csharp
using AnyDiff.Extensions;

var object1 = new MyComplexObject(1, "A string");
var object2 = new MyComplexObject(2, "A different string");
var diff = object1.Diff(object2);
Assert.AreEqual(diff.Count, 2);
```

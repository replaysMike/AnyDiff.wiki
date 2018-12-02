Different options can be passed when computing a diff of two objects.

## Comparison Options

### CompareProperties
Compare properties of an object

### CompareFields
Compare field members of an object

### CompareCollections
Comparing of contents of collections such as Arrays, Lists, Dictionaries

### All (default)
This is a equivalent to CompareProperties | CompareFields | CompareCollections and is the default value.

### DisableIgnoreAttributes
A special flag to turn off checks for supported Ignore attributes

### AllowCompareDifferentObjects
A special flag to allow comparing of two differently typed objects with similar property names. Any properties/fields that are a different type or name will show up as differences. See [Comparing Differently Typed Objects](https://github.com/replaysMike/AnyDiff/wiki/Objects-of-different-type)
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

### ExcludeList
The property list you pass will be treated as an exclusion list (default)

### IncludeList
The property list you pass will be treated as an inclusion list, and will only compare properties contained in the specified property list.

### AllowCollectionsToBeOutOfOrder
A flag that allows you to compare collections that may be out of order. Any values not in both collections, or a different number of values and occurrences will appear as a difference.

### AllowCompareDifferentObjects
A special flag to allow comparing of two differently typed objects with similar property names. Any properties/fields that are a different type or name will show up as differences. See [Comparing Differently Typed Objects](https://github.com/replaysMike/AnyDiff/wiki/Objects-of-different-type)
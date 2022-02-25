# Definition

Returns the specified number of contiguous elements from the end of a sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [public static IEnumerable<T> TakeLast<T>(int n)](#public-static-ienumerablet-takelasttint-n)

# Overloads

|Overload|Description|
|:---|:---|
|[public static IEnumerable<T> TakeLast<T>(int n)](#public-static-ienumerablet-takelasttint-n)|Returns the specified number of contiguous elements from the end of a sequence.|

# public static IEnumerable<T> TakeLast<T>(int n)

Returns the specified number of contiguous elements from the end of a sequence.

### Type Parameters
**`T`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to get the n last elements of.

**`n`** [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The number of elements to get from the end of the sequence.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The `n` last elements of the sequence.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)

`n` is negative.

### Example

The following code example demonstrates how to use [public static IEnumerable<T> TakeLast<T>(int n)](#public-static-ienumerablet-takelasttint-n) to get the last `n` elements of a sequence.

```csharp
var sequence = new[] { 12, 34, 56, 78, 910, 1112 };
var skimmed = sequence.TakeLast(3);
//=> [ 78, 910, 1112 ]
```
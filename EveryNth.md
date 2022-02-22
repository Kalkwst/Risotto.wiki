# Definition

Returns every `nth` element in the sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [EveryNth(int n)](#everynthint-n)

# Overloads
|Overload|Description|
|:---|:---|
|[EveryNth(int n)](#everynthint-n)|Returns every nth element in the sequence.|

# EveryNth(int n)

Returns every nth element in the sequence.

```csharp
public static IEnumerable<T> EveryNth<T>(this IEnumerable<T> source, int n)
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`n`** [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The number of elements to skip before returning an element.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TSource\>
<br/> Every nth element in the sequence.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)
<br/> `n` is less than or equal to zero

### Example

The following code example demonstrates how to use [EveryNth(int n)](#everynthint-n) to get every second element of the sequence.

```csharp
int[] sequence = new int[] { 1, 2, 3, 4, 5, 6, 7 };

sequence.EveryNth(2);
//=> [ 2, 4, 6 ]
```
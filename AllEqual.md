# Definition

Checks if all elements in the sequence are equal.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [AllEqual()](#allequal)
- [AllEqual(IEqualityComparer<T> comparer)](#allequaliequalitycomparert-comparer)
- [AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate)
- [AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> predicate)](#allequalfunctsource-tvalue-predicate-iequalitycomparertvalue-predicate)

# Overloads

|Overload|Description|
|:------|:--|
|[AllEqual()](#allequal)|Iterates through all of the elements in the sequence and validates if they are all equal.|
|[AllEqual(IEqualityComparer<T> comparer)](#allequaliequalitycomparert-comparer)|Iterates through all of the elements in the sequence and validates if they are all equal based on the provided `comparer`.|
|[AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate)|Iterates through all of the elements in the sequence and validates if they are all equal, after applying the provided `predicate` on each element of the sequence.|
|[AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> predicate)](#allequalfunctsource-tvalue-predicate-iequalitycomparertvalue-predicate)|Iterates through all of the elements in the sequence and validates if they are all equal, after applying the provided `predicate` on each element of the sequence, based on the provided `comparer`.|

# AllEqual()

Determines whether all of the elements in the sequence are equal.

```csharp
public static bool AllEqual<TSource>(this IEnumerable<TSource> source);
```
### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all equal.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` if all of the source sequence elements are equal; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

### Example

The following code example demonstrates how to use [AllEqual()](#allequal) to determine whether all of the elements in a sequence are equal.

```csharp
int[] equalSource = new int[]{1, 1, 1, 1, 1, 1, 1, 1, 1};
equalSource.AllEqual()
//=> true

int[] notEqualSource = new int[]{1, 1, 1, 2, 1, 1, 1, 1};
//=> false
```

### Remarks

Enumeration is terminated as soon as a non-matching element is found.

Elements are compared to the first value of the sequence by using the default equality comparer [EqualityComparer<T>.Default](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.equalitycomparer-1.default?view=net-6.0)

# AllEqual(IEqualityComparer<T> comparer) for `T`, the type of values in the sequence.

Determines whether all of the elements of the sequence are equal, by using a specified [IEqualityComparer<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0).

# AllEqual(Func<TSource, TValue> predicate)

# AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> predicate)



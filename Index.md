# Definition

Returns a sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, TValue\> where the key is the zero-based index of the value in the source sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Index()](#index)
- [Index(int index)](#indexint-index)

# Overloads

|Overload|Description|
|:---|:---|
|[Index()](#index)|Returns a sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, TValue\> where the key is the zero-based index of the value in the source sequence.|
|[Index(int index)](#indexint-index)|Returns a sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, TValue\> where the key is the zero-based index of the value in the source sequence. An additional parameter specifies the starting index.|

# Index()

Returns a sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, TValue\> where the key is the zero-based index of the value in the source sequence.

```csharp
public static IEnumerable<KeyValuePair<int, TSource>> Index<TSource>(this IEnumerable<TSource> source);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<[KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<int, TSource\>\>
<br/> A sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<int, TSource\> with the `key` being the index and `value` being the element at the specific index of the sequence.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code example demonstrates how to use [Index()](#index) to index a sequence 

```csharp
int[] sourceNumbers = new int[]{1, 2, 3, 4, 5};
IEnumerable<KeyValuePair<int, int>> result = sourceNumbers.Index();
/**
=>[
    {0, 1},
    {1, 2},
    {2, 3},
    {3, 4},
    {4, 5}
]**/
```
`
# Index(int index)

eturns a sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, TValue\> where the key is the zero-based index of the value in the source sequence. An additional parameter specifies the starting index.

```csharp
public static IEnumerable<KeyValuePair<int, TSource>> Index<TSource>(this IEnumerable<TSource> source, int startIndex);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`startIndex`** [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The starting index.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<[KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<int, TSource\>\>
<br/> A sequence of [KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<int, TSource\> with the `key` being the index and `value` being the element at the specific index of the sequence.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code example demonstrates how to use [Index(int index)](#indexint-index) to index a sequence from a starting index.

```csharp
IEnumerable<KeyValuePair<int, int>> result = new[] { 1, 2, 3 }.Index(10);
/**
=>[
    {10, 1},
    {11, 2},
    {12, 3}
]**/
```
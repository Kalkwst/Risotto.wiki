# Definition

Returns all distinct elements of the given source, where distinctiveness is determined by a transformation and an equality comparer for the transformed type.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [DistinctBy(Func<TSource, TKey> transformer)](#distinctbyfunctsource-tkey-transformer)
- [DistinctBy(Func<TSource, TKey> transformer, IEqualityComparer<TKey>? comparer)](#distinctbyfunctsource-tkey-transformer-iequalitycomparertkey-comparer)

# Overloads

|Overload|Description|
|:--|:--|
|[DistinctBy(Func<TSource, TKey> transformer)](#distinctbyfunctsource-tkey-transformer)|Returns all distinct elements of the given source|
|[DistinctBy(Func<TSource, TKey> transformer, IEqualityComparer<TKey>? comparer)](#distinctbyfunctsource-tkey-transformer-iequalitycomparertkey-comparer)|Returns all distinct elements of the given source, using the provided equality comparer|

# DistinctBy(Func<TSource, TKey> transformer)

Returns all distinct elements of the given source, where distinctiveness is determined by a transformation and the default equality comparer for the transformed type.

```csharp
public static IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> transformer);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of the original sequences.

**`TKey`**
<br/> The type of the projected element.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`transformer`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TKey\>
<br/> A transform function to apply to each element of the sequence.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TResult\>
<br/> A sequence consisting of distinct elements from the source, comparing them by the specified key transformation.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`transformer` is `null`

### Example

The following code example demonstrates how to use [DistinctBy(Func<TSource, TKey> transformer)](#distinctbyfunctsource-tkey-transformer) to determine the distinct elements of a sequence.

```csharp
string[] source = { "cat", "dog", "pig", "duck", "squid", "bird", "lamb", "frog", "whale" };

var distinct = source.DistinctBy(word => word.Length);
//=> [ "cat", "duck", "squid" ]
```

### Remarks

This operation uses deferred execution and streams the results, although a set of already-seen keys is retained. If a key is seen multiple times, only the first element with that key is returned.

# DistinctBy(Func<TSource, TKey> transformer, IEqualityComparer<TKey>? comparer)

Returns all distinct elements of the given source, where distinctiveness is determined by a transformation and the specified comparer for the transformed type.

```csharp
public static IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> transformer, IEqualityComparer<TKey>? comparer);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of the original sequences.

**`TKey`**
<br/> The type of the projected element.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`transformer`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TKey\>
<br/> A transform function to apply to each element of the sequence.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TResult\>
<br/> A sequence consisting of distinct elements from the source, comparing them by the specified key transformation.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`transformer` is `null`

### Example

he following code example demonstrates how to use [DistinctBy(Func<TSource, TKey> transformer, IEqualityComparer<TKey>? comparer)](#distinctbyfunctsource-tkey-transformer-iequalitycomparertkey-comparer) to determine the distinct elements of a sequence. Distinctiveness is determined by the provided equality comparer.

```csharp
string[] source = { "dog", "DOG", "duck", "duck", "whale" };
var distinct = source.DistinctBy(word => word, StringComparer.OrdinalIgnoreCase);
//=> [ "dog", "duck", "whale" ]
```

### Remarks

This operation uses deferred execution and streams the results, although a set of already-seen keys is retained. If a key is seen multiple times, only the first element with that key is returned.
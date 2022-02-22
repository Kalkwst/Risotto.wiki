# Definition

Apply a key generating function to each element of a sequence and returns a sequence of unique keys and their number of occurences in the original sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [CountBy(Func<TSource, TKey> selector)](#countbyfunctsource-tkey-selector)
- [CountBy(Func<TSource, TKey> selector, IEqualityComparer<TKey>? comparer)](#countbyfunctsource-tkey-selector-iequalitycomparertkey-comparer)

# Overloads

|Overload|Description|
|:--|:--|
|[CountBy(Func<TSource, TKey> selector)](#countbyfunctsource-tkey-selector)|Apply a key generating function on each element of the sequence, and return the count of keys generated|
|[CountBy(Func<TSource, TKey> selector, IEqualityComparer<TKey>? comparer)](#countbyfunctsource-tkey-selector-iequalitycomparertkey-comparer)|Apply a key generating function on each element of the sequence, and return the count of keys generated, the equality determined by an optional custom `comparer`|

# CountBy(Func<TSource, TKey> selector)

Apply a key generating function to each element of a sequence and returns a sequence of unique keys and their number of occurences in the original sequence. 

```csharp
public static IEnumerable<KeyValuePair<TKey, int>> CountBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> selector);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to count unique keys based on the provided key generating function.

**`selector`**[Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TKey\>
<br/> A key generating function applied to each element of the sequence.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<[KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, int\>\>
<br/> A sequence of key-value pairs containing the key generated from the `selector` function, and the count of keys as a value.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`selector` is `null`

### Example

The following code example demonstrates how to use [CountBy(Func<TSource, TKey> selector)](#countbyfunctsource-tkey-selector) to generate keys for each element in the sequence and get the count of unique keys.

```csharp
var result = new double[] { 6.1, 4.3, 6.12, 3.11, 8.198 }.CountBy(x => Math.Floor(x));
//=> [ { 6, 2 }, { 4, 1 }, { 3, 1 }, { 8, 1 } } ]
```

The following code example demonstrates the use of [CountBy(Func<TSource, TKey> selector)](#countbyfunctsource-tkey-selector) on a string.

```csharp
var result = "squizzing".CountBy(x => x);
//=> [ { 's', 1 }, { 'q' , 1}, { 'u', 1 }, { 'i', 2 }, { 'z', 2 }, { 'n', 1 }, { 'g', 1} ]
```

# CountBy(Func<TSource, TKey> selector, IEqualityComparer<TKey>? comparer)

Apply a key generating function to each element of a sequence and returns a sequence of unique keys and their number of occurences in the original sequence. An additional argument specifies a comparer to use for testing equivalence of the keys.

```csharp
public static IEnumerable<KeyValuePair<TKey, int>> CountBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> selector, IEqualityComparer<TKey>? comparer);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to count unique keys based on the provided key generating function.

**`selector`**[Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TKey\>
<br/> A key generating function applied to each element of the sequence.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<[KeyValuePair](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.keyvaluepair-2?view=net-6.0)\<TKey, int\>\>
<br/> A sequence of key-value pairs containing the key generated from the `selector` function, and the count of keys as a value.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`selector` is `null`

### Example

The following code example demonstrates how to use [CountBy(Func<TSource, TKey> selector, IEqualityComparer<TKey>? comparer)](#countbyfunctsource-tkey-selector-iequalitycomparertkey-comparer) to generate keys for each element in the sequence and get the count of unique keys, using a custom `comparer`.

```csharp
var result = new string[]{ "a", "B", "c", "A", "b", "A" }.CountBy(x => x, StringComparer.OrdinalIgnoreCase);
//=> [ { 'a', 3 }, { 'B', 2 }, { 'c', 1 } ]
```
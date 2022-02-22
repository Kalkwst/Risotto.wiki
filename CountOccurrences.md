# Definition

Counts the occurrences of the `element` in the `source` sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [CountOccurrences(T element)](#countoccurrencest-element)
- [CountOccurrences(T element, IEqualityComparer<T> comparer)](#countoccurrencest-element-iequalitycomparert-comparer)

# Overloads

|Overload|Description|
|:---|:---|
|[CountOccurrences(T element)](#countoccurrencest-element)|Counts the occurrences of the `element` in the `source` sequence.|
|[CountOccurrences(T element, IEqualityComparer<T> comparer)](#countoccurrencest-element-iequalitycomparert-comparer)|Counts the occurrences of the `element` in the `source` sequence, using the provided `comparer`.|

# CountOccurrences(T element)

Counts the occurrences of the `element` in the `source` sequence.

```csharp
public static int CountOccurrences<T>(this IEnumerable<T> source, T element);
```

### Type Parameters
**`T`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`element`**
<br/> The element to count occurrences of.

### Returns
[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The number of occurrences if any

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code examples demonstrate how to use [CountOccurrences(T element)](#countoccurrencest-element) to count all of the occurrences of an element in a sequence.

```csharp
int[] sequence = new int[] { 1, 1, 2, 1, 1, 2, 1 };
sequence.CountOccurrences(2);
//=> 2
```

# CountOccurrences(T element, IEqualityComparer<T> comparer)

Counts the occurrences of the `element` in the `source` sequence, using the provided `comparer`.

```csharp
public static int CountOccurrences<T>(this IEnumerable<T> source, T element, IEqualityComparer<T> comparer);
```

### Type Parameters
**`T`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`element`**
<br/> The element to count occurrences of.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The number of occurrences if any

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`comparer` is `null`

### Example

The following code example demonstrates how to use [CountOccurrences(T element, IEqualityComparer<T> comparer)](#countoccurrencest-element-iequalitycomparert-comparer) to count all of the occurrences of an element in a sequence, using a custom `comparer`.

```csharp
string[] array = new string[] { "a", "b", "B", "B", "c"};
array.CountOccurrences("b", StringComparer.OrdinalIgnoreCase);
//=> 3
```
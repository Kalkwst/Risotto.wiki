# Definition

Calculates the difference between two arrays, without filtering duplicate values and using an optional custom `comparer`.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Difference(IEnumerable<T> target)](#differenceienumerablet-target)
    - [Type Parameters](#type-parameters)
    - [Parameters](#parameters)
    - [Returns](#returns)
    - [Exceptions](#exceptions)
    - [Example](#example)
- [Difference(IEnumerable<T> target, IEqualityComparer<T> comparer)](#differenceienumerablet-target-iequalitycomparert-comparer)
    - [Type Parameters](#type-parameters-1)
    - [Parameters](#parameters-1)
    - [Returns](#returns-1)
    - [Exceptions](#exceptions-1)
    - [Example](#example-1)

# Overloads
|Overload|Description|
|:---|:---|
|[Difference(IEnumerable<T> target)](#differenceienumerablet-target)|Calculates the difference between two arrays, without filtering duplicate values.|
|[Difference(IEnumerable<T> target, IEqualityComparer<T> comparer)](#differenceienumerablet-target-iequalitycomparert-comparer)|Calculates the difference between two arrays, without filtering duplicate values, using a custom `comparer`.|

# Difference(IEnumerable<T> target)

Calculates the difference between two arrays, without filtering duplicate values.

```csharp
public static IEnumerable<T> Difference<T>(this IEnumerable<T> source, IEnumerable<T> target);
```

### Type Parameters
**`T`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TSource\>\>
<br/> A sequence containing all the elements that exist in the `source` sequence, and not the `target` sequence, without filtering duplicates.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code example demonstrates how to use [Difference(IEnumerable<T> target)](#differenceienumerablet-target) to find all elements existing in the `source` sequence, and not on the `target` sequence.

```csharp
int[] array = new int[] { 1, 2, 3, 4, 5 };
int[] array2 = new int[] { 1, 2, 3 };

array.Difference(array2);
//=> [ 4, 5 ]
```

# Difference(IEnumerable<T> target, IEqualityComparer<T> comparer)

Calculates the difference between two arrays, without filtering duplicate values, using a custom equality `comparer`.

```csharp
public static IEnumerable<T> Difference<T>(this IEnumerable<T> source, IEnumerable<T> target, IEqualityComparer<T> comparer);
```

### Type Parameters
**`T`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)\<TSource\>
<br/>The custom equality comparer to use for the comparison.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TSource\>\>
<br/> A sequence containing all the elements that exist in the `source` sequence, and not the `target` sequence, without filtering duplicates.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`comparer` is `null`

### Example

The following code example demonstrates how to use [Difference(IEnumerable<T> target)](#differenceienumerablet-target) to find all elements existing in the `source` sequence, and not on the `target` sequence, using a custom equality `comparer`.

```csharp
string[] array = new string[] { "a", "b", "C" };
string[] array2 = new string[] { "a", "c" };

array.Difference(array2, StringCommparer.OrdinalIgnoreCase);
//=> b
```
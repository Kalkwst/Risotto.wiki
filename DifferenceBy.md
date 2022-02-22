# Definition

Returns the difference between two sequences, after applying the provided transformer function to each element of both.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn)](#differencebyienumerabletsource-target-functsource-tresult-fn)
    - [Type Parameters](#type-parameters)
    - [Parameters](#parameters)
    - [Returns](#returns)
    - [Exceptions](#exceptions)
    - [Example](#example)
- [DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn, EqualityComparer<TResult> comparer)](#differencebyienumerabletsource-target-functsource-tresult-fn-equalitycomparertresult-comparer)
    - [Type Parameters](#type-parameters-1)
    - [Parameters](#parameters-1)
    - [Returns](#returns-1)
    - [Exceptions](#exceptions-1)
    - [Example](#example-1)

# Overloads

|Overload|Description|
|:---|:---|
|[DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn)](#differencebyienumerabletsource-target-functsource-tresult-fn)|Returns the difference between two sequences, after applying the provided transformer function to each element of both.|
|[DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn, EqualityComparer<TResult> comparer)]()|Returns the difference between two sequences by using a specified `comparer`, after applying the provided transformer function to each element of both.|

# DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn)

```csharp
public static IEnumerable<TResult> DifferenceBy<TSource, TResult>(this IEnumerable<TSource> source, IEnumerable<TSource> target, Func<TSource, TResult> fn);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of the original sequences.

**`TResult`**
<br/> The type of elements after the projection of `fn`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TResult\>
<br/> A transform function to apply to each element of the difference.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TResult\>\>
<br/> A sequence containing all of the elements of the difference, after the projection function is applied.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`target` is `null`

-or-

`fn` is `null`

### Example

The following code example demonstrates how to use [DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn)](#differencebyienumerabletsource-target-functsource-tresult-fn) to get the difference between two sequences.

In this example, the difference between two int arrays is calculated, and the elements of the difference are raised to the second power.

```csharp
int[] array = new int[] { 1, 2, 3, 4, 5 };
int[] array2 = new int[] { 1, 2, 3 };

array.DifferenceBy(array2, (x) => x * x);
//=> [ 16, 25 ]
```

# DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn, EqualityComparer<TResult> comparer)

Returns the difference between two sequences, after applying the provided transformer function to each element of both, using a provided `comparer` to determine equality.

### Type Parameters
**`TSource`**
<br/> The type of the elements of the original sequences.

**`TResult`**
<br/> The type of elements after the projection of `fn`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TResult\>
<br/> A transform function to apply to each element of the difference.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TResult\>\>
<br/> A sequence containing all of the elements of the difference, after the projection function is applied.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`target` is `null`

-or-

`fn` is `null`

-or-

`comparer` is `null`

### Example

The following code example demonstrates how to use [DifferenceBy(IEnumerable<TSource> target, Func<TSource, TResult> fn, EqualityComparer<TResult> comparer)](#differencebyienumerabletsource-target-functsource-tresult-fn-equalitycomparertresult-comparer) to get the difference between two sequences.

The different elements are then converted to upper case characters.

```csharp
var array = new string[]{ "a", "b", "c", "D", "e" };
var array2 = new string[]{ "A", "d", "e" };

array.DifferenceBy(array2, x => x.ToUpper(), StringComparer.OrdinalIgnoreCase);
```
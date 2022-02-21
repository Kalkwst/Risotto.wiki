# Definition

Remove all "falsy" values from the source sequence.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Compact()](#compact)
- [Compact(Func<TSource, bool> fn)](#compactfunctsource-bool-fn)


# Overloads

|Overload|Description|
|:--|:--|
|[Compact()](#compact)|Remove all "falsy" values from the source sequence.|
|[Compact(Func<TSource, bool> fn)](#compactfunctsource-bool-fn)|Remove all elements that are considered "falsy" by the provided predicate.|

# Compact()

Remove all "falsy" values from the source sequence.

```csharp
public static IEnumerable<TSource> Compact<TSource>(this IEnumerable<TSource> source);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains "falsy" values that need to be removed.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TSource\>\>
<br/> A sequence containing all of the elements that are not considered "falsy".

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code example demonstrates how to use [Compact()](#compact) to remove all "falsy" values from an [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0).

```csharp
IEnumerable<int> source = new int[] { 1, 2, 3, 0, 0, 0, 0, 0 };
source.Compact()
//=> { 1, 2, 3 }
```

# Compact(Func<TSource, bool> fn)

Remove all elements that are considered "falsy" by the provided predicate.

```csharp
public static IEnumerable<TSource> Compact<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> fn);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains the elements to be compacted by removing "falsy" values.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<IEnumerable\<TSource\>, bool\>
<br/> The filtering function

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TSource\>
<br/> A sequence of filtered values.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`fn` is `null`

### Example

The following code example demonstrates how to use [Compact(Func<TSource, bool> fn)](#compactfunctsource-bool-fn) to remove all "falsy" values from an [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0), based on the provided filtering function.

```csharp
IEnumerable<int> source = new int[] { 1, 2, 3, 4, 5, 5, 5 };
source.Compact(x => x % 2 == 0);
//=> { 2, 4 }
```
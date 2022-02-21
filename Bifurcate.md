# Definition

Splits the values of the source sequence into two groups, based on the result of the given filtering function.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Bifurcate(Func<TSource, bool> fn)](#bifurcatefunctsource-bool-fn)

# Overloads

| Overload                              | Description                                                                                                    |
| :------------------------------------ | :------------------------------------------------------------------------------------------------------------- |
| [Bifurcate(Func<TSource, bool> fn)]() | Splits the values of the source sequence into two groups, based on the result of the given filtering function. |

# Bifurcate(Func<TSource, bool> fn)

Splits the values of the source sequence into two groups, based on the result of the given filtering function.

```csharp
public static (List<TSource> TruthyValues, List<TSource> FalsyValues) Bifurcate<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> fn);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters

**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are true or false.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, bool\>
<br/> A predicate function that asserts each element of the source sequence for a condition.

### Returns 
[Tuple](https://docs.microsoft.com/en-us/dotnet/api/system.tuple-2?view=net-6.0) of ([List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-6.0) \<TSource\>,[List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-6.0) \<TSource\>)
<br/> A tuple containing a list of all values evaluated as `true`, and a list containing a list of all values evaluated as `false`.

### Example

The following code example demonstrates how to use [Bifurcate(Func<TSource, bool> fn)](#bifurcatefunctsource-bool-fn) to partition the sequence in "truthy" and "falsy" values, based on the `fn` predicate.

```csharp
var source = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
var (TruthyValues, FalsyValues) = source.Bifurcate(x => x % 2 == 0);

//=> TruthyValues = { 2, 4, 6, 8, 10 }
//=> FalsyValues = { 1, 3, 5, 7, 9 }
```


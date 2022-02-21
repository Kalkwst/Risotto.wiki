# Definition

Determines whether the first sequence contains any of the elements of the second sequence, optionally using a custom equality comparer.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [ContainsAny(IEnumerable<TSource> target)](#containsanyienumerabletsource-target)
- [ContainsAny(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)](#containsanyienumerabletsource-target-iequalitycomparertsource-comparer)

# Overloads
|Overload|Description|
|:--|:--|
|[ContainsAny(IEnumerable<TSource> target)](#containsanyienumerabletsource-target)|Determines whether `source` sequence contains any of the elements of `target` sequence.|
|[ContainsAny(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)](#containsanyienumerabletsource-target-iequalitycomparertsource-comparer)|Determines whether `source` sequence contains any of the elements of `target` sequence using the provided `comparer`|

# ContainsAny(IEnumerable<TSource> target)

Determines whether `source` sequence contains any of the elements of `target` sequence using the default comparer.

```csharp
public static bool ContainsAny<TSource>(this IEnumerable<TSource> source, IEnumerable<TSource> target);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to check if contains any element of the `target`.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to check if any of its elements are contained in `source`.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)

`true` `source` contains **any** element of the `target` sequence, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`target` is `null`

### Example

The following code example demonstrates how to use [ContainsAny(IEnumerable<TSource> target)](#containsanyienumerabletsource-target) to determine if `source` contains any elements of the `target` sequence.

```csharp
var source = new int[]{ 1, 2, 3, 4, 5 };
var target = new int[]{ 1, 2, 6 };

source.ContainsAny(target);
//=> true
```

# ContainsAny(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)

Determines whether `source` sequence contains any of the elements of `target` sequence using an optional custom equality `comparer`.

```csharp
public static bool ContainsAny<TSource>(this IEnumerable<TSource> source, IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer);

```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to check if contains any element of the `target`.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence to check if any of its elements are contained in `source`.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)

`true` `source` contains **any** element of the `target` sequence, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`target` is `null`

### Example

The following code example demonstrates how to use [ContainsAny(IEnumerable<TSource> target)](#containsanyienumerabletsource-target) to determine if `source` contains any elements of the `target` sequence.

```csharp
var source = new string[]{ "a", "b", "c" };
var target = new string[]{ "a", "B", "Ducks" };

source.ContainsAny(target, StringComparer.OrdinalIgnoreCase);
//=> true
```

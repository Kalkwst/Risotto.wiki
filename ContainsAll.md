# Definition

Determines whether all of the elements of the `target` sequence exist in the `source` sequence, optionally using a custom `comparer`.

**In this page**

- [Definition](#definition)
- [Overloads](#overloads)
- [ContainsAll(IEnumerable<TSource> target)](#containsallienumerabletsource-target)
- [ContainsAll(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)](#containsallienumerabletsource-target-iequalitycomparertsource-comparer)

# Overloads
|Overload|Description|
|:--|:--|
|[ContainsAll(IEnumerable<TSource> target)](#containsallienumerabletsource-target)|Determines whether `target` is a subset of `source`.|
|[[ContainsAll(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)](#containsallienumerabletsource-target-iequalitycomparertsource-comparer)|Determines whether `target` is a subset of `source`, using a custom `comparer`|

# ContainsAll(IEnumerable<TSource> target)

Determines whether all of the elements of the `target` sequence exist in the `source` sequence.

```csharp
public static bool ContainsAll<TSource>(this IEnumerable<TSource> source, IEnumerable<TSource> target);
```

### Type Parameters

**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The sequence to compare with `target`.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The sequence to see if is a subset of `source`.

### Returns 
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)

`true` if `target` is a subset of `source`, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code example demonstrates how to use [ContainsAll(IEnumerable<TSource> target)](#containsallienumerabletsource-target) to determine if `target` is a subset of `source`.

```csharp
var odds = new int[]{1, 3, 5};
var one = new int[]{1};
var two = new int[]{2};

odds.ContainsAll(one);
//=> true

odds.ContainsAll(two);
//=> false
```

# ContainsAll(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)

Determines whether all of the elements of the `target` sequence exist in the `source` sequence, based on a custom equality `comparer`.

### Type Parameters

**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The sequence to compare with `target`.

**`target`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The sequence to see if is a subset of `source`.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)

`true` if `target` is a subset of `source`, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`comparer` is `null`

### Example

The following code example demonstrates how to use [ContainsAll(IEnumerable<TSource> target, IEqualityComparer<TSource>? comparer)]((#containsallienumerabletsource-target-iequalitycomparertsource-comparer)) to determine if `target` is a subset of `source`.

```csharp
var source = new string[]{ "a", "b", "C", "d", "e" };
var target = new string[]{"A", "c", "d"};

source.ContainsAll(target, StringComparer.OrdinalIgnoreCase);
//=> true
```
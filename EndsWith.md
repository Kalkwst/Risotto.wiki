# Definition

Determines whether the end of the first sequence is equivalent to the second sequence, 
optionally using a custom equality comparer.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [EndsWith(IEnumerable<T> sequence)](#endswithienumerablet-sequence)
- [EndsWith<T>(IEnumerable<T> sequence, IEqualityComparer<T>? comparer)](#endswithtienumerablet-sequence-iequalitycomparert-comparer)

# Overloads

|Overload|Description|
|:---|:---|
|[EndsWith(IEnumerable<T> sequence)](#endswithienumerablet-sequence)|Determines whether the end of the first sequence is equivalent to the second sequence, using the default equality comparer.|
|[EndsWith<T>(IEnumerable<T> sequence, IEqualityComparer<T>? comparer)](#endswithtienumerablet-sequence-iequalitycomparert-comparer)|Determines whether the end of the first sequence is equivalent to the second sequence, using a custom equality comparer.|

# EndsWith(IEnumerable<T> sequence)

Determines whether the end of the first sequence is equivalent to the second sequence, using the default equality comparer.

```csharp
public static bool EndsWith<T>(this IEnumerable<T> source, IEnumerable<T> sequence);
```

### Type Parameters
**`T`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`sequence`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)
<br/> `true` if `source` ends with `sequence`, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`sequence` is `null`

### Example

The following code example demonstrates how to use [EndsWith(IEnumerable<T> sequence)](#endswithienumerablet-sequence) to check if the a sequence ends with another sequence.

```csharp
int[] sourceNumbers = new int[] { 1, 2, 3 };

int[] tail1 = new int[] { 2, 3 };
int[] tail2 = new int[] { 1, 2, 3 };
int[] tail3 = new int[] { 0, 1, 2, 3 };

sourceNumbers.EndsWith(tail1);
//=> true

sourceNumbers.EndsWith(tail2);
//=> true

sourceNumbers.EndsWith(tail3);
//=> false
```
`
# EndsWith<T>(IEnumerable<T> sequence, IEqualityComparer<T>? comparer)

Determines whether the end of the first sequence is equivalent to the second sequence, using the default equality comparer.

```csharp
public static bool EndsWith<T>(this IEnumerable<T> source, IEnumerable<T> sequence, IEqualityComparer<T>? comparer);
```

### Type Parameters
**`T`**
<br/> The type of the elements of the sequences.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`sequence`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The target sequence.

**`comparer`**[IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0)
<br/> An equality comparer to compare values.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)
<br/> `true` if `source` ends with `sequence`, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

`sequence` is `null`

### Example

The following code example demonstrates how to use [EndsWith<T>(IEnumerable<T> sequence, IEqualityComparer<T>? comparer)](#endswithtienumerablet-sequence-iequalitycomparert-comparer) to check if the a sequence ends with another sequence.

```csharp
string[] source = new string[] { "a", "b", "C"};

string[] tail1 = new string[] { "b", "c" };
string[] tail2 = new string[] { "A", "b", "C" };
string[] tail3 = new string[] { "a", "b", "C", "d" };

sourceNumbers.EndsWith(tail1, StringComparer.OrdinalIgnoreCase);
//=> true

sourceNumbers.EndsWith(tail2, StringComparer.OrdinalIgnoreCase);
//=> true

sourceNumbers.EndsWith(tail3, StringComparer.OrdinalIgnoreCase);
//=> false
```
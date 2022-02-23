# Definition

Determines whether or not the number of elements in the sequence is equal to the given limit.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Exactly(int limit)](#exactlyint-limit)

# Overloads

|Overload|Description|
|:---|:---|
|[Exactly(int limit)](#exactlyint-limit)|Determines whether or not the number of elements in the sequence is equal to the given limit.|

# Exactly(int limit)

Determines whether or not the number of elements in the sequence is equal to the given limit.

```csharp
public static bool Exactly<T>(this IEnumerable<T> source, int limit);
```

### Type Parameters
**`T`**
<br/> The type of elements in `source`

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<T\>
<br/> The sequence to count the elements of.

**`limit`**[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The number of elements that should exist in `source`.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)
<br/> `true` if the number of elements is equal to `limit`, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)
<br/> `limit` is less than zero

### Example
The following code example demonstrates how to use [Exactly(int limit)](#exactlyint-limit) to validate the number of elements in a sequence.

```csharp
Array.Empty<int>().Exactly(0);
//=> true

Array.Empty<int>().Exactly(1);
//=> false

new int[] { 1 }.Exactly(0);
//=> false

new int[] { 1 }.Exactly(1);
//=> true
```
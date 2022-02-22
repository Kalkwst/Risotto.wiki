# Definition

Determines whether or not the number of elements in the sequence is between an inclusive range of lower and upper integer limits.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [CountBetween(int lower, int upper)](#countbetweenint-lower-int-upper)

# Overloads

|Overload|Description|
|:--|:--|
|[CountBetween(int lower, int upper)](#countbetweenint-lower-int-upper)|Determine whether or not the number of elements is within a specified range|

# CountBetween(int lower, int upper)

Determines whether or not the number of elements in the sequence is between an inclusive range of lower and upper integer limits.

```csharp
public static bool CountBetween<T>(this IEnumerable<T> source, int lower, int upper);
```

### Type Parameters
**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of which to count the elements.

**`lower`**[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The lower bound of which the number of elements must be.

**`upper`**[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The upper bound of which the number of elements must be.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)
<br/> `true` if the number of elements in the sequence is between the lower and upper bounds, `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)
<br/> if `lower` is less than `0`

-or-

`upper` is less than `lower`

### Example

The following code example demonstrates how to use [CountBetween(int lower, int upper)](#countbetweenint-lower-int-upper) to determine whether the number of elements in a sequence is within bounds.

```csharp
var source = new int[] { 1, 2, 3 };
source.CountBetween(2, 4);
//=> true

source.CountBetween(1, 2);
//=> false
```
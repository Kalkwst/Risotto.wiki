# Definition

Checks whether or not the number of elements in the sequence is less than or equal to the given threshold.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [AtMost(int threshold)](#atmostint-threshold)

# Overloads

| Overload                                                                                                                                                  | Description                                                                                                                                                                                          |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [AtMost(int threshold)](#atmostint-threshold)                                                                                                                                   | Determines whether the number of elements in the sequence is less than or equal to the provided threshold.                                                                                                            |

# AtMost(int threshold)

Determines whether the number of elements in the sequence is less than or equal to the provided threshold.

```csharp
public static bool AtMost<TSource>(this IEnumerable<TSource> source, int threshold);
```
### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains elements to be counted.

**`threshold`**
<br/> The maximum number of elements, the sequence must have.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` the elements in the array are less than or equal to the threshold; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)

`threshold` is negative.

### Example

The following code example demonstrates how to use [AtMost(int threshold)](#atmostint-threshold) to determine whether the number of elements is at least equal to a given threshold.

```csharp

int[] tooManyElements = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
tooManyElements.AtMost(8);
//=> false

int[] enoughElements = new int[]{1, 2, 3};
enoughElements.AtMost(5);
//=> true
````
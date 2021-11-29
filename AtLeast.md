# Definition

Checks whether or not the number of elements in the sequence is greater than or equal to the given threshold.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [AtLeast(int threshold)](#atleastint-threshold)

# Overloads

| Overload                                                                                                                                                  | Description                                                                                                                                                                                          |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [AtLeast(int threshold)](#atleastint-threshold)                                                                                                                                   | Determines whether the number of elements in the sequence is equal to or exceeds the provided threshold.                                                                                                            |

# AtLeast(int threshold)

Determines whether the number of elements in the sequence is equal to or exceeds the provided threshold.

```csharp
public static bool AtLeast<TSource>(this IEnumerable<TSource> source, int threshold);
```
### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains elements to be counted.

**`threshold`**
<br/> The minimum number of elements, the sequence must have.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` the elements in the array are more than or equal to the threshold; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)

`threshold` is negative.

### Example

The following code example demonstrates how to use [AtLeast()](#atleast) to determine whether the element are at least equal to a given treshold.

```csharp

int[] enoughElements = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
enoughElements.AtLeast(8);
//=> true

int[] notEnoughElements = new int[]{1, 2, 3};
notUniqueSource.AtLeast(5);
//=> false
````
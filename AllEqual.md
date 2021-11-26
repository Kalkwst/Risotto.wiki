# Definition

Checks if all elements in the sequence are equal.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [AllEqual()](#allequal)
- [AllEqual(IEqualityComparer<T> comparer)](#allequaliequalitycomparert-comparer)
- [AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate)
- [AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> comparer)](#allequalfunctsource-tvalue-predicate-iequalitycomparertvalue-comparer)

# Overloads

| Overload                                                                                                                                                  | Description                                                                                                                                                                                          |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [AllEqual()](#allequal)                                                                                                                                   | Iterates through all of the elements in the sequence and validates if they are all equal.                                                                                                            |
| [AllEqual(IEqualityComparer<T> comparer)](#allequaliequalitycomparert-comparer)                                                                           | Iterates through all of the elements in the sequence and validates if they are all equal based on the provided `comparer`.                                                                           |
| [AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate)                                                                        | Iterates through all of the elements in the sequence and validates if they are all equal, after applying the provided `predicate` on each element of the sequence.                                   |
| [AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> predicate)](#allequalfunctsource-tvalue-predicate-iequalitycomparertvalue-predicate) | Iterates through all of the elements in the sequence and validates if they are all equal, after applying the provided `predicate` on each element of the sequence, based on the provided `comparer`. |

# AllEqual()

Determines whether all of the elements in the sequence are equal.

```csharp
public static bool AllEqual<TSource>(this IEnumerable<TSource> source);
```
### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all equal.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` if all of the source sequence elements are equal; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

### Example

The following code example demonstrates how to use [AllEqual()](#allequal) to determine whether all of the elements in a sequence are equal.

```csharp
int[] equalSource = new int[]{1, 1, 1, 1, 1, 1, 1, 1, 1};
equalSource.AllEqual()
//=> true

int[] notEqualSource = new int[]{1, 1, 1, 2, 1, 1, 1, 1};
//=> false
```

### Remarks

Enumeration is terminated as soon as a non-matching element is found.

Elements are compared to the first value of the sequence by using the default equality comparer [EqualityComparer<T>.Default](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.equalitycomparer-1.default?view=net-6.0)

# AllEqual(IEqualityComparer<T> comparer)

Determines whether all of the elements of the sequence are equal, by using a specified [IEqualityComparer<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0), for `T`, the type of values in the sequence.

```csharp
public static bool AllEqual<TSource>(this IEnumerable<TSource> source, IEqualityComparer<TSource> comparer);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all equal.

**`comparer`** [IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0) \<TSource\>
<br/> An equality comparer to compare values.


### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` if all of the source sequence elements are equal; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

\- or -

`comparer` is `null`

### Example

The following code example demonstrates how to implement an equality comparer that can be used in the [AllEqual(IEqualityComparer<T> comparer)](#allequaliequalitycomparert-comparer) method.

```csharp
public class Resident
{
    public string Name { get; set; }
    public string ResidentId { get; set; }
    public string ApartmentId { get; set; }
}

class ResidentComparer : IEqualityComparer<Resident>
{
    // Residents are equal if their names and ResidentIds are equal.
    public bool Equals(Resident x, Resident y)
    {
        // Check whether the compared objects reference the same data.
        if (Object.ReferenceEquals(x, y))
            return true;

        // Check whether any of the compared objects is null.
        if (Object.ReferenceEquals(x, null) || Object.ReferenceEquals(y, null))
            return false;
        
        // Check whether the residents' properties are equal.
        return x.Name == y.Name && x.ResidentId == y.ResidentId;
    }

    // If Equals() returns true for a pair of objects
    // then GetHashCode() must return the same value for these objects.

    public int GetHashCode(Resident resident)
    {
        // Check whether the object is null
        if (Object.ReferenceEquals(resident, null))
            return 0;
        
        // Get hash code for the Name field if it is not null.
        int hashResidentName = resident.Name == null ? 0 : resident.Name.GetHashCode();

        // Get hash code for the ResidentId field if it is not null.
        int hashResidentId = resident.ResidentId == null ? 0 : resident.ResidentId.GetHashCode();

        // Get hash code for the ApartmentId field
        int hashApartmentId = resident.ResidentId.GetHashCode();

        //Calculate the hash code for the resident.
        return hashResidentName ^ hashResidentId ^ hashApartmentId;
    }
}
```

After you implement this comparer, you can use a sequence of `Resident` values in the [AllEqual](#allequaliequalitycomparert-comparer) method as shown in the following example:

```csharp
Resident[] residentsEqual = { 
    new Resident {
        Name = "John Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "16f82398-270d-4108-8c80-a877a7d4445b"
        },

    new Resident {
        Name = "John Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "16f82398-270d-4108-8c80-a877a7d4445b"
    },
    
    new Resident {
        Name = "John Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "3cede0e8-5229-484c-931d-be2d1901199a"
    }
}

Resident[] residentsNotEqual = { 
    new Resident {
        Name = "John Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "16f82398-270d-4108-8c80-a877a7d4445b"
    },

    new Resident {
        Name = "Michael Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "16f82398-270d-4108-8c80-a877a7d4445b"
    },
    
    new Resident {
        Name = "John Doe", 
        ResidentId = "547e95f0-e237-4b1b-8985-268d570abdc1",
        ApartmentId = "3cede0e8-5229-484c-931d-be2d1901199a"
    }
};

ResidentComparer resComp = new ResidentComparer();

bool areAllEqualFirst = residentsEqual.AllEqual(resComp);
bool areAllEqualSecond = residentsNotEqual.AllEqual(resComp);

Console.WriteLine("First? "+areAllEqualFirst);
Console.WriteLine("Second? "+areAllEqualSecond);

/*
    This code produces the following output:

    First? True
    Second? False
*/

```

### Remarks

Enumeration is terminated as soon as a non-matching element is found.

# AllEqual(Func<TSource, TValue> predicate)

Determines whether all of the elements of the sequence are equal, after applying a transformation on each element of the sequence, using the provided `predicate`.

```csharp
public static bool AllEqual<TSource, TValue>(IEnumerable<TSource> source, Func<TSource, TValue> predicate);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

**`TResult`**
<br/>The type of the value returned by the `predicate`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all equal.

**`predicate`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TResult\>
<br/> A transform function to apply to each element.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` if all of the source sequence elements are equal; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

\- or -

`predicate` is `null`

### Example

The following code example demonstrates how to use [AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate) to determine whether all of the elements in a sequence are equal, after projecting a `predicate` over the sequence.

```csharp
int[] equalValues = new int[]{2, 2, 2, 2, 2, 2, 2, 2, 2, 2};
equalValues.AllEqual(x => x * x);
//=> True

IEnumerable<int> nonEqualValues = Enumerable.Range(1, 10);
nonEqualValues .AllEqual(x => x * x);
//=> False
```

### Remarks

Enumeration is terminated as soon as a non-matching element is found.

# AllEqual(Func<TSource, TValue> predicate, IEqualityComparer<TValue> comparer)

Determines whether all of the elements of the sequence are equal by using a specified [IEqualityComparer<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0), after applying a transformation on each element of the sequence, using the provided `predicate`.

```csharp
public static bool AllEqual<TSource, TValue>(IEnumerable<TSource> source, Func<TSource, TValue> predicate, IEqualityComparer<TValue> comparer);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

**`TResult`**
<br/>The type of the value returned by the `predicate`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all equal.

**`predicate`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, TResult\>
<br/> A transform function to apply to each element.

**`comparer`** [IEqualityComparer](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0) \<TSource\>
<br/> An equality comparer to compare values.

### Returns
[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=net-6.0)

`true` if all of the source sequence elements are equal; `false` otherwise.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)

`source` is `null`

\- or -

`predicate` is `null`

\- or -

`comparer` is `null`

### Example

The following code example demonstrates how to use [AllEqual(Func<TSource, TValue> predicate)](#allequalfunctsource-tvalue-predicate) to determine whether all of the elements in a sequence are equal, after projecting a `predicate` over the sequence, with a custom [IEqualityComparer<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.iequalitycomparer-1?view=net-6.0).

```csharp
int[] equalValues = new int[]{1, 2, 3, 4, 5};
equalValues.AllEqual(x => x * x, new ModuloComparer());
//=> True

int[] nonEqualValues = new int[]{1, 2, 3, 4, 5};
nonEqualValues.AllEqual(x => x * x * x, new ModuloComparer());
//=> False
```

### Remarks

Enumeration is terminated as soon as a non-matching element is found.
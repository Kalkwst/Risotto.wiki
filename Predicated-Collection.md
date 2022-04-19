# PredicatedCollection Class

## Definition
Namespace: Risotto.Collections

Decorates another [ICollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?view=net-6.0) to validate that additions match a specified predicate.

**On this page**

```csharp
public class PredicatedCollection<T> : Risotto.Collections.AbstractCollectionDecorator<T>
```

### Type Parameters
**`T`**
<br/>The type of the elements in the collection.

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object?view=net-6.0) -> [ICollection<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.icollection?view=netframework-4.8) -> [AbstractCollectionDecorator](sd) -> PredicatedCollection<T>

Derived

## Examples

The following example demonstrates how to create a `PredicatedCollection` using the provided factory method. In this example, the `List` contains only valid elements.

```csharp
using System;
using System.Collections.Generic;
using Risotto.Collection;
using Risotto.Functors;

public class Example
{
    public static void Main()
    {
        // Create a list of strings
        List<string> strings = new List<string>();

        // Add some strings to the list
        strings.Add("hello");
        strings.Add("world");
        string.Add("banana");

        // Create a new NotNullPredicate instance to validate the input to the collection
        NotNullPredicate<string> predicate = new NullPredicate<string>();

        // Create a new PredicatedCollection
        PredicatedCollection<string> collection = PredicatedCollection<string>.GetCollection(list, predicate);

        // Display the elements added to the collection. Since no element is null there should be 3
        // strings in the collection
        foreach(string str in collection)
        {
            Console.WriteLine(str);
        }

        /*
            hello
            world
            banana
        */
    }
}
```

The following example demonstrates that the `PredicatedCollection` will throw an `ArgumentException` if the decorated `ICollection` contains an invalid element. In this example, `List` contains a null value.

```csharp
using System;
using System.Collections.Generic;
using Risotto.Collection;
using Risotto.Functors;

public class Example
{
    public static void Main()
    {
        // Create a list of strings
        List<string> strings = new List<string>();

        // Add some strings to the list
        strings.Add("hello");
        strings.Add("world");

        // This element is going to break the validation
        string.Add(null);

        // Create a new NotNullPredicate instance to validate the input to the collection
        NotNullPredicate<string> predicate = new NullPredicate<string>();

        // Create a new PredicatedCollection
        // This will throw an ArgumentException since there was a null element in the decorated collection
        PredicatedCollection<string> collection = PredicatedCollection<string>.GetCollection(list, predicate);
    }
}

```

The following example demonstrates how to decorate a new empty list, add, remove and insert a simple object in a PredicatedList.

```csharp
using System;
using System.Collections.Generic;
using Risotto.Collection;
using Risotto.Functors;

public class PCPart : IEquatable<PCPart>
{
    public int PartId { get; set; }

    public string PartName { get; set; }

    public override string ToString()
    {
        return "ID: " + PartId + " Name: " + PartName;
    }

    public override bool Equals(object obj)
    {
        if (obj == null || GetType() != obj.GetType())
        {
            return false;
        }

        PCPart objAsPart = obj as PCPart;
        if (objAsPart == null)
            return false;
        else
            return base.Equals(obj);
    }

    public override int GetHashCode()
    {
        return PartId;
    }

    public bool Equals(PCPart other)
    {
        if (other == null)
            return false;

        return (this.PartId.Equals(other.PartId));
    }
}
```
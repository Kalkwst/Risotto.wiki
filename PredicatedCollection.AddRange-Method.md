# PredicatedCollection\<T\>.AddRange(IEnumerable\<T\>) Method

## Definition
Namespace: Risotto.Collections

**In this article**

  [Definition](#definition)

  [See also](#see-also)

Adds the elements of the specified collection to the PredicatedCollection<T> after each element is validated by the collection's predicate.

```csharp
public void AddRange(System.Collections.Generic.IEnumerable<T> collection);
```

### Parameters

**`collection`** [IEnumerable\<T\>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)

The collection whose elements should be added to the [PredicatedCollection\<T\>](https://github.com/Kalkwst/Risotto/wiki/Predicated-Collection). The collection itself cannot be `null`, but it can contain elements that are null if type `T` is a reference type.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception?view=net-6.0)

The collection's internal predicate did not evaluate the item as `true`.

## See also

- [IPredicate]()
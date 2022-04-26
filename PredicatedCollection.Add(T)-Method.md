# PredicatedCollection\<T\>.Add(T) Method

## Definition
Namespace: Risotto.Collections

**In this article**

  [Definition](#definition)

  [See also](#see-also)

Adds an item to the PredicatedCollection<T> after it is validated by the collection's predicate.

```csharp
public void Add(T item);
```

### Parameters

**`item`** T

The object to add to the [PredicatedCollection\<T\>](https://github.com/Kalkwst/Risotto/wiki/Predicated-Collection).

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception?view=net-6.0)

The collection's internal predicate did not evaluate the item as `true`.

## See also

- [IPredicate]()
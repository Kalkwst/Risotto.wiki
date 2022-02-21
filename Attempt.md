# Definition

Asserts that all elements of the sequence are handled properly, otherwise throws an [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0)

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Attempt(Func<TSource, bool> fn)](#attemptfunctsource-bool-fn)
- [Attempt(Func<TSource, bool> fn, Func<TSource, Exception> errorHandler)](#attemptfunctsource-bool-fn-functsource-exception-errorhandler)
  
# Overloads

| Overload                                                                   | Description                                                                                                                                                                                                |
| :------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Attempt(Func<TSource, bool> fn)](#attemptfunctsource-bool-fn)                               | Asserts that all elements of the sequence are handled properly, otherwise throws an [InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-6.0) |
| [Attempt(Func<TSource, bool> fn, Func<TSource, Exception> errorHandler)](#attemptfunctsource-bool-fn-functsource-exception-errorhandler) | Asserts that all elements of the sequence are handled properly, otherwise throws an [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0) provided by the `errorHandler`  |

# Attempt(Func<TSource, bool> fn)

Asserts that all elements of the sequence are handled properly, otherwise throws an [InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-6.0)

```csharp
public static IEnumerable<TSource> Attempt<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> fn);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters

**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all valid.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, bool\>
<br/> A predicate function that asserts an element of the source sequence for a condition.

### Returns 
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>

the original sequence.

### Exceptions
[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception?view=net-6.0)

One or more elements in the sequence do not pass the `fn` validation

### Example

The following code example demonstrates how to use [Attempt(Func<TSource, bool> fn)](#attemptfunctsource-bool-fn) to determine whether all of the elements in a sequence are handled properly.

```csharp
var source = new int[] { 3, 9, 27, 81, 243 };
var asserted = source.Attempt(x => x % 3 == 0);
//=> int[]{ 3, 9, 27, 81, 243 }
```

```csharp
var source = new int[] { 2, 4, 6, 7, 8 };
source.Attempt(x => x % 2 == 0).Purge();
//=> throws InvalidOperationException
```

### Remarks

Enumeration is terminated as soon as an invalid element is found.

# Attempt(Func<TSource, bool> fn, Func<TSource, Exception> errorHandler)

Asserts that all elements of the sequence are handled properly, otherwise throws an [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0) provided by the `errorHandler`.

```csharp
Attempt(Func<TSource, bool> fn, Func<TSource, Exception> errorHandler);
```

### Type Parameters

**`TSource`**
<br/>The type of the elements of `source`.

### Parameters

**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence of values to determine if they are all valid.

**`fn`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, bool\>
<br/> A predicate function that asserts an element of the source sequence for a condition.

**`errorHandler`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<TSource, Exception\>
<br/> A predicate function that returns the [Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0) to be thrown.

### Returns 
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>

the original sequence.

### Exceptions
[Exception](https://docs.microsoft.com/en-us/dotnet/api/system.exception?view=net-6.0)

One or more elements in the sequence do not pass the `fn` validation

### Example

The following code example demonstrates how to use [Attempt(Func<TSource, bool> fn, Func<TSource, Exception> errorHandler)](#attemptfunctsource-bool-fn-functsource-exception-errorhandler) to determine whether all of the elements in a sequence are handled properly.

```csharp
var sequence = new int[] { 2, 4, 6, 7, 8 };
source.Attempt(x => x % 2 == 0, invalid => new InvalidValueException(invalid)).Purge();
//=> throws InvalidValueException
```

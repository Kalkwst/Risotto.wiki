# Definition

Extracts a portion of the `source` sequence into a new sequence selected from `start` to `end` (including `end`), where `start` and `end` represent the index of items in that sequence.

**In this page**

- [Definition](#definition)
- [Overloads](#overloads)
- [Slice<TSource>(int start, int end)](#slicetsourceint-start-int-end)

# Overloads
|Overload|Description|
|:---|:---|
|[Slice<TSource>(int start, int end)](#slicetsourceint-start-int-end)|Extract a portion of the `source` sequence into a new sequence from `start` to `end`.|

# Slice<TSource>(int start, int end)

Extracts a portion of the `source` sequence into a new sequence selected from `start` to `end` (including `end`), where `start` and `end` represent the index of items in that sequence.

```csharp
public static IEnumerable<TSource> Slice<TSource>(this IEnumerable<TSource> source, int start, int end);
```

### Type Parameters

**`TSource`**
<br/> The type of the elements of the original sequence

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> The source sequence.

**`start`** [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> A zero-based index at which to start the extraction. 

**`end`** [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> A zero-based index at which to end the extraction. 

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TResult\>
<br/> A new enumerable containing the extracted elements.

### Exceptions
[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

### Example

The following code examples demonstrate the use of [Slice<TSource>(int start, int end)](#slicetsourceint-start-int-end) with various `start` and `end` options.

```csharp
string[] animals = new string[] { "ant", "bison", "camel", "duck", "elephant" };

animals.Slice(2, 4);
//=> [ "camel", "duck", "elephant" ]

animals.Slice(2, 3);
//=> [ "camel", "duck" ]

animals.Slice(1, 4);
//=> [ "bison", "camel", "duck", "elephant" ]

animals.Slice(-2, 3);
//=> [ "duck", "elephant" ]

animals.Slice(2, -1);
//=> [ "camel", "duck", "elephant" ]

animals.Slice(0, 30);
//=> [ "ant", "bison", "camel", "duck", "elephant" ]
```

### Remarks

A negative `start` index can be used, indicating an offset from the end of the sequence. If `start` is greater than the index range of the sequence, an empty array is returned.

A negative `end` index can be used, indicating an offset from the end of the sequence. If `end` is greater than the length of the sequence, `slice` extracts through to the end of the sequence.
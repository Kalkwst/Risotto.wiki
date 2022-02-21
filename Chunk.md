# Definition

Batches the source sequence into sized chunks and optionally applies a projection on each chunk.

**In this page**
- [Definition](#definition)
- [Overloads](#overloads)
- [Chunk(int chunkSize)](#chunkint-chunksize)
- [Chunk(int chunkSize, Func<IEnumerable<TSource>, TResult>> projector)](#chunkint-chunksize-funcienumerabletsource-tresult-projector)

# Overloads

|Overload|Description|
|:--|:--|
|[Chunk(int chunkSize)](#chunkint-chunksize)|Batches the source sequence into sized chunks.|
|[Chunk(int chunkSize, Func<IEnumerable<TSource>, TResult> projector)]()|Batches the source sequence into sized chunks and applies a projection to each chunk.|

# Chunk(int chunkSize)

Batches the source sequence into sized chunks.

```csharp
public static IEnumerable<IEnumerable<TSource>> Chunk<TSource>(this IEnumerable<TSource> source, int chunkSize);
```

### Type Parameters

**`TSource`**
<br/> The type of the elements of `source`.

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains the elements to be splitted into batches.

**`chunkSize`**
<br/> The maximum number of elements in the batch.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<IEnumerable\<TSource\>\>
<br/> A sequence of equally sized chunks containing elements of the source collection.

### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)
<br/> if `chunkSize` is **less than or equal to** `0`

### Example

The following code example demonstrates how to use [Chunk(int chunkSize)](#chunkint-chunksize) to batch a sequence into sized chunks.

```csharp
var result = new int[] { 0, 1, 1, 2, 3, 5, 8, 13, 21 }.Chunk(3);

using var reader = result.GetReader();
reader.Read();
//=> { 0, 1, 1 }

reader.Read();
//=> { 2, 3, 5 }

reader.Read();
//=> { 8, 13, 21 }

reader.ReadEnd();
```

### Remarks

This function uses deferred execution and streams its results.

When more than one chunk is streamed, all chunks **except the last** is guaranteed to have `chunkSize` elements.
The last chunk may be smaller depending on the remaining elements in the `source` sequence.

**Warning**: Each chunk is pre-allocated to `chunkSize` elements. If `chunkSize` is set to a very large value, it can lead to an [OutOfMemoryException](https://docs.microsoft.com/en-us/dotnet/api/system.outofmemoryexception?view=net-6.0)

# Chunk(int chunkSize, Func<IEnumerable<TSource>, TResult>> projector)

Batches the source sequence into sized chunks and applies a projection to each chunk.

### Type Parameters

**`TSource`**
<br/> The type of the elements of `source`.

**`TResult`**
<br/> The type of the elements after the projection is applied on each batch

### Parameters
**`source`** [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0) \<TSource\>
<br/> A sequence that contains the elements to be splitted into batches.

**`chunkSize`** [int](https://docs.microsoft.com/en-us/dotnet/api/system.int32?view=net-6.0)
<br/> The maximum number of elements in the batch.

**`projector`** [Func](https://docs.microsoft.com/en-us/dotnet/api/system.func-2?view=net-6.0) \<IEnumerable\<TSource\>, TResult\>
<br/> The projection to apply to each bucket.

### Returns
[IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=net-6.0)\<TResult\>
<br/> A sequence of projected chunks.

### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `source` is `null`

-or-

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception?view=net-6.0)
<br/> if `chunkSize` is **less than or equal to** `0`

-or-

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception?view=net-6.0)
<br/> `projector` is `null`

### Example

The following code example demonstrates how to use [Chunk(int chunkSize, Func<IEnumerable<TSource>, TResult>> projector)](#chunkint-chunksize-funcienumerabletsource-tresult-projector) to batch a sequence into sized chunks.

```csharp
var result = new int[] { 0, 1, 1, 2, 3, 5, 8, 13, 21 }.Chunk(3, batch => batch.Sum());
//=> { 2, 10, 42 }
```

### Remarks

This function uses deferred execution and streams its results.

When more than one chunk is streamed, all chunks **except the last** is guaranteed to have `chunkSize` elements.
The last chunk may be smaller depending on the remaining elements in the `source` sequence.

**Warning**: Each chunk is pre-allocated to `chunkSize` elements. If `chunkSize` is set to a very large value, it can lead to an [OutOfMemoryException](https://docs.microsoft.com/en-us/dotnet/api/system.outofmemoryexception?view=net-6.0)
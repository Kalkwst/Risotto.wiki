# Risotto.Collections Namespace

Contains interfaces and classes that decorate and enhance various collections of objects, such as lists, queues and dictionaries.

**In this page**
- [Classes](#classes)

## Classes

|Class|Description|
|:--|:--|
|AbstractCollectionDecorator|Provides the `abstract` base class for decorating [ICollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?view=net-6.0) instances|
|PredicatedCollection|Decorates another [ICollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1?view=net-6.0) to validate that additions match a specified predicate|
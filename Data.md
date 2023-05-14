**Data** - Immutable data types with value semantics.
<br/><br/>

Data is an immutable type with value semantics having the following properties:

* Implemented as a C# `record` 
* All fields and properties are read only (unless they are non public and marked by `[FIgnore]`)
* All fields and properties always hold the same value for the lifetime of the object (unless marked by `[FIgnore]`)
* All method arguments are themselves Data (unless marked by `[FIgnore]`)
* Overriding Equals, GetHashCode, operator== or operator != must be marked by `[FIgnore]` and preserve value semantics
 
<br/>

The following core types are immutable with value semantics and are therefore considered by the `F` as Data: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`.
<br/><br/>
All `F` [collections](https://github.com/kofifus/F/wiki/Collections) are Data 
<br/><br/>


**Data** - Immutable data types with value semantics.
<br/><br/>

A Data type is an immutable class with value semantics having the following properties:

* Implemented as a C# `record` 
* All fields and properties are read only (unless they are non public and marked by `[FIgnore]`)
* All fields and properties always hold the same value for the lifetime of the object (unless they are non public and marked by `[FIgnore]`)
* All method arguments are themselves Data (unless marked by `[FIgnore]`)

If the record overrides Equals, GetHashCode, operator== or operator != make sure that:
* `Equals(o2)` returns true if and only if:
  - this and o2 are of the exact same type (equal `GetType()` )
  - all fields and properties of this and o2 always return equal values. (unless they are non public and marked by `[FIgnore]`)
  - `o2.GetHashCode()` always return the same value as `this.GetHashCode()`
* `operator==(o1, o2)` always returns the same as `object.Equals(o1, o2)`
* `operator!=(o1, o2)` always returns the same as `!object.Equals(o1, o2)`
* `GetHashCode()` always return the same value
<br/>

`[FIgnore]` allows Data objects to have non-public mutable members. This is often used to cache values the first time they are calculated (ie the hashcode). In this case care should be taken that `Equals` and `GetHashCode` still provide correct value semantics.

The following core types are immutable with value semantics and are therefore considered by the `F` as Data: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`.
<br/><br/>
The following types introduced by `F` are Data: `Seq`, `Set`, `Map`, `Que`, `Arr`<br>
<br/><br/>


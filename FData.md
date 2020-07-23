**FData** - Immutable data types with value semantics.
<br/><br/>

An `FData` type declares that it is immutable with value semantics.

That is it once constructed: 
* all public fields always return the same values
* all public properties always return the same values
* `Equals(o2)` will return true iff:
  - this and o2 are of the exact same type (equal `GetType()` )
  - all public fields of this and o2 always return equal values
  - all public properties of this and o2 always return equal values
* `operator==(o1, o2)` always returns the same as `object.Equals(o1, o2)`
* `operator!=(o1, o2)` always returns the same as `!object.Equals(o1, o2)`
* `GetHashCode()` always return the same value
<br/><br/>

Note that `FData` objects can have non-public mutable (not readonly) fields as well as properties with non-public setters. This is often used to cache values the first time they are calculated (an example is the hash code cached by `FData` itself). In this case care should be taked the type still abides by the `FData` contract above.
<br/><br/>

In addition to all types deriving from `FData<T>` (`FRecord`, `FList`, etc), the following core types stand by the `FData` contract (immutable with value semantics) and are therefore considered by the framework as `FData`: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`. 
<br/><br/>

`FData` is also the name of a static class with a single static function `FData.IsFData(Type)` which will return true iff a type is `FData` (deriving from `FData<T> or is one of the special basic/core types above). `F` is using `IsFData` for runtime type checks in Debug mode.
  


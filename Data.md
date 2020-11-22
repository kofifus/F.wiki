**Data** - Immutable data types with value semantics.
<br/><br/>

An Data type declares that it is immutable with value semantics implemented as C# records that constructed: 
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

Note that Data objects (records) can have non-public mutable (not readonly) members. This is often used to cache values the first time they are calculated (ie the hashcode). In this case care should be taken the type still abides by the `Data` contract above, by implementing user defined `Equals` and `GetHashCode`.
<br/><br/>
The following core types are immutable with value semantics and are therefore considered by the `F` as Data: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`.
<br/><br/>
The following types introduced by `F` are Data: Seq, <br>
<br/><br/>

***

<br/>

**Data** is also the name of a static class with the following member:

`Data.AssertF()` - Can optionally be called when the program starts. In Debug mode it will go over all types in the assembly and throw exceptions if they break `F` rules (ie non static classes, records with mutable members etc)

Any non-public mutable method are described above must be marked with the `[AllowMutable]` attribute for `AssertF` to approve the type.

Inevitably some framework classes have to be used which break `F` rules (mutable classes ie razor pages), in these cases mark those classes with the `[AllowMutable]` attribute for `AssertF` to approve the type.
 
For classes inheriting `DbContext` it is necessary to manually turn them from classes to records.
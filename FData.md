**FData** is the abstract base class of all Data types/objects.
<br/><br/>

By Deriving from `FData` a type declares that it is immutable with value semantics.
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

In addition to all types deriving from `FData` (`FRecord`, `FList`, etc), the following core types stand by the `FData` contract (immutable with value semantics) and are therefore considered by the framework as `FData`: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`. To determine if a type is `FData` use `FData.IsFData(Type)`.
<br/><br/>

While there should not be a need to derive new types from `FData` (`FWrapper` is designed for that). You can do so:
* Derive `T` from `FData<T>`
* Make sure `T` agrees to the `FData` contract above (is immutable with value semantics)
* implement `public override bool FEquals(object o)` to return true iff `this` and `(T)o` are equal by value. `o` is guaranteed here to have: `T!=null`,  `GetType()=typeof(T)`, and `this.GetHashCode()==`o.GetHashCode()` 
* implement `public override int FHashCode()` to return a hashcode calculated using the object's value. The result is cached by `FData` so that `FHashCode` is only ever called once per object.
<br/><br/>


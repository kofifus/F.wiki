**FData** is the abstract base class of all Data types/objects.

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

Note that `FData` objects can have non-public mutable fields/properties (not readonly) fields as well as properties with non-public setters as well as properties with public getters but non-public setters.  



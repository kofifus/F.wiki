**Data** - Immutable data types with value semantics.
<br/><br/>

A Data type is an immutable class with value semantics:
* implements `IEquatable<T>` (ie a record)
* all fields and properties are read only `readonly`, `{get;}` or `{get; init;}`. (unless they are non public and marked by `[FIgnore]`)
* all fields and properties always return the same values. (unless they are non public and marked by `[FIgnore]`)
* `GetHashCode()` always return the same value
* `Equals(o2)` returns true if and only if:
  - this and o2 are of the exact same type (equal `GetType()` )
  - all fields and properties of this and o2 always return equal values. (unless they are non public and marked by `[FIgnore]`)
  - `o2.GetHashCode()` always return the same value as `this.GetHashCode()`
* `operator==(o1, o2)` always returns the same as `object.Equals(o1, o2)`
* `operator!=(o1, o2)` always returns the same as `!object.Equals(o1, o2)`
<br/>

`[FIgnore]` allows Data objects to have non-public mutable members. This is often used to cache values the first time they are calculated (ie the hashcode). In this case care should be taken that `Equals` and `GetHashCode` still provide correct value semantics..

The following core types are immutable with value semantics and are therefore considered by the `F` as Data: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`.
<br/><br/>
The following types introduced by `F` are Data: `Seq`, `Set`, `Map`, `Que`, `Arr`<br>
<br/><br/>

***

<br/>

**Data** is also the name of a static class with the following member:

`Data.AssertF(Func<Type, bool>? IgnoreFunc=null, Func<Type, bool>? ApproveFunc=null)` - Can optionally be called when the program starts. In Debug mode only it will go over all types in the assembly and throw exceptions if they break `F` rules.

Inevitably some framework classes have to be used which break `F` rules (mutable classes ie razor pages), in these cases mark those classes with the `[FIgnore]` for `AssertF` to skip them when testing.
 
For classes inheriting `DbContext` it is best to manually turn them from classes to records.

`IgnoreFunc` if given will force `AssertF` to treat all types for which it returns `true` as if they were marked with `[FIgnore]`, a sample case is ignoring compiler generated Razor types whose code is not available:

```
var razorCompiledTypes = Assembly.GetExecutingAssembly().CustomAttributes
  .Where(customAttributeData => customAttributeData.AttributeType.Name == "RazorCompiledItemAttribute")
  .Select(customAttributeData => customAttributeData.ConstructorArguments)
  .Where(constructorArguments => constructorArguments.Any())
  .Where(constructorArguments => constructorArguments[0].Value is Type)
  .Select(constructorArguments => (constructorArguments[0].Value as Type)!);
Func<Type, bool> razorCompilerGenerated = type => razorCompiledTypes.Contains(type);
F.Data.AssertF(razorCompilerGenerated);
```

`ApproveFunc` if given will force `AssertF` to ignore all types for which it returns `true` as if they were Data (and so are accepted of the types for Fields etc)

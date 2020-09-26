**Data** - Immutable data types with value semantics.
<br/><br/>

An Data type declares that it is immutable with value semantics.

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
Note that Data objects can have non-public mutable (not readonly) memebers (which have to be marked with [AllowMutable]). This is often used to cache values the first time they are calculated (ie the hashcode). In this case care should be taken the type still abides by the `Data` contract above.
<br/>
In addition to all types deriving from `Data<T>` (`Seq`, `Wrapper` etc), the following core types are immutable with value semantics and are therefore considered by the `F` as Data: `byte`, `sbyte`, `short`, `int`, `long`, `ushort`, `uint`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, `DateTime`, `TimeSpan`, `DateTimeOffset`, `DBNull`, `Guid`, `Uri`, `Version`, `void`, `Enum`, `Tuple` and `Delegate`.<br>
You can add other types to this list by setting `Data.IsApprovedData`
<br/><br/>

***

<br/>
**Data** is also the name of a static class with the following members:
<br/>
`Data.AssertIsData()` - Should be called when the program starts. In Debug mode it will go over all types in the assembly and throw exceptions if they break 'F' rules (ie non static classes, records with mutable members etc)

`IsApprovedData` - Can be set to a function that determines if `AssertIsData` should regard a type as Data without further checking. This is rarely needed.

`IsWhitelisted` - Can be set to a function that determines if `AssertIsData` should ignore a type even though it is not Data. Exceptions will still be thrown if the type is used in records or as generic parameter (ie for `Seq`). Below is a typical example for an Asp.NET project:

```
      F.Data.IsWhitelisted = t => {
        string fullName = (t.FullName ?? ""), baseFullName = (t.BaseType?.FullName ?? ""), ns = (t.Namespace ?? ""), name = (t.Name ?? ""), baseName = (t.BaseType?.Name ?? "");

        return fullName == "DashServer.Areas.Identity.Pages.Account.LoginModel+InputModel"
        || baseFullName == "Microsoft.AspNetCore.Mvc.RazorPages.PageModel"
        || baseFullName == "Microsoft.AspNetCore.SignalR.Hub"
        || ns == "Microsoft.AspNetCore.SignalR.Client"
        || baseFullName == "Microsoft.AspNetCore.Hosting.WindowsServices.WebHostService"
        || baseFullName == "Microsoft.EntityFrameworkCore.Migrations.Migration"
        || baseFullName == "Microsoft.AspNetCore.Identity.EntityFrameworkCore.IdentityDbContext"
        || baseFullName == "Microsoft.EntityFrameworkCore.Infrastructure.ModelSnapshot"
        || name == "Startup";
      };
      F.Data.AssertF();
```


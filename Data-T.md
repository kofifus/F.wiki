**Data&lt;T&gt;** is the abstract base of `Data` types
<br/><br/>

By deriving from `Data<T>` a type declares that it agrees to the Data contract (immutable with value semantics).

`F` collections and `Wrapper` derive from `Data<T>`

It can be useful to derive new types from `FData` to encapsulate types which are otherwise not 
While there should not be a need to derive new types from `FData` (`FWrapper` is designed for that). You can do so:

* Derive `T` from `Data<T>`
* Make sure `T` agrees to the `FData` contract above (is immutable with value semantics)
* implement `public override bool FEquals(object o)` to return true iff `this` and `(T)o` are equal by value. `o` is guaranteed here to have: `T!=null`,  `GetType()=typeof(T)`, and `this.GetHashCode()==o.GetHashCode()` 
* implement `public override int FHashCode()` to return a hashcode calculated using the object's value. The result is cached by `FData` so that `FHashCode` is only ever called once per object.

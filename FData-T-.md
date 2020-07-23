**FData<T>** is the abstract base of `FData` types
<br/><br/>

By deriving from `FData<T>` a type declares that it agrees to the `FData` contract (immutable with value semantics). hile there should not be a need to derive new types from `FData` (`FWrapper` is designed for that). You can do so:

* Derive `T` from `FData<T>`
* Make sure `T` agrees to the `FData` contract above (is immutable with value semantics)
* implement `public override bool FEquals(object o)` to return true iff `this` and `(T)o` are equal by value. `o` is guaranteed here to have: `T!=null`,  `GetType()=typeof(T)`, and `this.GetHashCode()==o.GetHashCode()` 
* implement `public override int FHashCode()` to return a hashcode calculated using the object's value. The result is cached by `FData` so that `FHashCode` is only ever called once per object.
<br/><br/>



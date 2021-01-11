**State** - Access and mutation of stored Data
<br/><br/>

The abstract class `State<T>` and the interfaces it inherits provide 3 ways of accessing a state (internal Data value they hold).<br/>
Note that T is assumed to be Data (immutable with value semantics).
Concrete classes deriving from `State<T>` define side effects for access/mutation (ie `LockedState<T>` implements thread safety via locking).

**1**&nbsp;&nbsp;Using the `Val` property of the `IStateVal` interface:

```
public interface IStateVal<T> {
  T Val { get; }
}
```

Usage:

```
SomeState.Val
```

`Val` is used to read the state value. As `T` is Data, it cannot be changed so `Val` cannot change the state.<br/>
No side effects defined by concrete classes deriving from `State<T>` (i.e locking) are invoked when calling `Val`, so that for example in the case of locking, the value returned by `Val` can become stale if the state is modified (using `Ref`).
<br/><br/>

**2**&nbsp;&nbsp;Using the `In` method of the `IStateIn` interface:

```
public delegate void ActionIn<T>(in T r1);
public delegate RES FuncIn<T, RES>(in T r1);

public interface IStateIn<T> : IStateVal<T> {
  void In(ActionIn<T> f);
  TRES In<TRES>(FuncIn<T, TRES> f);
}
```

Usage:

```
SomeState.In((in SomeType val) => { /* do something with val ; */ });
var x= SomeState.In((in SomeType val) => { /* do something with val ; return some value; */ });
```

`In` is used to read the state value. It accepts a function that takes the state value as read-only.<br/>
As `T` is Data and read-only inside the lambda, it cannot be changed so `In` cannot change the state. However (unlike `Val`) side effects defined by concrete classes deriving from `State<T>` (i.e locking) _are_ invoked so that for example in the case of locking, the value returned by `Val` _cannot_ become stale while inside the `In` lambda.
<br/><br/>

**3**&nbsp;&nbsp;Using the `Ref` method of the `IStateRef` interface:

```
public delegate void ActionRef<T>(ref T r1);
public delegate RES FuncRef<T, RES>(ref T r1);

public interface IStateRef<T> : IStateIn<T>  {
  void Ref(ActionRef<T> f);
  TRES Ref<TRES>(FuncRef<T, TRES> f);
}
```

Usage:

```
SomeState.Ref((ref SomeType val) => { /* do something with val including assigning to it; */ });
var x= SomeState.Ref((ref SomeType val) => { /* do something with val including assigning to it ; return some value; */ });
```

`Ref` is used to mutate the state. It accepts a function that takes the state value as a ref. Assigning to the state value inside the lambda modifies the internal state. Side effects defined by concrete classes deriving from `State<T>` (i.e locking) _are_ invoked.

<br/><br/>

***

<br/><br/>
To derive a concrete class from `State<T>` implement the methods:

```
abstract public void PreAction(in T preState);
abstract public void PostAction(in T preState, in T postState);
```

`PreAction` can do something before `In` or `Ref` access the state - ie acquire a lock, or do some journaling.<br/>
`PostAction` can do something after `In` or `Ref` access the state - ie release lock, or do some journaling.<br/><br/>
Note that `PostAction` is called even in the case of an exception thrown.<br/>
<br/>
 
`State<T>` also define an internal abstract class `Combine<T2>` which is used by concrete classes to combine two states into one.








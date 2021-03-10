Access and mutation of stored Data
<br/><br/>

The abstract class `State<T>` and the interfaces it inherits provide two ways of accessing a state (internal Data value they hold).<br/>

T is assumed to be Data (immutable with value semantics).<br/>

Concrete classes deriving from `State<T>` define side effects for access/mutation. Two such classes are provided: `LockedState<T>` implements thread safety via locking, and `JournalingState<T>` which in addition stores state changes for later access/archiving.<br/><br/>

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


No side effects defined by concrete classes deriving from `State<T>` (i.e locking) are invoked when calling `Val`, so that for example in the case of a `LockedState`, the value returned by `Val` can become stale if the state is modified (using `Ref`).<br/>

Passing `IStateVal` reference gives a function readonly access to a possible stale state.
<br/><br/>

**2**&nbsp;&nbsp;Using the `Ref` method of the `IStateRef` interface:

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

`Ref` is used to mutate the state. It accepts a function that takes the state value as a ref. Assigning to the state value inside the lambda modifies the internal state. Side effects defined by concrete classes deriving from `State<T>` (i.e locking) _are_ invoked.<br/>

Passing `IStateRef` reference allows function to mutate a state.

<br/><br/>

***

<br/><br/>
To derive a concrete class from `State<T>` implement the methods:

```
abstract public void PreAction(in T preState);
abstract public void PostAction(in T preState, in T postState);
```

`PreAction` can do something before `Ref` access the state - ie acquire a lock, or do some journaling.<br/>

`PostAction` can do something after `Ref` access the state - ie release lock, or do some journaling.<br/><br/>
Note that `PostAction` is called even in the case of an exception thrown.<br/>
<br/>
 
`State<T>` also define an internal abstract class `Combine<T2>` which is used by concrete classes to combine two states into one.

<br/><br/>

***

<br/><br/>

Two concrete implementation of `State<T>` are provided by F:<br/>

**LockedState<T>**<br/>

Acquire/release a lock before/after executing `Ref` lambdas assuring they are thread save. Note that `Val` is still thread safe (as T is a Data) but can become stale.

`LockedState<T1,T2>` - combine two states into one, acquiring/releasing both locks:

```
record ProgramState {
  public LockedState<AddressRecord> Address { get; init; } = new(new());
  public LockedState<int> Age { get; init; } = new();
  public LockedState<AddressRecord, int> Details { get; init; }

  public ProgramState() {
    Details = new(Address, Age); // combine locks
  }
}
 
ProgramState.Details.Ref((ref AddressRecord address, ref Age age) => {
   // both locks for Address and Age are now locked
   address.Street = "st";
   age = 56;
});
```
   
<br/>

**JournalingState<T>**<br/>

An example of both locking and journaling state changes. As the state mutates a public `Seq<T>` accumulate the history of previous values which can then be inspected or archived.


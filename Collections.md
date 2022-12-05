Data versions of common collections with added features. 

The collections are similar to the .NET immutable containers however they have value semantics and therefore qualify as Data.

In addition these collections have extra features to make them more convenient to use. In particular they use operator overloading for basic operations (add/remove etc) and additional constructors.

Each container is available in two forms:
 * A plain form `Lst<T>`, `Set<T>`, `OrderedSet<T>`,  `Map<TKey, TValue>`, `OrderedMap<TKey, TValue>`, `Que<T>`, `Arr<T>`
 * A base form `LstBase<TDerived, T>`, `SetBase<TDerived, T>`, `OrderedSetBase<TDerived, T>`,  `MapBase<TDerived, TKey, TValue>`, `OrderedMapBase<TDerived, TKey, TValue>`, `QueBase<TDerived, T>`, `ArrBase<TDerived, T>`

Deriving from a base form of the collection allows the creation of a new unique type, that is if `MyLst` derives from `LstBase<MyLst, T>` then `LstBase<MyLst, T>` and `Lst<T>` are two different types but otherwise have the same interface. This can greatly enhance type safety.
  
For methods that return an element in the collection or a mutation of the collection, F prefers returning `null` to throwing exceptions where possible. 

Note that value semantics mean that equality checks (ie using ==) can be expensive. 

## Lst&lt;T&gt;
Wrapper around ImmutableList  
<br>
`Lst()` -> creates and empty Lst  
`Lst(params T?[] items)` -> creates a Lst from a list of values (ie `new Lst<int>(1, 2, 3)`)  
`Lst(Lst<T> v)` -> creates a Lst from other collections  
  
`bool Equals(Lst<T>? obj)` -> value equality (compare all values)  
`int GetHashCode()` -> value hash code (uses all values)  
  
`string ToString()` -> comma separated dump of values  

`static Lst<T> operator +(Lst<T> o, T v)` -> add item (ie `lst+v` or `lst+=v`)  
`static Lst<T> operator +(Lst<T> o, Lst<T> v items)` -> add items (ie, `lst += lst2`)  
`static Lst<T> operator -(Lst<T> o, T v)` -> remove item (ie `lst-v` or `lst-=v`)  
`static Lst<T> operator -(Lst<T> o, Lst<T> v items)` -> remove items (ie, `lst -= lst2`)  
`static Lst<T> operator -(Lst<T> o, Predicate<T> match)` -> remove matching (ie, `lst -= (v => v.Name="John")`)  
  
`T? this[int index]` -> get value (ie, `lst[5]`)  
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if not found (useful when `T` is a non-nullable reference type)  
  
`bool TryGetValue(int index, [MaybeNullWhen(false)] out T value)` -> get value (ie, `var ok=lst.Get(5, out var v)`),  
&nbsp;&nbsp;&nbsp;&nbsp;use this if T is not a non-nullable reference type (ie `long` or `Manager?`)  

`T? Find(Predicate<T> match)` -> find value
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if not found (useful when `T` is a non-nullable reference type)  
  
`bool Find(Predicate<T> match, [MaybeNullWhen(false)] out T value))` -> find value  
&nbsp;&nbsp;&nbsp;&nbsp;use this if T is not a non-nullable reference type (ie `long` or `Manager?`)  

`T? FindLast(Predicate<T> match)` -> find value
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if not found (useful when `T` is a non-nullable reference type)  
  
`bool FindLast(Predicate<T> match, [MaybeNullWhen(false)] out T value))` -> find value  
&nbsp;&nbsp;&nbsp;&nbsp;use this if T is not a non-nullable reference type (ie `long` or `Manager?`)  
<br>
The rest of the methods are identical to the ones in the underlying `ImmutableList`.

## Set&lt;T&gt;
Wrapper around ImmutableHashSet  
<br>
`Set()` -> creates and empty Set  
`Set(params T[] items)` -> creates a Set from a list of values (ie `new Set<int>(1, 2, 3)`)  
`Set(params IEnumerable<T>?[] items)` -> creates a Set from other collections  
  
`bool Equals(Set<T>? obj)` -> value equality (compare all values)  
`int GetHashCode()` -> value hash code (uses all values)  
  
`string ToString()` -> comma separated dump of values  

`static Set<T> operator +(Set<T> o, T v)` -> add item (ie `set+v` or `set+=v`)  
`static Set<T> operator +(Set<T> o, IEnumerable<T> items)` -> add items (ie, `set += set2`)  
`static Set<T> operator -(Set<T> o, T v)` -> remove item (ie `set-v` or `set-=v`)  
`static Set<T> operator -(Set<T> o, IEnumerable<T> items)` -> remove items (ie, `set -= set2`)  
`static Set<T> operator -(Set<T> o, Predicate<T> match)` -> remove matching (ie, `set -= (v => v.Name="John")`)  
<br>
The following methods are identical to the ones in the underlying `ImmutableHashSet`:  
`Add`, `Contains`, `Count`, `Except`, `GetEnumerator`, `Intersect`, `IsEmpty`, `IsProperSubsetOf`, `IsProperSupersetOf`, `IsSubsetOf`, `IsSupersetOf`, `Overlaps`, `Remove`, `SetEquals`, `SymmetricExcept`, `ToBuilder`, `Union`

## OrderedSet&lt;T&gt;
Wrapper around SortedImmutableHashSet  
<br>
Similar to `Set` except that it is sorted and have the `WithComparer` method of SortedImmutableHashSet  

## Map&lt;TKey,TValue&gt;
Wrapper around ImmutableDictionary  
<br>
`Map()` -> creates an empty Map
`Map(TKey key, TValue val)` -> create a map with a single key/value 
`Map(params (TKey key, TValue val)[]? items)` -> creates a Map from a list of values (ie `new Map<int, DateTime>((5, DateTime.Now), (8, DateTime.UtcNow))`)  
`Map(params IEnumerable<(TKey key, TValue val)>?[] items)` -> creates a Map from other collections  
`Map(params IEnumerable<KeyValuePair<TKey, TValue>>?[] items)` -> creates a Map from other collections  
  
`bool Equals(Lst<T>? obj)` -> value equality (compare all values)  
`int GetHashCode()` -> value hash code (uses all values)  
  
`string ToString()` -> comma separated dump of values  

`static Map<T> operator +(Map<T> o, (TKey key, TValue val) vt)` -> add item (ie `Map+(k,v)` or `Map+=(k,v)`)  
`static Map<T> operator +(Map<T> o, IEnumerable<ValueTuple<TKey, TValue>> pairs)` -> add items (ie, `Map+= map2`)  
`static Map<T> operator -(Map<T> o, TKey key)` -> remove item by key (ie `Map-key` or `Map-=key`)  
`static Map<T> operator -(Map<T> o, IEnumerable<TKey> keys)` -> remove keys(ie, `Map-= map2.Keys`)  
`static Map<T> operator -(Map<T> o, Func<TKey, TValue, bool> match)` -> remove matching (ie, `Map-= ((k, v) => v.Name="John")`)  
  
`TValue? this[TKey key]` -> get value at key (ie, `map[ket]`)  
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if not found (useful when `TValue` is a non-nullable reference type)
<br>

The following methods are identical to the ones in the underlying `ImmutableDictionary`:  
`Add`, `AddRange`, `Contains`, `ContainsKey`, `ContainsValue`, `Count`, `GetEnumerator`, `IsEmpty`, `KeyComparer`, `Keys`, `Remove`, `RemoveRange`, `SetItem`, `SetItems`, `ToBuilder`, `TryGetKey`, `TryGetValue`, `ValueComparer`, `Values`

## OrderedMap&lt;TKey,TValue&gt;
Wrapper around SortedImmutableDictionary  
<br>
Similar to `Map` except that it is sorted and have the `WithComparers` method of SortedImmutableMap 
 
## Que&lt;T&gt;
Wrapper around ImmutableQueue  
<br>
`Que()` -> creates and empty Que  
`Que(params T[] items)` -> creates a Que from a list of values (ie `new Que<int>(1, 2, 3)`)  
`Que(params IEnumerable<T>?[] items)` -> creates a Que from other collections  
  
`bool Equals(Que<T>? obj)` -> value equality (compare all values)  
`int GetHashCode()` -> value hash code (uses all values)  
  
`string ToString()` -> comma separated dump of values  

`static Que<T> operator +(Que<T> o, T v)` -> enque an item (ie `que+v` or `que+=v`)  
  
`T? Peek()` -> peek  
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if queue is empty (useful when `T` is a non-nullable reference type)  
  
`bool TryPeek([MaybeNullWhen(false)] out T value)` -> peek  
&nbsp;&nbsp;&nbsp;&nbsp;use this if T is not a non-nullable reference type (ie `long` or `Manager?`)  
<br>
The following methods are identical to the ones in the underlying `ImmutableList`:  
`Count`, `Dequeue`, `Enqueue`, `GetEnumerator`, `IsEmpty`

## Arr&lt;T&gt;
Wrapper around ImmutableArray  
<br>
`Arr()` -> creates and empty Arr
`Arr(IEnumerable<T> t)` -> creates a Arr from another collection  
`Arr(params T[] p)` -> creates a Arr from a list of values (ie `new Arr<int>(1, 2, 3)`)  
  
`bool Equals(Lst<T>? obj)` -> value equality (compare all values)  
`int GetHashCode()` -> value hash code (uses all values)  
  
`string ToString()` -> comma separated dump of values  

`static Arr<T> operator +(Arr<T> o, T v)` -> add item (ie `arr+v` or `arr+=v`)  
`static Arr<T> operator +(Arr<T> o, IEnumerable<T> items)` -> add items (ie, `arr+= arr`)  
`static Arr<T> operator -(Arr<T> o, T v)` -> remove item (ie `arr-v` or `arr-=v`)  
`static Arr<T> operator -(Arr<T> o, IEnumerable<T> items)` -> remove items (ie, `arr -= arr2`)  
`static Arr<T> operator -(Arr<T> o, Predicate<T> match)` -> remove matching (ie, `arr -= (v => v.Name="John")`)  
  
`T? this[int index]` -> get value (ie, `lst[5]`)  
&nbsp;&nbsp;&nbsp;&nbsp;returns `null` if not found (useful when `T` is a non-nullable reference type)  
  
`bool TryGetValue(int index, [MaybeNullWhen(false)] out T value)` -> get value (ie, `var ok=lst.Get(5, out var v)`),  
&nbsp;&nbsp;&nbsp;&nbsp;use this if T is not a non-nullable reference type (ie `long` or `Manager?`)    
<br>
The following methods are identical to the ones in the underlying `ImmutableArray`:  
`Add`, `AddRange`, `As<TOther>`, `AsMemory`, `AsSpan`, `BinarySearch`, `CastArray<TOther>`, `Contains`, `CopyTo`, `CreateRange`, `Exists`, `ForEach`, `GetEnumerator`, `IndexOf`, `Insert`, `InsertRange`, `IsDefault`, `IsDefaultOrEmpty`, `IsEmpty`, `ItemRef`, `LastIndexOf`, `Length`, `OfType<TResult>`, `Remove`, `RemoveAll`, `RemoveAt`, `RemoveRange`, `RemoveRange`, `Replace`, `SetItem`, `Sort`, `Sort`, `ToBuilder`


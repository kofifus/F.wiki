Data versions of common collections with added features. 

The collections are similar to the .NET immutable containers (`Seq<T>` to `ImmutableList`, `Set<T>` to `ImmutableHashSet`, `Map<TKey, TValue>` to `ImmutableDictionary`, `Que<T>` to `ImmutableQueue`), however they have value semantics and therefore qualify as Data.

In addition these collections has extra features to make them more convenient to use. In particular the use operator overloading for basic operations (add/remove etc) and additional constructors.

# Seq<T>

`Seq()` -> creates and empty Seq
`Seq(IEnumerable<T> t)` -> creates a Seq from another collection
`Seq(params T[] p)` -> creates a Seq from a list of values (`new Seq<int>(1, 2, 3)`)

`bool Equals(Seq<T>? obj)` -> value equality (compare all values)
`int GetHashCode()` -> value hash code (uses all values)

`string ToString()` -> comma separated dump of values

`



 


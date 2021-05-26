# F
C# support for decoupling Data, State and Logic
<br><br>
## Motivation

A desirable 'functional' programming paradigm (as opposed to classic OOP) is one in which there is clear separation between Data, State and Logic:
- **[Data](https://github.com/kofifus/F/wiki/Data)** represents 'values'. Data is immutable (cannot change once created) and has value semantics (for equality etc). Data may contain methods returning it's values or their derivatives, and/or methods that return new mutations of itself. However its methods do not interact with States, Logic or external resources.
- **[State](https://github.com/kofifus/F/wiki/State)** represents 'mutable memory'. Its only functionality is access and mutation of its internal Data storage. A State does not mutate other States or use any Logic. A State can be publicly available or only passed to Logic where/as needed. (Note that State here refers specifically to mutable state where as immutable state is refered to as Data above)
- **Logic** represents 'behavior'. Is is pure functionality that links input (from UI etc), Data and State(s) and is the only entity that can mutate State(s).
<br>  
An OOP program will have objects of type 'Employee' that know their name and address and can 'ChangeAddress()', and a collection of Employee objects storing all instances. While this design may be useful for some scenarios it has major limitations: Archiving/journaling/reasoning about Employee changes is difficult as there is no control on where/when such changes happen, multithreading is difficult as every Employee instance can change its internal state, refactoring/reusing logic and data is difficult as they are coupled together with the state.<br><br>
A 'functional' paradigm will have an immutable 'EmployeeRecord' (Data) having name and address, a separate 'EmployeeArchive' State with clear access/mutation/archiving mechanisms, and 'HR' Logic that can ie fetch an Employee record from the Archive and change it's address etc.<br>
This is a vast topic but in short decoupling Data, State and Logic will give you programming superpowers.  A good summary of the benefit of a such a 'functional' approach vs OOP can be found [here](https://clojure.org/about/state).

C# was developed as an OOP language where data state and logic are strongly coupled in classes. This makes coding in such a 'functional' paradigm challenging:
- Creating immutable data with value semantics is challenging. C# immutable containers are cumbersome to use and have reference semantics. 
- Encapsulating a state with its access/mutation API is challenging.
- Stateless logic can be expressed by static classes and functions
<br>  
The purpose of the F package is to greatly simplify the creation of Data, and to provide a mechanism for creating, accessing and mutating States without sacrificing efficiency.
<br><br>
  
## Components

**[Data](https://github.com/kofifus/F/wiki/Data)**

Data in `F` is represented by classes implementing `IEquatable<T>` (ie records), where all fields are read only and are Data themselves. Some core types (ie strings, Tuples etc) are considered Data as well.<br>

A debug mode runtime verifier is provided to assert all types in a solution are Data.

**[Collections](https://github.com/kofifus/F/wiki/Collections)**  

Data (immutable with value semantics) versions of .NET collections with enhanced API (Lst, Set, Map, Que, Arr).

**[State](https://github.com/kofifus/F/wiki/State)**

Encapsulate a Data object so that the _only_ way to access/mutate it is through clearly defined mechanisms. Two concrete implementations are provided - `LockedState` which provides thread safety by locking on mutation, and `JournaledLockedState` which also archive previous versions of the State.
<br><br>
## Usage

While it will definitely work to mix in elements of `F` into a project, the recommended usage is to structure your entire code to decouple Data State and Logic and using `F` throughout. A debug mode runtime verifier is included (`Data.AssertF()`).<br><br>
Inevitably in many cases, some .NET types that are not Data have to be used. In some of these cases it is possible to encapsulate these types inside a `Data` type and move their mutable part to a `State` (an example is given of encapsulating `JToken` in this way). Other types cannot be converted (ie classes inheriting `EntityFrameworkCore.DbContext` which is not immutable) and have to be managed carefully. 
<br><br>
## Example

**Data:**
```
record Employee(string Name, int Age, Set<string> Phones);
record Config(string PhoneCountryPrefix);
```

Notes:
- `Set` is a Data version of List, one of the F [collections](https://github.com/kofifus/F/wiki/Collections). This means `Employee` is Data as well and so can be ie stored in a `Set` or be itself a key in an `Map`.<br>
<br>

**State:**
```
using EmployeeMap = Map<string, Employee>;

record Store {
  readonly JournalingState<Config> Config = new(new("+61"));
  readonly LockedState<EmployeeMap> Employees = new(new());

  public Store() {
    EmployeeLogic.S = (Employees.AsRef, Config.AsVal);
    TestLogic.S = (Config, Employees.AsVal);
  }
}
```

Notes:
- In this sample both `Config`the `Employees` State is part of a single point of truth `Store` which is convenient. 
- `Map` is an immutable dictionary with value semantics and other additions. 
- `LockedState` locks itself before allowing mutation so that the _only_ way to change it is threadsafe. It has two methods: `Ref` - locks and mutate and `Val` - allow threadsafe readonly access of a possibly stale value.
Using `Ref` hides locking and eliminate multithreading issues where locking was forgotten. Using 'Val' wherever stale values can be tolerated prevents necessary locking while preserving thready safety.
- `JournalingState` is similar to `LockedState` but also keeps a journal of mutations in its public `Journal` property.
- The constructor here explicitly grants access permission to the `EmployeeLogic` and `TestLogic` classes. Another way would be to ie pass an `Employees` State to different Logic methods where/as needed.<br> 
`AsVal` and `AsRef` are used to clearly declare which permissions are granted.<br>
`EmployeeLogic` is granted and mutation access (Ref) to `Employees` and read only access (Val) to `Config`.<br>
`TestLogic` is granted and mutation access (Ref) to `Config` including the ability to access the internal journal, and read only access (Val) to `Employees`.
- All Store members are private, access is only granted through the constructor.<br>

<br>

**Logic:**
```
static class EmployeeLogic
  public static (IStateRef<EmployeeMap> Employees, IStateVal<Config> Config) S { private get; set; }

  public static void AddEmployee(Employee employee) {
    S.Employees.Ref((ref Map<string, Employee> storeEmployees) =>
      storeEmployees += (employee.Name, employee)
    );
  }

  public static bool AddEmployeePhone(string name, string phone) {
    return S.Employees.Ref((ref Map<string, Employee> storeEmployees) => {
      var employee = storeEmployees[name];
      if (employee is null) return false;
      var newPhone = S.Config.Val.PhoneCountryPrefix + phone;
      var mutatedEmployee = employee with { Phones = employee.Phones + newPhone };
      storeEmployees += (name, mutatedEmployee);
      return true;
    });
  }

  public static Employee? GetEmployee(string name) => S.Employees.Val[name];

  public static IEnumerable<string> GetEmployeePhones(string name) {
    var employee = GetEmployee(name);
    return employee is object ? employee.Phones : Enumerable.Empty<string>();
  }
}
```

Notes:
- `EmployeeLogic` is Logic - a collection of static (pure) methods.<br>
- In this simple sample we have a dedicated Logic for a single `State` (`Employees`) however this is not mandatory and the grouping of Logic methods is a design decision.
- `S` accepts the part of the Store that was granted by Store constructor. 
- `AddEmployee` uses `Ref` to acquire a reference access to mutate the employees State and add/set an employee.
Using `Ref` is the _only_ way to change `Store.Employee` and because it is a `LockedState` this operation is threadsafe (a lock is acquired internally).
- Note the use of `+=` to add a (key, value) to the Map (dictionary). `F` collections prefer operator overloading for adding/removing  (in the same way that basic `string` does) as they are more suitable and convenient for immutable types.
- `AddEmployeePhone` uses `Store.Config.Val` to get the current (possibly stale) value of `PhoneCountryPrefix`. It then uses a `Ref` to mutate `Employees` in a threadsafe way - by useing `with` to calculate and return a mutation of storeEmployees with a mutated Phones property, and assign it to back to the State.
- `GetEmployee` and `GetEmployeePhones` uses `Val` to get access to the current value of `Employees`. No lock is taken in this case so the result may be stale which is fine in this case. However the call is still threadsafe as the returned value (being an `FData`) is immutable. This kind of threadsafe access to possibly stale values wherever possible adds great efficiency.
<br>

**Main:**

```
class Program {
  static void Main(string[] args) {
    Data.AssertF(); // optional, check for F compliance
    var _ = new Store(); // instantiate store
    TestLogic.Test();
  }
}

class TestLogic {
  public static (JournalingState<Config> Config, IStateVal<EmployeeMap> Employees) S { private get; set; }
    
  static void Log(string s) { Console.WriteLine(s); }

  public static void Test() { 
    var dave = new Employee("Dave", 30, new Set<string>());
    var john = dave with { Name = "John" };

    EmployeeLogic.AddEmployee(john);
    var storeJohnOrg = EmployeeLogic.GetEmployee("John");
    if (storeJohnOrg is null) return;
    Log($"{ReferenceEquals(john, storeJohnOrg)}"); // true
    Log($"{john==storeJohnOrg}"); // true

    EmployeeLogic.AddEmployeePhone(john.Name, "4137123");
    EmployeeLogic.AddEmployeePhone(john.Name, "4172385");
    var storeJohnNew = EmployeeLogic.GetEmployee("John");
    if (storeJohnNew is null) return;
    Log($"{storeJohnOrg==storeJohnNew}"); // false

    var storeJohnPhones = EmployeeLogic.GetEmployeePhones(john.Name);
    Log(string.Join(",", storeJohnPhones)); //+614137123 , +614172385

    // Lenses

    var phonePrefixValLens = S.Config.Lens(c => c.PhoneCountryPrefix); // Val lens
    Log(phonePrefixValLens.Val); // "+61"

    var phonePrefixRefLens = S.Config.Lens( // Ref lens
      c => c.PhoneCountryPrefix, 
      (c, v) => c = c with { PhoneCountryPrefix = v }
    );
    ChangePrefix(phonePrefixRefLens);

    Log(S.Config.Journal.ToString()); // "Config { PhoneCountryPrefix = +61 },Config { PhoneCountryPrefix = +01 }"
  }

  static void ChangePrefix(IStateRef<ILens<string>> phonePrefixRefLens) {
    phonePrefixRefLens.Ref((ref ILens<string> lensRef) => {
      lensRef.Lens = "+01";
      Log(lensRef.Lens); // "+01"
      Log(phonePrefixRefLens.Val.Lens); // "+01"
    });
  }
}
```
Notes:
- `Program` and `TestLogic` are Logic - a collection of static (pure) methods.<br>
- `Data.AssertF()` does nothing in Release mode. In Debug mode it will reflect over all the classes in the assembly and throw exceptions where it detects deviations from F standards. This is useful to ensure the entire project uses a 'functional' paradigm
- The store is instantiated when the program starts and a reference to it is held throughout. This can alternatively done via ie `AddSingleton` dependency injection.
- Lenses are useful to grant another component/function access to only a part of a given state.


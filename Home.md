# F
C# support for decoupling Data, State and Logic
<br><br>
## Motivation

A desirable 'functional' programming paradigm (as opposed to classic OOP) is one in which there is clear separation between Data, State and Logic:
- **[Data](https://github.com/kofifus/F/wiki/Data)** represents 'information'. Data is immutable (cannot change once created) and has value semantics (for equality etc). Data may contain methods returning it's values or their derivatives, and also methods that return new mutations of itself. However its methods do not interact with States, Logic or external resources.
- **[State](https://github.com/kofifus/F/wiki/State)** represents 'storage'. It provide the API for access and mutation of its internally stored Data. A State cannot mutate other States or use any Logic. A State can be publicly available or only passed to Logic where/as needed. 
- **[Logic](https://github.com/kofifus/F/wiki/Logic)** represents 'behavior'. Is is pure functionality that links program input and State(s). Logic mutate the State(s) it has access to.
<br>  
An OOP program will have objects of type 'Employee' that know their name and address and can 'ChangeAddress()', and a collection of Employee objects storing all instances. This design has major limitations: Archiving/journaling/reasoning about Employee changes is difficult as there is no control on where/when such changes happen, multithreading is difficult as every Employee instance can change its internal state, refactoring/reusing logic and data is difficult as they are coupled together with the state.<br><br>
A 'functional' paradigm will have an immutable 'EmployeeRecord' (Data), a separate 'EmployeeArchive' State with clear access/mutation/archiving mechanisms, and 'HR' Logic that can ie fetch an Employee record from the Archive and change it's address etc.<br>
Decoupling Data, State and Logic will give you programming superpowers. A good summary of the benefit of a such a 'functional' approach vs OOP can be found [here](https://clojure.org/about/state) .
<br><br>

C# was developed as an OOP language where data state and logic are strongly coupled in classes. This makes coding in a 'functional' paradigm challenging:
Creating immutable data with value semantics is challenging. It is hard to enforce immutability and the immutable containers are cumbersome to use and have reference semantics. In addition Encapsulating a state with its access/mutation API is challenging.
<br>  
The purpose of the F package is to simplify the creation of Data, provide a mechanism for creating, accessing and mutating State, and provide a clear way for encapsulating Logic.
<br><br>
## Components

**[Collections](https://github.com/kofifus/F/wiki/Collections)**  

Data (immutable with value semantics) versions of .NET collections with enhanced API (Lst, Set, SortedSet, Map, SortedMap, Que, Arr).

**[State](https://github.com/kofifus/F/wiki/State)**

Encapsulate a Data object so that the _only_ way to access/mutate it is through clearly defined mechanisms. Three concrete implementations are provided - `LockedState` which provides thread safety by locking on mutation, and `JournalLockedState` which also archive previous versions of the State, and `ObserverState` which triggers events on state access.

**[AssertF](https://github.com/kofifus/F/wiki/AssertF)**

A debug time verifier that tries to ensure separation of Data, State and Logic etc.
<br><br>
## Usage

While it will definitely work to mix in elements of `F` into a project, experience have shown it is much better to structure your entire code to decouple Data State and Logic to use `F` throughout and calling [AssertF](https://github.com/kofifus/F/wiki/AssertF) for verifying.<br><br>
Inevitably, in many cases, some .NET types that are not `Data` have to be used. In some of these cases it is possible to encapsulate these types inside a `Data` type and move their mutable part to a `State` (an example is given of encapsulating `JToken` in this way). Other types cannot be converted (ie classes inheriting `EntityFrameworkCore.DbContext` which is not immutable) and have to be managed carefully. 
<br><br>
## Example

**Data:**
```
namespace MyApp.DataNS {
  record ConfigData(string PhoneCountryPrefix, int MaxEmployees);
  record Employee(string Name, int Age, Set<string> Phones);
  record EmployeesMapData : MapBase<EmployeesMapData, string, EmployeeData>;
}
```

Notes:
- Using a separate namespace (`DataNS`), while not strictly necessary ensures `Data` does not access any `State` or `Logic`.
- `Set` is a Data version of List, one of the F [collections](https://github.com/kofifus/F/wiki/Collections). This means `Employee` is Data as well and so can be ie stored in a `Set` or be itself a key in an `Map`.<br>
- Inheriting `MapBase`, makes `EmployeesMapData` a separate type without having to manually create a new record that composes a `Map`.<br>
<br>

**Logic:**
```
namespace ConsoleApp1.LogicNS {
  using ConsoleApp1.DataNS;

  record EmployeeModule {
    readonly IStateRef<EmployeesMapData> EmployeesMapState;
    readonly IStateVal<ConfigData> Config;

    public EmployeeModule(IStateRef<EmployeesMapData> employeesMapState, IStateVal<ConfigData> config)
      => (EmployeesMapState, Config) = (employeesMapState, config);

    public void AddEmployee(EmployeeData employee) {
      EmployeesMapState.Ref((ref EmployeesMapData storeEmployees) => {
        if (storeEmployees.Count > Config.Val.MaxEmployees) return; // Val returns the current value
        storeEmployees += (employee.Name, employee); // add to map with + operator
      });
    }

    public bool AddEmployeePhone(string name, string phone) {
      return EmployeesMapState.Ref((ref EmployeesMapData storeEmployees) => {
        var employee = storeEmployees[name]; // returns null when not found
        if (employee is null) return false;
        var newPhone = Config.Val.PhoneCountryPrefix + phone;
        var mutatedEmployee = employee with { Phones = employee.Phones + newPhone }; // new mutated copy
        storeEmployees += (name, mutatedEmployee);
        return true; // result of Ref operation
      });
    }

    public EmployeeData? GetEmployee(string name) => EmployeesMapState.Val[name];

    public Set<string> GetEmployeePhones(string name) {
      var employee = GetEmployee(name);
      return employee is object ? employee.Phones : new();
    }
  }
```
<br>

**Main:**
```
static void Main() {
  F.Data.AssertF(); // test for F compliance in debug mode

  var a = new Lst<int>(1, 2, 3);
  var b = new Lst<int>(1, 2, 3);
  Log($"{a.Equals(b)}"); // true
  Log($"{a == b}"); // true

  // create a locking (thread safe) journaling state holding configuration
  var defaultConfig = new ConfigData("+61", 100);
  var configState = new JournalLockedState<ConfigData>(defaultConfig);

  // create a locking (thread safe) state for the employees repository
  var emptyEmployeesMap = new EmployeesMapData();
  var employeesMapState = new LockedState<EmployeesMapData>(emptyEmployeesMap);

  // initilize a module for managing employeesMapState
  var employees = new EmployeeModule(employeesMapState.ToIRef, configState.ToIVal);

  // create two employees
  var dave = new EmployeeData("Dave", 30, new Set<string>());
  var john = dave with { Name = "John" };

  // add John to the repository (employeesMapState)
  employees.AddEmployee(dave);
  employees.AddEmployee(john);

  // get John from the repository
  var repJohn = employeesMapState.Val["John"];
  if (repJohn is null) return;

  Log($"{ReferenceEquals(john, repJohn)}"); // true
  Log($"{ReferenceEquals(john, employees.GetEmployee("John"))}"); // true
  Log($"{john == repJohn}"); // true

  // add phones to the John record in the repository
  employees.AddEmployeePhone("John", "4137123");
  employees.AddEmployeePhone("John", "4172385");
  var repJohnNew = employees.GetEmployee("John");
  if (repJohnNew is null) return;
  Log($"{repJohn == repJohnNew}"); // false

  var repJohnPhones = employees.GetEmployeePhones("John");
  Log(string.Join(",", repJohnPhones)); // +614172385, +614137123

  // Create a lense to a field of the config state
  var phonePrefixValLens = configState.Lens(c => c.PhoneCountryPrefix); // lens to PhoneCountryPrefix
  Log(phonePrefixValLens.Val); // "+61"

  // update configuration MaxEmployees 
  configState.Ref((ref ConfigData configData) => configData = configData with { MaxEmployees = 50 });

  // show the configuration change journal
  Log(configState.Journal.ToString('\n'));
  //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 100 }
  //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 50 }
}
```
Notes:
- `EmployeeModule` is a Logic Module - it's only (private) fields are the `States` that its methods can access/mutate. In this case it has a Ref (mutation) access to `EmployeesMapState` and a Val (read only) access to `Config`.<br>
- Using a separate namespace (`LogicNS`) that has access to the Data namespace (`DataNS`).
- `AddEmployee` uses `Ref` to acquire a reference access to mutate the employees State and add/set an employee.
Using `Ref` is the _only_ way to change `Store.Employee` and because it is a `LockedState` this operation is threadsafe (a lock is acquired internally).
- Note the use of `+=` to add a (key, value) to the Map (dictionary). `F` collections prefer operator overloading for adding/removing  (in the same way that basic `string` does) as they are more suitable and convenient for immutable types.
- `AddEmployeePhone` uses `Config.Val` to get the current (possibly stale) value of `PhoneCountryPrefix`. It then uses a `Ref` to mutate `Employees` in a threadsafe way - by using `with` to calculate and return a mutation of storeEmployees with a mutated Phones property, and assign it to back to the State.
- `GetEmployee` and `GetEmployeePhones` uses `Val` to get access to the current value of `Employees`. No lock is taken in this case so the result may be stale which is fine in this case. However the call is still threadsafe as the returned value (being `Data`) is immutable. 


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

<br>

```
Notes:
- `Program` and `TestLogic` are Logic - a collection of static (pure) methods.<br>
- `Data.AssertF()` does nothing in Release mode. In Debug mode it will reflect over all the classes in the assembly and throw exceptions where it detects deviations from F standards. This is useful to ensure the entire project uses a 'functional' paradigm
- The store is instantiated when the program starts and a reference to it is held throughout. This can alternatively done via ie `AddSingleton` dependency injection.
- Lenses are useful to grant another component/function access to only a part of a given state.


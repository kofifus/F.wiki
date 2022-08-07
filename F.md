C# support for functional programming
<br><br>
## Motivation

C# was developed as an OOP language where data, state and logic are strongly coupled in instances   
of mutable classes. This makes coding in a 'functional' paradigm difficult:

- Encapsulating a State and passing it around with a dedicated access/mutation API (e.g, locking for   
  thread safety) is challenging.  

- Creating immutable Data with value semantics is challenging and enforcing immutability across a solution is challenging.  
  Also Immutable containers are cumbersome to use and have reference semantics. 

- Encapsulating pure Logic is challenging. Using static classes for logic is cumbersome and requires  
  passing relevant states to each function. 

<br />


**F** Introduces a clear separation between State, Data and Logic along with support mechanisms for the above allowing functional code in C#:<br/>

- [State](https://github.com/kofifus/F/wiki/State) represented by instances of classes deriving form `IStateVal` or `IStateRef` providing explicit clear API  for creating, accessing and mutating the state:
  ```
  record EmployeeData(string Name, int Age);
  var johnState = new LockedState<EmployeeData>(new ("John", 35)); // a locking state

  var johnData = johnState.Val(); // thread safe access

  johnState.Ref((ref EmployeeData johnData) => {
    johnData = johnData with { Age=40 }; // thread safe mutation
  }); 
  ```

- [Data](https://github.com/kofifus/F/wiki/Data) usually represented by C# `record`s or any type that is immutable and has value semantics.

  F provides Data versions of .NET [Collections](https://github.com/kofifus/F/wiki/Collections) with enhanced API:  
  ```
  record EmployeeData(string Name, int Age, Set<string> Phones);

  var daveData = new EmployeeData("Dave", 30, new("65321457"));
  daveData = daveData with { Phones = daveData.Phones + "78901234" };
  ```

 - **[Logic](https://github.com/kofifus/F/wiki/Logic)** represented by class`es that are initializes with access to specific states, this saves passing the state to each API call and provides precise access control:  

  ```
  record EmployeesMapData : MapBase<EmployeesMapData, string, EmployeeData>;

  record EmployeesLogic {
    readonly IStateRef<EmployeesMapData> EmployeesMapState;

    public EmployeesLogic(IStateRef<EmployeesMapData> employeesMapState)
      => EmployeesMapState = employeesMapState;

    public void AddEmployee(EmployeeData employee) {
      EmployeesMapState.Ref((ref EmployeesMapData storeEmployees) => {
        storeEmployees += (employee.Name, employee); 
      });
    }
  }

  public Employees Employees { get; private set; }; 
 
  public Main() {
    var employeesMapState = new LockedState<EmployeesMapData>(new()); // create state
    EmployeesLogic = new(employeesMapState.ToIRef); // initialize Logic with mutation access to the state
  }

  void F() {
    EmployeesLogic.AddEmployee(new("Dave", 30, new()));
  }

  ```
  
  - [AssertF](https://github.com/kofifus/F/wiki/AssertF) is a Debug time verifier that checks all types in the solution adhere to the State/Data/Logic separation:

  ```
  record BadData(string Name, HashSet<int> Phones);

  AssertF();  
  // throws exception: 
  //   Invalid type BadData:
  //    Not Data: BadData.Phones not inheriting IEquatable<T>
  //    Not Logic: BadData.Name.Chars cannot be a basic type

  ```

## Usage

While it will definitely work to mix in elements of `F` into a project, experience have shown it is much   
better to structure your entire code to decouple Data State and Logic using `F` throughout and calling   
[AssertF](https://github.com/kofifus/F/wiki/AssertF) for verifying.<br><br>
Inevitably in many cases, some .NET types that are not `Data` have to be used. In some of these cases it  
is possible to encapsulate these types inside a `Data` type and move their mutable part to a `State`.  
Other types cannot be converted (ie classes inheriting `EntityFrameworkCore.DbContext` which is not   
immutable) and have to be managed carefully using `[FIgnore]`. 
<br><br>
## Example

**Data:**
```
namespace MyApp.DataNS {
  record ConfigData(string PhoneCountryPrefix, int MaxEmployees);

  record PhonesData : SetBase<PhonesData, string> {
    public PhonesData() : base() { }
    public PhonesData(params string[] phones) : base(phones) { }
  }

  record EmployeeData(string Name, int Age, PhonesData Phones);

  // employee repository data, map of name to EmployeeData
  record EmployeesMapData : MapBase<EmployeesMapData, string, EmployeeData>;
}
```

Notes:
- Using a separate namespace (`DataNS`), while not strictly necessary ensures Data cannot access  
  any State or Logic.
- `SetBase` is the base class for the F version of ImmutableHashSet, one of the F [collections](https://github.com/kofifus/F/wiki/Collections). 
- Inheriting `SetBase` (rather than using `Set`) makes `PhonesData` a separate type without having  
  to manually create a new record that composes a `Set`. 
- As `PhonesData` is Data, `Employee` is Data as well and so can be ie stored in a `Set` or be itself  
  a key in an `Map`.<br>
- EmployeesMapData inherits MapBase and therefore is a separate type, immutable, and has value  
  semantics. 
<br>

**Logic:**
```
namespace ConsoleApp1.LogicNS {
  using ConsoleApp1.DataNS;

  record EmployeesModule {
    readonly IStateRef<EmployeesMapData> EmployeesMapState;
    readonly IStateVal<ConfigData> ConfigState;

    public EmployeesModule(IStateRef<EmployeesMapData> employeesMapState, IStateVal<ConfigData> configState)
      => (EmployeesMapState, ConfigState) = (employeesMapState, configState);

    public EmployeesMapData Val => EmployeesMapState.Val; // public access to employees map

    public void AddEmployee(EmployeeData employee) {
      EmployeesMapState.Ref((ref EmployeesMapData storeEmployees) => {
        if (storeEmployees.Count > ConfigState.Val.MaxEmployees) return; // Val returns the current value
        storeEmployees += (employee.Name, employee); // add to map with + operator
      });
    }

    public bool AddEmployeePhone(string name, string phone) {
      return EmployeesMapState.Ref((ref EmployeesMapData storeEmployees) => {
        var employee = storeEmployees[name]; // returns null when not found
        if (employee is null) return false;
        var newPhone = ConfigState.Val.PhoneCountryPrefix + phone;
        var mutatedEmployee = employee with { Phones = employee.Phones + newPhone }; // new mutated copy
        storeEmployees += (name, mutatedEmployee);
        return true; // result of Ref operation
      });
    }

    public EmployeeData? GetEmployee(string name) => EmployeesMapState.Val[name];

    public PhonesData GetEmployeePhones(string name) {
      var employee = GetEmployee(name);
      return employee is object ? employee.Phones : new();
    }
  }
}
```
Notes:
- `EmployeeModule` is a Logic Module - it's only (private) fields are the `States` that its methods can  
  access/mutate. In this case it has a Ref (mutation) access to `EmployeesMapState` and a Val (read only)  
  access to `ConfigState`.<br>
- Using a separate namespace (`LogicNS`) that has access to the Data namespace (`DataNS`).
- It is common for a module to provide public read-only access (`Val`) to it's private state(s).  
- `AddEmployee` uses `Ref` to acquire a reference access to mutate `EmployeesMapState` (ie add/set an  
  employee). Using `Ref` is the _only_ way to change `EmployeesMapState` and because it is a `LockedState`  
  this operation is threadsafe (a lock is acquired internally).
- Note the use of `+=` to add a (key, value) to the Map (dictionary). `F` collections prefer operator  
  overloading for adding/removing  (in the same way that basic `string` does) as they are more suitable  
  and convenient for immutable types.
- `AddEmployeePhone` uses `ConfigState.Val` to get the current (possibly stale) value of `PhoneCountryPrefix`.  
  It then uses a `Ref` to mutate `EmployeesMapState`.
- `GetEmployee` and `GetEmployeePhones` uses `Val` to get access to the current value of `Employees`. No  
  lock is taken in this case so the result may be stale which is fine in this case. However the call is  
  still threadsafe as the returned value (being `Data`) is immutable. 
<br>

**Main:**
```
namespace ConsoleApp1.LogicNS {
  using ConsoleApp1.DataNS;

  class Program {
    public static EmployeesModule Employees { get; private set; } = null!; // singleton
    static JournalLockedState<ConfigData> ConfigState = null!;

    static void Init() {
      F.Data.AssertF(); // test for F compliance in debug mode

      // create a locking (thread safe) journaling state holding configuration
      var defaultConfig = new ConfigData("+61", 100);
      ConfigState = new(defaultConfig);

      // create a locking (thread safe) state for the employees repository
      var employeesMapState = new LockedState<EmployeesMapData>(new());

      // initilize a module for managing employeesMapState
      Employees = new(employeesMapState.ToIRef, ConfigState.ToIVal);
    }

    static void Main() {
      Init();

      // create some Data lists
      var a = new Lst<int>(1, 2, 3);
      var b = new Lst<int>(1, 2, 3);
      Log($"{a.Equals(b)}"); // true
      Log($"{a == b}"); // true


      // create two employees
      var dave = new EmployeeData("Dave", 30, new("+65321457"));
      var john = dave with { Name = "John" };

      // add Dave and John to the repository (employeesMapState)
      Employees.AddEmployee(dave);
      Employees.AddEmployee(john);

      // get John from the repository
      var repJohn = Employees.Val["John"];
      if (repJohn is null) return;

      Log($"{ReferenceEquals(john, repJohn)}"); // true
      Log($"{ReferenceEquals(john, Employees.GetEmployee("John"))}"); // true
      Log($"{john == repJohn}"); // true

      // add phone to the John record in the repository
      Employees.AddEmployeePhone("John", "4137123");
      var repJohnNew = Employees.GetEmployee("John");
      if (repJohnNew is null) return;
      Log($"{repJohn == repJohnNew}"); // false

      var repJohnPhones = Employees.GetEmployeePhones("John");
      Log(string.Join(",", repJohnPhones)); // +65321457,+614137123

      // Create a lense to a field of the config state
      var phonePrefixValLens = ConfigState.Lens(c => c.PhoneCountryPrefix); // lens to PhoneCountryPrefix
      Log(phonePrefixValLens.Val); // "+61"

      // update configuration MaxEmployees 
      ConfigState.Ref((ref ConfigData configData) => configData = configData with { MaxEmployees = 50 }); 

      // show the configuration change journal
      Log(ConfigState.Journal.ToString('\n'));
      //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 100 }
      //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 50 }
    }

    static void Log(string s) { Console.WriteLine(s); }
  }
}
```



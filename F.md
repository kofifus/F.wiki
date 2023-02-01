C# support for functional programming
<br><br>
## Motivation

C# was developed as an OOP language where data, state and logic are strongly coupled in instances   
of mutable classes. This makes coding in a 'functional' paradigm difficult:

- Encapsulating a State and passing it around with a dedicated access/mutation API (e.g, locking for   
  thread safety) is challenging.  

- Creating immutable Data with value semantics is challenging and enforcing immutability across a   
  solution is challenging. Also Immutable containers are cumbersome to use and have reference semantics. 

- Encapsulating pure Logic is challenging. Using static classes for logic is cumbersome and requires    
  passing relevant states to each function. 

<br />


Newer language features (records, refs, lambdas etc) allow better functional programming in C#.   
**F** Introduces a clear separation between State, Data and Logic along with support mechanisms:<br/>

- [Data](https://github.com/kofifus/F/wiki/Data) - a C# `record` (immutable with value semantics)

  F also provides Data versions of .NET collections with enhanced API, see [Collections](https://github.com/kofifus/F/wiki/Collections):  
  ```
  record ConfigData(string PhoneCountryPrefix, int MaxEmployees);

  record PhonesData : SetBase<PhonesData, string> {
    public PhonesData() : base() { }
    public PhonesData(params string[] phones) : base(phones) { }
  }

  record EmployeeData(string Name, int Age, PhonesData Phones);

  record EmployeesMapData : MapBase<EmployeesMapData, string, EmployeeData>;

  var daveData = new EmployeeData("Dave", 30, new("65321457"));
  var newDaveData = daveData with { Phones = daveData.Phones + "78901234" }; 

  var repository = new EmployeesMapData(("dave", daveData));
  repository += ("dave", newDaveData); 
  ```
  Notes:
  - `SetBase` is the base class for `Set` (the F version of ImmutableHashSet), one of the F [collections](https://github.com/kofifus/F/wiki/Collections). 
  - Inheriting `SetBase` (rather than using `Set`) makes `PhonesData` a separate type without having to   
    manually create a new record that composes a `Set`. 
  - As `PhonesData` is Data (immutable with value semantics), `EmployeeData` is Data as well and so can be   
    ie stored in a `Set` or be itself a key in a `Map`.
  - `EmployeesMapData` is Data dictionary (`Map`) mapping name to `EmployeeData`.
  - Note the use of `+=` to add a (key, value) to repository . `F` collections prefer operator overloading   
    for adding/removing  (in the same way that basic `string` does) as they are more suitable and convenient   
    for immutable types. For Map '+' will overwrite existing values.
<br/>

- [State](https://github.com/kofifus/F/wiki/State) - an instance of a class implementing `IStateVal` or `IStateRef`  

  to provide explicit clear API  for creating, accessing and mutating the state:
  ```
  var johnState = new LockedState<EmployeeData>(new("John", 35, new()); 
  
  IStateVal<EmployeeData> JohnStateVal = johnState.ToIVal;
  EmployeeData johnData = JohnStateVal.Val(); 

  IStateRef<EmployeeData> JohnStateRef = johnState.ToIRef;
  JohnStateRef.Ref((ref EmployeeData johnData) => {
    johnData = johnData with { Age=40 };
  }); 
  ```
  Notes:
  - using a `LockedState` makes access and mutation of `johnState` thread safe.
  - `JohnStateVal` is a thread safe read-only access to the State that can be passed around. 
  - `.Val()` temporarily locks the state and returns it's current (immutable) value.
  - `JohnStateRef` is a thread safe read/write access to the State that can be passed around.
  - `.Ref()` locks the state to allow mutation.   
  - `.ToIVal` and `.ToIRef` are recommended but optional and serve to make the intention (read-only vs read/write) explicit. 
<br/>

- [Logic](https://github.com/kofifus/F/wiki/Logic) - a C# `class` that is initialized with access to specific states, this saves passing the state to each API call  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;and provides precise access control: 

  ```
  class EmployeesModule {
    readonly IStateRef<EmployeesMapData> EmployeesMapState;
    readonly IStateVal<ConfigData> ConfigState;

    public EmployeesModule(IStateRef<EmployeesMapData> employeesMapState, IStateVal<ConfigData> configState)
      => (EmployeesMapState, ConfigState) = (employeesMapState, configState);

    public EmployeesMapData Val() => EmployeesMapState.Val();

    public void AddEmployee(EmployeeData employee) {
      EmployeesMapState.Ref((ref EmployeesMapData employeesMap) => {
        if (employeesMap.Count > ConfigState.Val().MaxEmployees) return; 
        employeesMap+= (employee.Name, employee); 
      });
    }

    public bool AddEmployeePhone(string name, string phone) {
      return EmployeesMapState.Ref((ref EmployeesMapData employeesMap) => {
        var employee = employeesMap[name];
        if (employee is null) return false;
        var newPhone = ConfigState.Val().PhoneCountryPrefix + phone;
        var mutatedEmployee = employee with { Phones = employee.Phones + newPhone }; 
        employeesMap+= (name, mutatedEmployee);
        return true;
      });
    }

    public EmployeeData? GetEmployee(string name) => EmployeesMapState.Val()[name];

    public PhonesData? GetEmployeePhones(string name) => GetEmployee(name)?.Phones;
  }
  ```
  Notes:
  - `EmployeeModule` is a Logic class - it's only (private) fields are the `States` that its  
    methods can access/mutate. In this case it has a Ref (mutation) access to `EmployeesMapState`  
    and a Val (read only) access to `ConfigState`.
  - `EmployeeModule` provides public read-only access to it's private state(s) via the `Val()` method,  
    this is a common (but optional) design decision. 
  - `AddEmployee` uses `Ref` to acquire a reference access to mutate `EmployeesMapState` (ie add/set  
    an employee). Using `Ref` is the _only_ way to change `EmployeesMapState` and because it is a  
    `LockedState` this operation is threadsafe (a lock is acquired internally). 
  - `AddEmployeePhone` uses `ConfigState.Val` to get the current value of `PhoneCountryPrefix` and  
    then uses a `Ref` to mutate `EmployeesMapState`. `Ref` here also returns a value to the surrounding scope.
  - `GetEmployee` and `GetEmployeePhones` uses `Val` to get access to the current value of `Employees`.
  - `EmployeesMapData` `Map` index operator returns null when the item is not found 
<br/>

- [AssertF](https://github.com/kofifus/F/wiki/AssertF) Debug time verifier that checks all types in the assembly adhere to the State/Data/Logic separation:

  ```
  record BadData(string Name, HashSet<int> Phones);

  AssertF();  
  // throws exception: 
  //   Invalid type BadData:
  //    Not Data: BadData.Phones cannot be a class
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

<br>

**Main:**
```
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
    Log(phonePrefixValLens.Val()); // "+61"

    // update configuration MaxEmployees 
    ConfigState.Ref((ref ConfigData configData) => configData = configData with { MaxEmployees = 50 }); 

    // show the configuration change journal
    Log(ConfigState.Journal.ToString('\n'));
    //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 100 }
    //  ConfigData { PhoneCountryPrefix = +61, MaxEmployees = 50 }
  }

  static void Log(string s) { Console.WriteLine(s); }
}
```



# WP-assignment (Section CSN5)

| Name | ID |
|------|----|
| Semawit Demeke | UUR00737/17 |
| Roman Andualem | UUR00992/16 |
| Tsegazeab H/Selassie | UUR01050/16 |

---

## 1. Choosing the right SDLC model

SDLC (Software Development Life Cycle) is a process used to develop software through different stages, such as:

1. Planning
2. Requirement analysis
3. System design
4. Implementation (coding)
5. Testing
6. Deployment
7. Maintenance

### A. Flight-control software for a commercial aircraft

**Recommended: Spiral Model**

The Spiral Model is the most suitable because flight-control software is a safety-critical system. A small error can cause serious accidents or loss of human life.

**Why choose the Spiral Model?**

- **High risk management:** The Spiral Model identifies and analyzes risks at every cycle before moving forward.
- **Continuous testing:** Each development cycle includes evaluation and testing to identify errors early.
- **Improved quality:** It focuses on reliability, safety, and correctness.
- **Customer evaluation:** The system can be reviewed at different stages to ensure it meets the required standards.

**Waterfall**

Waterfall can also be suitable because aircraft software usually has well-defined requirements, extensive documentation, and strict development procedures.

However, Spiral is particularly useful when risk analysis is the main priority.

### How do the three factors influence the decision?

**Requirements stability**

- **Stable requirements:** Waterfall can be suitable because requirements are clearly defined before development.
- **Changing requirements:** Agile or RAD is more suitable because changes can be introduced easily.

**Risk tolerance**

- **Low risk tolerance:** Spiral is suitable because it identifies and manages risks throughout development.
- **Higher tolerance for controlled experimentation:** Agile and RAD can be suitable for smaller, less safety-critical applications.

**Timing of testing**

- In Waterfall, testing is generally performed after the implementation phase.
- In Spiral, testing and risk evaluation happen during every cycle.
- In Agile, testing is performed continuously during each sprint.
- In RAD, prototypes are tested and improved frequently.

The three main factors for choosing the right SDLC model are:

1. **Size:** the size and complexity of the project.
2. **Risk:** the level of risk involved in the project.
3. **Requirement Stability:** whether requirements are fixed or frequently changing.

---

## 2. The Hidden Trade-offs of Rapid Application Development (RAD)

RAD (Rapid Application Development) is a software development model that focuses on rapid prototyping, quick development, user feedback, and fast delivery rather than extensive upfront planning.

Although RAD helps developers create software quickly, it can create problems in the future if proper planning and system design are ignored.

### Reasons why RAD can create scalability problems

Scalability refers to the ability of software to handle an increasing number of users, data, and workloads without losing performance.

RAD can create scalability problems for the following reasons:

**A. Time-boxed delivery**

RAD focuses on delivering software within a short, fixed period. Developers may use shortcuts to finish the project quickly instead of designing a system that supports future growth.

**B. Architectural debt**

Because developers prioritize speed over proper architecture, the system may become difficult to expand, maintain, and add new features to.

**Example:** A food-delivery application works with 100 users, but when the number of users increases to 10,000, the application becomes slow because its architecture was not designed for growth.

### Reasons why RAD can create reliability problems

Reliability refers to the ability of software to operate correctly and consistently without failure over a period of time.

**A. Prototyping over heavy planning**

RAD emphasizes building prototypes quickly instead of spending enough time on detailed planning. This can cause developers to overlook important system requirements and possible failures.

**B. Lack of deep risk analysis**

Developers may fail to identify security problems, system failures, and other risks before releasing the software.

**C. High availability demands**

Some systems must remain available and operational almost all the time. If developers do not properly plan and test for failures, the system may crash or become unavailable when users need it.

**Example:** A banking application developed without sufficient risk analysis and testing may fail during financial transactions, making the service temporarily unavailable.

---

## 3. Balancing Software Development Principles

Following software development principles too strictly can sometimes make a program unnecessarily complicated.

- **DRY (Don't Repeat Yourself):** Avoid writing the same code repeatedly. Instead, reuse code when appropriate.
- **KISS (Keep It Simple, Stupid):** Keep the program as simple as possible and avoid unnecessary complexity.
- **YAGNI (You Aren't Gonna Need It):** Don't implement features that are not currently required.
- **Separation of Concerns:** Divide a program into separate parts, where each part handles a specific responsibility.

### How can DRY and Separation of Concerns violate KISS and YAGNI?

This happens when developers create too many classes, methods, and abstractions just to avoid repeating a small amount of code.

**For example:** Imagine a developer wants to create a simple program that adds two numbers.

A simple solution:

```csharp
int a = 10;
int b = 20;
int sum = a + b;
Console.WriteLine(sum);
```

An over-engineered solution might create:

- A separate class for adding numbers.
- Another class for calculations.
- An interface for mathematical operations.
- An abstract class for arithmetic.
- Multiple methods for a simple addition operation.

This makes a simple program unnecessarily complicated.

### What is the main problem?

- **Violating KISS:** The program becomes more complicated than necessary.
- **Violating YAGNI:** The developer creates unnecessary classes and features that may never be used.
- **Overusing DRY:** The developer may create complicated reusable code even when a little repetition would be easier.
- **Overusing Separation of Concerns:** Too many separate components make the program difficult to understand and maintain.

---

## 4. The Economics of Testing and Code Quality

The cost of fixing errors increases as software development progresses because errors discovered late may affect many other parts of the system.

### A. Why is fixing errors cheaper in the early stages?

The SDLC (Software Development Life Cycle) includes several stages:

| Early stages | Later stages |
|--------------|--------------|
| Requirement analysis | Testing |
| System design | Deployment |
| Coding/implementation | Maintenance |

**Consider an example:** A developer misunderstands a requirement that says a user should log in using an email and password.

**If the error is discovered early (requirement stage):**

- The developer only needs to correct the requirement document.

**If the error is discovered during coding:**

- The developer may need to change the code and related components.

**If the error is discovered after deployment:**

The developer may need to:

- Modify the existing code.
- Change the database.
- Retest the entire system.
- Release an update.
- Inform users about the correction.

Therefore, fixing errors becomes more expensive over time.

### B. How do TDD and Code Reviews help reduce costs?

**1. Test-Driven Development (TDD)**

TDD is a software development approach in which developers write tests before writing the actual program code.

It follows three main steps:

- **Red:** Write a test that initially fails.
- **Green:** Write code to make the test pass.
- **Refactor:** Improve the code while keeping the test passing.

**2. Code Reviews**

Code review is the process where another developer examines the code written by a programmer to identify mistakes and suggest improvements.

**For example:** A developer writes a login program but accidentally allows users to log in without checking their passwords. During code review, another developer identifies this security problem before the software is released.

### How do defects become bigger problems?

An error in an early stage can affect other parts of the system.

**For example:**

1. An incorrect requirement leads to incorrect system design.
2. Incorrect design leads to incorrect code.
3. Incorrect code creates testing failures.
4. If the error is not discovered, it may affect users after deployment.

This is why early testing and code reviews are important.

---

## 5. MSIL, JIT and the Platform Independence Paradox

### A. What is MSIL?

MSIL stands for Microsoft Intermediate Language.

It is an intermediate language produced when C# source code is compiled.

It is CPU-independent, meaning it is not directly written for a specific processor such as Intel or AMD.

**For example:** When we write a C# program:

```csharp
Console.WriteLine("Hello World");
```

The compiler converts the C# source code into MSIL.

### B. What is JIT?

JIT stands for Just-In-Time compiler.

It converts MSIL into native machine code that the computer's processor can understand and execute.

The process is:

1. C# Source Code (written by the programmer)
2. C# Compiler
3. MSIL (CPU-independent intermediate code)
4. JIT Compiler
5. Native Machine Code (executed by the processor)

### C. If MSIL is CPU-independent, why is traditional .NET Framework Windows-dependent?

Although MSIL is CPU-independent, the program also needs a runtime environment and supporting libraries to execute.

Traditional .NET Framework applications depend on:

1. **CLR (Common Language Runtime):** Provides the environment for executing .NET programs. Traditional .NET Framework's CLR is Windows-specific.
2. **Windows-specific libraries and APIs:** Some applications use Windows features such as Windows Forms and Windows Registry.

Therefore, even though MSIL can be CPU-independent, the runtime and libraries may depend on Windows.

### D. How did Mono change this?

Mono provided a solution to this limitation.

Mono is an alternative, cross-platform implementation of the .NET framework.

It allows supported .NET applications to run on different operating systems, including:

- Windows
- Linux
- macOS

It provides its own runtime and supporting libraries instead of depending entirely on the Windows-specific .NET Framework runtime.

---

## 6. Managed vs Unmanaged Code & Language Interoperability

### A. Managed Code

Managed code is code that executes under the control of the CLR (Common Language Runtime).

The CLR provides services that make programs safer and more reliable.

**Important CLR services:**

1. **Garbage Collection (GC):** Automatically removes objects that are no longer being used and frees their memory.
   *Example:* When an object is no longer needed, the garbage collector can reclaim its memory without the programmer manually freeing it.

2. **Type Safety:** Ensures that data is used according to its correct data type.
   *Example:* It prevents treating a string as an integer without a valid conversion.

3. **Metadata:** Stores information about the program, such as classes, methods, properties, and data types. The CLR uses this information to understand and manage the program.

4. **Array Bounds Checking:** Prevents accessing an array outside its valid index range.
   *Example:*

   ```csharp
   int[] numbers = { 10, 20, 30 };
   Console.WriteLine(numbers[5]);
   ```

   This produces an `IndexOutOfRangeException` rather than silently accessing an invalid array location.

### B. Unmanaged Code

Unmanaged code executes outside the control of the CLR.

Examples include traditional C and C++ programs and native Win32 code.

It requires more responsibility from programmers when managing memory and resources.

Possible problems include:

- **Memory leaks:** Memory is not properly released.
- **Buffer overflows:** A program writes beyond the allocated memory.
- **Invalid memory access:** A program accesses memory it should not access.
- **Type-related errors:** Incorrect handling of data types.

### C. What is Language Interoperability?

Language interoperability means different programming languages can work together in the same application.

**For example:**

- One developer writes a class using C#.
- Another developer writes a different class using VB.NET.
- Both classes can work together in the same .NET application.

**How is this possible?**

It is possible because both languages compile into MSIL and follow common .NET type rules.

### D. Role of MSIL and CTS

**1. MSIL (Microsoft Intermediate Language)**

MSIL is an intermediate language generated when .NET source code is compiled.

C# and VB.NET both compile into MSIL, which allows their compiled components to work with the .NET runtime.

**2. CTS (Common Type System)**

CTS defines common data types and rules that .NET languages follow.

**For example:**

- C# uses `string`.
- VB.NET uses `String`.

Although they are written differently, both represent the same underlying .NET type: `System.String`.

Similarly:

- C# `int`
- VB.NET `Integer`

Both represent `System.Int32`.

All .NET types ultimately derive from `System.Object` (with the distinction that value types derive through `System.ValueType`).

The CTS prevents data conflicts by ensuring that different .NET languages understand common data types consistently.

---

## 7. Solving "DLL Hell": Assemblies, Manifests, and Namespaces (Logical & Conceptual)

### What is DLL Hell?

DLL Hell is a problem that occurred in traditional Windows applications when different programs depended on different versions of the same DLL file.

A DLL (Dynamic Link Library) contains reusable code that multiple applications can use.

### How does .NET solve DLL Hell?

.NET uses assemblies, manifests, strong names, and the Global Assembly Cache.

**1. Assembly**

An assembly is the basic unit of deployment and versioning in .NET.

It can be:

- An `.exe` file
- A `.dll` file

It contains compiled code and metadata.

**Example:** `HospitalManagement.dll` can contain classes and methods used by a hospital management application.

**2. Manifest and Metadata**

A manifest contains information that identifies an assembly.

It includes:

- Assembly name
- Version number
- Culture information
- Strong-name information, if present
- Referenced assemblies

Metadata describes the types, classes, methods, and other information contained in the assembly.

These help the CLR identify and load the correct components.

**3. Strong Name**

A strong name provides a unique identity for an assembly.

It includes:

- Assembly name
- Version
- Culture
- Public key information

It uses a cryptographic signature to help verify assembly identity and integrity.

This helps distinguish different assemblies, even when they have the same name.

**Important:** A strong name does not automatically make an assembly secure or trusted.

**4. Global Assembly Cache (GAC)**

GAC is a machine-wide storage location for shared .NET Framework assemblies.

It allows multiple applications to use shared assemblies with different versions installed side by side.

**For example:**

- Library.dll version 1.0
- Library.dll version 2.0

Both versions can exist in the GAC.

### C. Private Assemblies and Shared Assemblies

| Private Assembly | Shared Assembly |
|------------------|-----------------|
| Used by one application | Can be used by multiple applications |
| Usually stored in the application's folder | Traditionally stored in the GAC for .NET Framework |
| Does not need to be installed in GAC | Strong-named for GAC installation |
| Application-specific deployment | Machine-wide deployment |

### D. Difference Between Namespace and Assembly

**Namespace = Logical grouping of classes.**

A namespace organizes related classes to avoid naming conflicts and make code easier to manage.

**Example:**

```csharp
namespace University
{
    class Student
    {
    }
}
```

Here, `University` is a namespace.

**Assembly = Physical grouping of compiled code.**

An assembly is a physical file, usually `.dll` or `.exe`, that contains compiled code and metadata.

**Example:** `University.dll`

**Why are they not interchangeable?**

Because they perform different purposes.

| Namespace | Assembly |
|-----------|----------|
| Logical organization | Physical organization |
| Groups related classes | Groups compiled code |
| Exists in source-code organization | Exists as a compiled file |
| Can span multiple assemblies | Can contain multiple namespaces |

---

## 8. Abstraction in Data Access

### A. What is ADO.NET?

ADO.NET is a .NET technology used to connect applications to databases and retrieve, insert, update, and delete data.

It allows developers to work with:

- DataSets
- DataTables
- DataReaders
- Database connections
- SQL commands

### B. Why are manual connections and DataSets error-prone?

**1. Connection management**

Developers must properly open and close database connections. If connections are not closed correctly, they can waste resources.

**2. Manual SQL queries**

Developers must write SQL queries themselves. Incorrect SQL statements can cause errors or return incorrect results.

**3. Data conversion**

Developers must convert database values into appropriate programming-language types. Incorrect conversions can cause errors.

**4. DataSet complexity**

A DataSet stores data in memory and can contain multiple DataTables and relationships. Managing and updating these structures manually can become complicated.

**5. Repeated code**

Developers may write similar database connection and data-handling code repeatedly.

### C. What is Entity Framework (EF)?

Entity Framework is an Object Relational Mapper (ORM).

ORM means Object Relational Mapping.

It allows developers to work with database tables as programming-language objects instead of manually handling every SQL operation.

### D. What is LINQ?

LINQ stands for Language Integrated Query.

It allows developers to query and manipulate data using a consistent syntax inside .NET languages.

**Example:**

```csharp
var result = students
    .Where(s => s.Age > 20)
    .ToList();
```

This selects students whose age is greater than 20.

### E. How does LINQ standardize querying?

LINQ provides a consistent query approach across different data sources.

It can be used with:

- **SQL databases:** Through LINQ providers such as Entity Framework.
- **XML:** To query and retrieve XML data.
- **Collections:** To search and filter lists and arrays in memory.

### F. Advantages and Disadvantages of Entity Framework

**What is the main difference?**

- **ADO.NET:** Lower-level database access. The programmer manages connections, SQL queries and data conversion.
- **Entity Framework:** Higher-level database access. The framework maps database tables to objects and handles much of the database interaction.

---

## 9. Under the Hood of Event-Driven Programming (Conceptual & Applied)

### A. Event-Driven Programming

Event-driven programming is a programming approach in which the execution of code depends on events or actions performed by the user or system.

**Examples of events:**

- Clicking a button.
- Pressing a keyboard key.
- Moving the mouse.
- Closing a window.
- Selecting an item.

In Windows Forms, the application waits for user actions and responds when an event occurs.

### B. What Happens When a User Clicks a Button?

Consider a Windows Forms application containing a button named `btnSubmit`.

The process happens in the following order:

**Step 1: Application starts**

The application begins execution from the `Main()` method.

**Step 2: Form is created**

The program creates the main form and initializes its controls, such as buttons, textboxes, and labels.

**Step 3: Main message loop starts**

The application enters a message loop. The message loop continuously waits for messages from Windows, such as mouse clicks and keyboard input.

**Step 4: User clicks the button**

The user clicks the Submit button using the mouse. Windows detects the action and sends the corresponding mouse messages to the application.

**Step 5: Event occurs**

The button recognizes the click and raises a `Click` event.

**Step 6: Event listener receives the event**

The application has a registered listener for the button's `Click` event. The listener is connected to a method that should execute when the event occurs.

**Step 7: Event handler executes**

The event handler contains the instructions that respond to the event.

**Example:**

```csharp
private void btnSubmit_Click(object sender, EventArgs e)
{
    MessageBox.Show("Button Clicked!");
}
```

When the user clicks the button, this method executes and displays a message.

**Step 8: Application returns to waiting**

After the event handler finishes, the application returns to the message loop and waits for another event.

This process continues until the user closes the application.

### C. The process can be summarized as:

1. Application starts
2. `Main()` method
3. Main message loop
4. Waits for Windows messages
5. User clicks a button
6. Click event occurs
7. Event listener / delegate
8. Connects the event to the response method
9. Event handler executes

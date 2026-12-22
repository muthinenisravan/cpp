# C++ Chapter 3 — Constructors

> Interview-oriented revision notes. Target standard: C++20.

## 1. What is a constructor?

A constructor is a special member function used to initialize an object.

- Has the same name as the class.
- Has no return type.
- Is invoked when an object is constructed.
- Can be overloaded.
- Can have default arguments.
- Cannot be `virtual` or `static`.

```cpp
class Demo {
public:
    Demo() {
        std::cout << "Constructor called\n";
    }
};
```

## 2. Default constructors

A default constructor is a constructor that can be called without supplying arguments.

```cpp
class Demo {
public:
    Demo() {}
};
```

A constructor with default arguments can also qualify:

```cpp
class Demo {
public:
    Demo(int x = 10) {}
};
```

Important rules:

- If you declare a constructor, the compiler does not implicitly generate a default constructor.
- You can explicitly request a defaulted one with `Demo() = default;`.
- Two constructors that are both callable with zero arguments can make `Demo d;` ambiguous.

## 3. Parameterized constructors and overloading

A class can provide multiple constructors:

```cpp
class Demo {
public:
    Demo() {}
    Demo(int x) {}
    Demo(int x, int y) {}
};
```

Constructor selection uses overload resolution. For standard conversions, the broad ranking is:

1. Exact match
2. Promotion
3. Conversion

Examples:

| Conversion | Category |
|---|---|
| `char` → `int` | Promotion |
| `short` → `int` | Promotion, when `int` can represent all values |
| `float` → `double` | Promotion |
| `int` → `double` | Conversion |
| `int` → `long` | Conversion |
| `unsigned int` → `int` | Conversion |

If two viable overloads have equally ranked conversions and neither is better, the call can be ambiguous.

Examples:

```cpp
void f(int);
void f(double);

f(10);    // int: exact match
f(10.5f); // double: float-to-double promotion
f('A');   // int: char-to-int promotion
```

## 4. Member initializer lists

A member initializer list initializes data members before the constructor body executes.

```cpp
class Demo {
    int x;
    int y;

public:
    Demo(int a, int b) : x(a), y(b) {}
};
```

Prefer member initializer lists because they directly initialize members rather than default-initializing them and then assigning in the constructor body.

They are required for reference members and `const` members:

```cpp
class Demo {
    const int x;
    int& ref;

public:
    Demo(int value, int& r) : x(value), ref(r) {}
};
```

## 5. Member initialization order

Members are initialized in their **declaration order**, not the order written in the initializer list.

```cpp
class Demo {
    int x;
    int y;

public:
    Demo() : y(20), x(10) {}
};
```

Actual order:

1. `x` is initialized to `10`.
2. `y` is initialized to `20`.

Write initializers in declaration order. Compilers can warn about mismatches with options such as `-Wreorder`.

Be careful not to read a member before it has been initialized. For example, if `x` is declared before `y`, then `x(y)` reads `y` before its initialization.

## 6. Default member initializers

A data member can have a default value in its declaration:

```cpp
class Demo {
    int x = 10;

public:
    Demo() {}
    Demo(int value) : x(value) {}
};
```

- `Demo a;` gives `x` the value `10`.
- `Demo b(50);` gives `x` the value `50`.

A member initializer supplied by the constructor takes precedence over the default member initializer.

## 7. Delegating constructors

A constructor can delegate initialization to another constructor of the same class.

```cpp
class Demo {
    int x;

public:
    Demo() : Demo(10) {
        x = 20;
    }

    Demo(int value) : x(value) {}
};
```

Execution sequence:

1. `Demo d;` enters the default constructor.
2. It delegates to `Demo(10)`.
3. `Demo(int)` initializes `x` to `10` and completes.
4. The default constructor body executes and assigns `x = 20`.

Final value: `x == 20`.

Rules:

- Delegation is written in the member initializer list.
- A delegating constructor's initializer list must contain only the delegating constructor initializer.
- Delegation cycles are ill-formed.

## 8. Explicit constructors

The `explicit` keyword prevents a constructor from being used for implicit conversions.

```cpp
class Demo {
public:
    explicit Demo(int x) {}
};

Demo a(10);  // Valid: direct initialization
Demo b{10};  // Valid: direct-list initialization
// Demo c = 10; // Error: copy initialization cannot use this conversion
```

Use `explicit` for single-argument constructors unless implicit conversion is intentional.

### Compare copy initialization and direct-list initialization

```cpp
class Demo {
public:
    explicit Demo(int) {}
    Demo(double) {}
};

Demo a = 10; // Calls Demo(double): explicit int constructor cannot supply the implicit conversion
Demo b{10};  // Calls Demo(int): direct-list initialization permits explicit constructors
```

## 9. `= default`

`= default` requests a compiler-generated implementation of a special member function.

```cpp
class Demo {
public:
    Demo() = default;
    Demo(int x) {}
};
```

Because a constructor has been declared, an implicit default constructor would not otherwise be generated. Explicitly defaulting it makes default construction available.

Special member functions that can be defaulted include constructors, assignment operators and the destructor. Their copy/move behavior will be covered in a later chapter.

## 10. `= delete`

`= delete` makes a function unavailable.

```cpp
class Demo {
public:
    Demo(int) {}
    Demo(double) = delete;
};

Demo a(10);    // Valid
// Demo b(10.5); // Error: deleted double overload is the best match
```

A deleted function still participates in overload resolution. If it is selected as the best viable overload, the program is ill-formed.

## 11. `std::initializer_list` constructors

A class can define a constructor that accepts `std::initializer_list<T>`.

```cpp
#include <initializer_list>

class Demo {
public:
    Demo(int) {}
    Demo(std::initializer_list<int>) {}
};

Demo a{10, 20}; // initializer_list constructor
Demo b{10};     // initializer_list constructor
Demo c(10);     // int constructor
```

Key rules:

- During list-initialization, initializer-list constructors are considered in a privileged first phase.
- If no initializer-list constructor is viable, ordinary constructors are considered.
- Narrowing conversions are prohibited in list-initialization.
- If an initializer-list constructor is selected but its element conversion is narrowing, the program is ill-formed; the compiler does not fall back to an ordinary constructor.

Example:

```cpp
// Demo d{10.5}; // Error: double-to-int narrowing for initializer_list<int>
```

### Empty braces

```cpp
class Demo {
public:
    Demo() {}
    Demo(std::initializer_list<int>) {}
};

Demo a;    // Default-initialization: calls Demo()
Demo b{};  // Direct-list-initialization: selects initializer_list constructor
```

### `std::vector` example

```cpp
#include <vector>

std::vector<int> a{10, 20}; // Two elements: 10 and 20
std::vector<int> b(10, 20); // Ten elements, each equal to 20
```

## 12. Four initialization styles

| Initialization | Syntax | Meaning |
|---|---|---|
| Default initialization | `Demo a;` | No initializer is provided |
| Direct initialization | `Demo a(10);` | Parentheses provide arguments |
| Copy initialization | `Demo a = 10;` | Uses `=`; may use an implicit converting constructor |
| Direct-list initialization | `Demo a{10};` | Braces; initializer-list overloads receive priority |

### Combined example

```cpp
class Demo {
public:
    Demo() {}
    explicit Demo(int) {}
    Demo(double) {}
};

Demo a;       // Default constructor
Demo b(10);   // Explicit int constructor
Demo c = 10;  // Double constructor
Demo d{10};   // Explicit int constructor
```

Important terminology:

- Copy initialization does not necessarily copy an existing object. `Demo c = 10;` constructs an object from an integer.
- Direct initialization and direct-list initialization can use explicit constructors.
- Copy initialization cannot use an explicit constructor to perform an implicit conversion.
- Direct-list initialization prohibits narrowing conversions.

## 13. Interview traps checklist

- [ ] Constructor initialization order follows member declaration order.
- [ ] A user-declared constructor prevents implicit default-constructor generation.
- [ ] A constructor whose parameters all have default arguments can qualify as a default constructor.
- [ ] A delegating constructor's target completes before the delegating constructor body runs.
- [ ] `explicit` prevents implicit conversion through that constructor.
- [ ] Deleted overloads still participate in overload resolution.
- [ ] Initializer-list constructors receive priority during list-initialization.
- [ ] Narrowing conversions are prohibited in list-initialization.
- [ ] `Demo a;` and `Demo a{};` can call different constructors.
- [ ] `std::vector<int>{10, 20}` and `std::vector<int>(10, 20)` have different meanings.

## 14. Quick self-test

1. Why does declaration order matter more than initializer-list order?
2. What is the difference between `Demo a;` and `Demo a{};` when an initializer-list constructor exists?
3. Why can `Demo a = 10;` select a `double` constructor when an `explicit int` constructor also exists?
4. Why does `Demo a{10.5};` fail when the class has an `initializer_list<int>` constructor?
5. Why does a deleted overload still cause a compilation error if it is the best match?

## Next chapter

**Chapter 4 — Destructors and Object Lifetime**

Planned topics:

- Destructor fundamentals and syntax
- Destruction order
- Constructor/destructor interaction
- Object lifetime and storage duration
- RAII and resource management
- Member and base-class destruction
- Virtual destructors
- Common interview scenarios
"""
pypandoc.convert_text(markdown, "md", format="md", outputfile=str(path), extra_args=["--standalone"])
print(f"Created: {path}\nSize: {path.stat().st_size:,} bytes")

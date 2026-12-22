# C++ Chapter 1 --- Class Fundamentals

> Interview-oriented revision notes. Target standard: C++20.

## 1. What is a class?

A class is a user-defined type that combines data (data members) and
behavior (member functions) into one unit.

``` cpp
class Car {
private:
    int speed;

public:
    void accelerate() {
        ++speed;
    }
};
```

-   A class defines a type; an object is an instance of that type.
-   A class declaration describes the members and their access.
-   Objects have their own non-static data-member subobjects.

## 2. Class vs. struct

In C++, `class` and `struct` have essentially the same language
capabilities. The key default-access difference is:

  Feature                     `class`     `struct`
  --------------------------- ----------- ----------
  Default member access       `private`   `public`
  Default base-class access   `private`   `public`

``` cpp
class A {
    int value; // private by default
};

struct B {
    int value; // public by default
};
```

Both can have constructors, destructors, member functions, inheritance,
access specifiers, static members and templates.

A common convention is to use `struct` for simple data aggregates and
`class` when encapsulation/invariants are central. This is a convention,
not a restriction.

## 3. Objects and members

``` cpp
class Student {
public:
    int id;                 // data member
    void printId() const {  // member function
        std::cout << id;
    }
};

Student s1;
Student s2;
```

-   `s1` and `s2` are separate objects.
-   Each object has its own non-static `id` subobject.
-   Calling `s1.printId()` operates on `s1`.

## 4. Access specifiers

C++ provides three main access specifiers:

### `public`

Accessible from any code that can access the object/type.

### `private`

Accessible to members and friends of the class. It is the default access
level for members of a `class`.

### `protected`

Accessible to members and friends of the class and to members/friends of
derived classes, subject to the inheritance access rules.

``` cpp
class Example {
public:
    int publicValue;

protected:
    int protectedValue;

private:
    int privateValue;
};
```

Encapsulation uses access control to protect invariants and expose a
deliberate interface.

## 5. Static and non-static data members

### Non-static data members

Each object has its own non-static data-member subobject.

``` cpp
class Counter {
public:
    int value = 0;
};

Counter a;
Counter b;

a.value = 10;
// b.value remains 0
```

### Static data members

A static data member belongs to the class, not separately to each
object. All objects refer to the same static member.

``` cpp
class Counter {
public:
    inline static int count = 0; // C++17 and later

    Counter() {
        ++count;
    }
};
```

``` cpp
Counter a;
Counter b;

std::cout << Counter::count; // 2
```

Before C++17, a static data member generally needed an out-of-class
definition when odr-used:

``` cpp
class Counter {
public:
    static int count;
};

int Counter::count = 0;
```

A static data member does not form part of each object, so it does not
increase `sizeof(Counter)`.

## 6. Static and non-static member functions

### Non-static member function

-   Operates on a particular object.
-   Has an implicit object parameter, commonly accessed through `this`.
-   Can access both static and non-static members.

``` cpp
class Demo {
    int value = 10;

public:
    void show() const {
        std::cout << value;
    }
};
```

### Static member function

-   Belongs to the class, not a particular object.
-   Has no `this` pointer.
-   Cannot directly access non-static members because it has no
    particular object.
-   Can access static members.

``` cpp
class Demo {
    inline static int count = 0;

public:
    static void showCount() {
        std::cout << count;
    }
};

Demo::showCount();
```

## 7. Are member functions stored in every object?

No. Non-static data members are part of each object. Member-function
code is not duplicated inside every object.

A member function is generally compiled as shared program code and
invoked with an object context (the implicit object parameter). Do not
assume a particular physical representation or ABI layout unless
discussing a specific implementation.

## 8. Encapsulation example

``` cpp
class BankAccount {
private:
    double balance = 0.0;

public:
    bool deposit(double amount) {
        if (amount <= 0.0) {
            return false;
        }

        balance += amount;
        return true;
    }

    double getBalance() const {
        return balance;
    }
};
```

The private state prevents callers from directly assigning an invalid
balance. Public operations enforce the class invariant.

## 9. Interview revision checklist

-   [ ] A class defines a type; an object is an instance.
-   [ ] `class` and `struct` have the same capabilities; their default
    access differs.
-   [ ] Class members are private by default; struct members are public
    by default.
-   [ ] Each object has its own non-static data members.
-   [ ] Static data members are shared at class scope.
-   [ ] Static member functions have no `this` pointer.
-   [ ] Non-static member functions operate on an object.
-   [ ] Member-function code is not stored separately inside every
    object.
-   [ ] Access control supports encapsulation and invariant protection.

## 10. Quick self-test

1.  What is the default access level of a class member and a struct
    member?
2.  If two objects change the same non-static member name, do they
    affect each other?
3.  Why can a static member function not directly access a non-static
    data member?
4.  Does a static data member contribute to the size of each object?
5.  Are member functions duplicated inside every object?

## Next chapter

**Chapter 2 --- Object Memory and Layout**

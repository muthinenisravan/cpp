# C++ Chapter 2 --- Object Memory and Layout

> Interview-oriented revision notes. Target standard: C++20.

## 1. `sizeof` and object size

`sizeof(T)` gives the size, in bytes, of an object of type `T` (or the
type itself where permitted). It includes padding that is part of the
object's representation.

``` cpp
#include <iostream>

class Empty {};

int main() {
    std::cout << sizeof(Empty);
}
```

An empty class has a nonzero size. In typical implementations,
`sizeof(Empty)` is `1`, so distinct complete objects can have distinct
addresses.

Do not treat `1` as a universal size for every possible implementation;
the language guarantees a nonzero size for complete object types, while
exact layout is implementation-dependent.

## 2. Padding and alignment

Compilers may insert padding between members or at the end of a class to
satisfy alignment requirements.

``` cpp
#include <iostream>

struct Example {
    char c;
    int i;
    char d;
};

int main() {
    std::cout << sizeof(Example) << '\n';
}
```

The likely layout on a common platform is:

-   `c`: 1 byte
-   padding before `i`
-   `i`: commonly 4 bytes
-   `d`: 1 byte
-   tail padding so the object size satisfies its alignment

The exact size and offsets depend on the implementation and ABI.

### Why padding exists

Some types have alignment requirements. An object of a type must be
placed at an address satisfying that type's alignment. Padding allows
members and complete objects to meet those requirements.

Use `alignof(T)` to query a type's alignment requirement:

``` cpp
std::cout << alignof(Example);
```

## 3. Member declaration order affects layout

Non-static data members are laid out in declaration order, subject to
permitted implementation details and padding.

``` cpp
struct A {
    char c;
    int i;
    char d;
};

struct B {
    int i;
    char c;
    char d;
};
```

On many common ABIs, `B` may be smaller than `A` because grouping
members with larger alignment requirements can reduce padding. Do not
assume exact sizes without checking the target compiler and ABI.

**Interview tip:** Explain padding and alignment first; use measured
`sizeof` and `alignof` for platform-specific claims.

## 4. Static data members and object size

Static data members are not subobjects of each class instance and do not
contribute to the size of each object.

``` cpp
class Demo {
    int x;
    inline static int count = 0;
};
```

`sizeof(Demo)` accounts for the non-static object representation and any
required padding, not the separate static `count` object.

## 5. The `this` pointer

Inside a non-static member function, `this` points to the object on
which the function was invoked.

``` cpp
class Demo {
    int value = 0;

public:
    void setValue(int value) {
        this->value = value;
    }
};
```

-   `this` is available in non-static member functions.
-   It is not available in static member functions.
-   `this` is not a data member stored inside the object.
-   It therefore does not add to `sizeof` the object.

For a class `Demo`, the type of `this` inside a non-const member
function is `Demo*`; inside a `const` member function it is
`const Demo*` (ignoring ref-qualifier details).

## 6. Const member functions

A `const` member function promises not to modify the object's ordinary
non-mutable state through the implicit object parameter.

``` cpp
class Demo {
    int value = 10;

public:
    int getValue() const {
        return value;
    }
};
```

A const object can call const member functions:

``` cpp
const Demo d;
d.getValue(); // valid
```

A const member function cannot directly modify a non-mutable data
member:

``` cpp
class Demo {
    int value = 10;

public:
    void update() const {
        // value = 20; // Error
    }
};
```

## 7. `mutable`

A `mutable` data member can be modified even inside a const member
function.

``` cpp
class Cache {
    mutable int accessCount = 0;

public:
    int read() const {
        ++accessCount;
        return accessCount;
    }
};
```

Use `mutable` for logically non-const implementation details such as
caches, counters or synchronization state---not to bypass
const-correctness indiscriminately.

## 8. `const_cast`

`const_cast` can add or remove cv-qualification from a pointer or
reference.

``` cpp
int value = 10;
const int& ref = value;

int& writable = const_cast<int&>(ref);
writable = 20; // Valid: the original object is non-const
```

But modifying an object that was originally defined as const through a
cast-away-const reference or pointer is undefined behavior:

``` cpp
const int value = 10;
const int* p = &value;

int* q = const_cast<int*>(p);
// *q = 20; // Undefined behavior
```

**Rule:** `const_cast` does not make a genuinely const object
modifiable.

## 9. Const and ref-qualified member-function overloads

Member functions can be overloaded based on the cv-qualification and
ref-qualification of the implicit object parameter.

``` cpp
class Demo {
public:
    void show() & {
        std::cout << "non-const lvalue\n";
    }

    void show() const & {
        std::cout << "const lvalue\n";
    }

    void show() && {
        std::cout << "rvalue\n";
    }
};
```

Example calls:

``` cpp
Demo a;
const Demo b;

a.show();            // non-const lvalue overload
b.show();            // const lvalue overload
Demo{}.show();       // rvalue overload
```

-   `&` ref-qualifier: callable on lvalues.
-   `&&` ref-qualifier: callable on rvalues.
-   `const` qualification permits calls on const objects and affects
    overload selection.

## 10. Storage duration: automatic and dynamic

Storage duration describes the minimum potential lifetime of storage.
Common categories include automatic and dynamic storage duration.

### Automatic storage duration

``` cpp
void function() {
    Demo local; // automatic storage duration
} // local's lifetime ends when its scope exits
```

### Dynamic storage duration

``` cpp
Demo* ptr = new Demo;
// use ptr
delete ptr;
```

The dynamically allocated object remains alive until it is destroyed,
for example by `delete` or an owning resource manager.

**Important:** The C++ standard specifies storage duration and object
lifetime, not a mandatory physical "stack" or "heap" implementation.
Those are common implementation models, not the language guarantee.

Prefer RAII types such as `std::unique_ptr`, containers and other
standard-library resource owners over manual `new`/`delete` in ordinary
application code.

## 11. Interview revision checklist

-   [ ] Empty complete class objects have nonzero size; commonly
    `sizeof(Empty) == 1`.
-   [ ] `sizeof` includes padding.
-   [ ] Padding is used to satisfy alignment requirements.
-   [ ] Member order can affect padding and total object size.
-   [ ] Exact object sizes are implementation/ABI-dependent.
-   [ ] Static data members do not contribute to each object's size.
-   [ ] `this` is an implicit object pointer, not a stored data member.
-   [ ] Const member functions cannot modify ordinary non-mutable
    members.
-   [ ] `mutable` permits modification of a member in a const member
    function.
-   [ ] Casting away const does not permit modifying an object
    originally defined as const.
-   [ ] Ref-qualified functions distinguish lvalue and rvalue objects.
-   [ ] The standard defines storage duration, not a required stack/heap
    layout.

## 12. Quick self-test

1.  Why does an empty class typically have `sizeof` equal to 1 rather
    than 0?
2.  What is padding, and why does the compiler insert it?
3.  Why can reordering members change `sizeof`?
4.  Does `this` occupy memory inside each object?
5.  Can a static member function access a non-static member directly?
6.  What does `mutable` permit inside a const member function?
7.  Why is modifying an originally const object through `const_cast`
    undefined behavior?
8.  Does C++ require automatic objects to live on a physical stack and
    dynamic objects on a physical heap?

## Next chapter

**Chapter 3 --- Constructors**

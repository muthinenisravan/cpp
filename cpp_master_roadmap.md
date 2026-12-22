# C++20 Master Roadmap — Senior-Level Interview Preparation

## Goal

Build deep, practical C++20 knowledge for senior-level C++ roles, especially embedded, Linux/system-level, infrastructure, and performance-critical engineering.

This roadmap covers the C++ language, object model, standard library, memory, concurrency, performance, and engineering practices. DSA, Linux systems programming, networking, and system design remain separate learning tracks.

## Learning approach

- Learn concepts from first principles, then connect them to real code and implementation behavior.
- Use diagnostic questions before assuming a topic is mastered.
- Practise coding, debugging, and explaining trade-offs.
- Focus on standard C++20 behavior; identify implementation- or ABI-specific behavior separately.
- Maintain chapter notes, progress, and mistakes in the repository.
- Do not restart completed chapters unless an assessment exposes a meaningful gap.

## Phase 0 — Core C++ Language Fundamentals

**Purpose:** Establish a complete foundation in the language before progressing into deeper object-oriented and systems topics.

1. C++ program structure and the compilation pipeline
   - Preprocessing, compilation, assembly, linking
   - Source files, header files, translation units
   - Declarations vs definitions
   - Linkage and the One Definition Rule (ODR)
2. Variables, constants, and literals
   - Initialization and assignment
   - Fundamental types and their guarantees
   - Integer and floating-point types
   - `signed`, `unsigned`, `short`, and `long`
   - `sizeof`, `alignof`, and type limits
3. Type system and conversions
   - Type deduction basics
   - Implicit conversions and explicit casts
   - Promotions and usual arithmetic conversions
   - Narrowing conversions
   - `static_cast`, `const_cast`, `reinterpret_cast`, and `dynamic_cast`
4. Operators and expressions
   - Arithmetic, relational, logical, bitwise, and assignment operators
   - Operator precedence and associativity
   - Short-circuit evaluation
   - Lvalues, xvalues, and prvalues (introductory treatment)
5. Control flow
   - `if`, `switch`, loops, `break`, and `continue`
   - Range-based `for`
6. Functions
   - Declaration, definition, and function signatures
   - Pass by value, pointer, and reference
   - Return values and return types
   - Overloading and default arguments
   - Inline functions
   - Recursion
7. Scope, storage duration, and lifetime
   - Local, global, and namespace scope
   - Automatic, static, thread, and dynamic storage duration
   - Lifetime vs scope
   - Static local variables
8. Pointers and references
   - Address and dereference operators
   - Null pointers and `nullptr`
   - Pointer arithmetic
   - Const pointers and pointers to const
   - References and reference rules
   - Arrays and pointer relationships
   - Common pointer errors
9. Arrays and strings
   - Built-in arrays and multidimensional arrays
   - Array decay
   - C-style strings
   - `std::string` and `std::string_view`
10. Qualifiers and declarations
    - `const`, `volatile`, `constexpr`, and `consteval` (C++20)
    - `static` and `extern`
    - `auto` and `decltype`
11. Enumerations, namespaces, and aliases
    - `enum` and `enum class`
    - Namespaces and namespace lookup
    - Type aliases and `using`
12. Preprocessor fundamentals
    - `#include`, macros, and conditional compilation
    - Macro hazards and alternatives

**Exit criteria:** Explain the compilation model, types and conversions, function behavior, pointer/reference semantics, scope, storage duration, and basic language rules; solve small code-reading and implementation exercises without relying on guesswork.

## Phase 1 — Classes and Object Model

**Status: Completed**

1. `class` vs `struct`
2. Objects, data members, and member functions
3. Access specifiers: `public`, `private`, and `protected`
4. Static and non-static data members
5. Static and non-static member functions
6. Encapsulation and class invariants
7. `this` pointer
8. `const` member functions and const objects
9. `mutable`
10. Ref-qualified member functions
11. Class size, alignment, and introductory object layout

**Exit criteria:** Explain class/object distinctions, member access, object representation basics, and const-correct member functions.

## Phase 2 — Constructors, Destructors, and Object Lifetime

**Status: In progress — constructors completed; destructors and lifetime pending**

1. Default, parameterized, and overloaded constructors
2. Constructor overload resolution
3. Member initializer lists
4. Initialization order and default member initializers
5. Delegating constructors
6. `explicit`, `=default`, and `=delete`
7. Direct, copy, and list initialization
8. `std::initializer_list` constructor behavior
9. Destructors and destructor invocation
10. Construction and destruction order
11. Object lifetime and lifetime boundaries
12. Temporary objects and temporary lifetime extension
13. Local, static, thread-local, and dynamically allocated object lifetimes
14. RAII and resource ownership
15. Exception safety during construction and destruction
16. Rule of Zero, Rule of Three, and introduction to Rule of Five

**Exit criteria:** Trace construction/destruction order, identify object lifetime boundaries, and design classes that manage resources safely.

## Phase 3 — Copy and Move Semantics

1. Copy constructor and copy assignment operator
2. Move constructor and move assignment operator
3. Lvalues, rvalues, and value categories in depth
4. `std::move` and `std::forward`
5. Copy elision and guaranteed copy elision
6. Return value optimization
7. Rule of Five and Rule of Zero
8. Self-assignment and self-move considerations
9. Shallow copy vs deep copy
10. Exception guarantees of copy/move operations
11. Move behavior of standard-library types
12. Perfect forwarding and forwarding references

## Phase 4 — Operator Overloading and User-Defined Conversions

1. Member vs non-member operators
2. Unary and binary operator overloads
3. Assignment and compound assignment
4. Comparison operators and C++20 three-way comparison (`<=>`)
5. Stream insertion and extraction
6. Conversion constructors and conversion operators
7. `explicit` conversion operators
8. Overload resolution and ambiguity
9. Designing operators with predictable semantics

## Phase 5 — Inheritance and Composition

1. Base and derived classes
2. Public, protected, and private inheritance
3. Constructor/destructor behavior in inheritance
4. Multiple inheritance
5. Virtual base classes and diamond inheritance
6. Name hiding and `using`
7. Object slicing
8. Composition vs inheritance
9. Interface design and substitutability

## Phase 6 — Polymorphism and Runtime Type Information

1. Virtual functions and overriding
2. Virtual destructors
3. Abstract classes and pure virtual functions
4. Vtables and vptrs (implementation model)
5. Dynamic dispatch
6. `override` and `final`
7. Covariant return types
8. RTTI, `typeid`, and `dynamic_cast`
9. Multiple-inheritance dispatch considerations
10. Polymorphism costs and design trade-offs

## Phase 7 — Templates and Generic Programming

1. Function and class templates
2. Template argument deduction
3. Specialization and partial specialization
4. Variadic templates
5. Fold expressions
6. SFINAE and `std::enable_if`
7. Type traits
8. Concepts and constraints (C++20)
9. `if constexpr`
10. Template instantiation and compilation model
11. Common diagnostics and compile-time costs
12. CRTP and policy-based design

## Phase 8 — STL and Standard Library Internals

1. Containers and their guarantees
2. `vector`, `deque`, `list`, and forward list
3. Ordered and unordered associative containers
4. Container complexity and invalidation rules
5. Iterators and iterator categories/concepts
6. Algorithms and ranges overview
7. Function objects, lambdas, and predicates
8. Allocators and allocator-aware containers
9. `string`, `string_view`, and small-string optimization (implementation-specific)
10. `optional`, `variant`, `any`, and `tuple`
11. `span` and `bitset`
12. Container implementation trade-offs

## Phase 9 — Modern C++11 to C++20

1. `auto`, `decltype`, and type deduction
2. Range-based loops
3. Lambdas and capture semantics
4. `nullptr`
5. Scoped enums
6. Smart pointers and modern ownership
7. Move semantics and perfect forwarding
8. `constexpr`, `consteval`, and `constinit`
9. Structured bindings
10. `if constexpr`
11. Fold expressions
12. `std::optional`, `std::variant`, and `std::any`
13. `std::string_view` and `std::span`
14. `std::filesystem`
15. `std::format` (library/compiler support awareness)
16. Concepts and ranges
17. Coroutines overview
18. Modules overview
19. Three-way comparison
20. Design principles for modern C++

## Phase 10 — Memory Management and Dynamic Allocation

**Explicit coverage of `new`, `delete`, allocation, object lifetime, and ownership.**

### A. Memory and storage fundamentals
1. Storage duration vs object lifetime
2. Automatic, static, thread, and dynamic storage duration
3. Stack/heap as common implementation terminology, not a complete language-level model
4. Alignment, padding, and object representation
5. Memory layout and process address-space overview
6. Allocation failure and `std::bad_alloc`

### B. Raw dynamic allocation
1. `new` expression and `delete` expression
2. `new[]` and `delete[]`
3. Dynamic allocation of scalar objects, arrays, and class objects
4. Initialization with `new`
5. Matching allocation and deallocation forms
6. Constructor/destructor behavior with `new` and `delete`
7. Allocation vs object construction
8. Deallocation vs object destruction
9. `operator new` and `operator delete`
10. Global and class-specific allocation functions
11. Sized and aligned allocation/deallocation
12. Placement `new` and explicit destruction
13. Why placement `new` does not allocate storage by itself
14. Correct handling of partially constructed arrays and exceptions

### C. Correctness and failure modes
1. Memory leaks
2. Dangling pointers and dangling references
3. Double delete
4. Use-after-free
5. Mismatched `new`/`delete` and `new[]`/`delete[]`
6. Uninitialized memory
7. Ownership and aliasing
8. Exception safety during resource acquisition
9. Detecting errors with sanitizers and debugging tools

### D. C allocation APIs and alternatives
1. `malloc`, `calloc`, `realloc`, and `free`
2. Differences between C allocation and C++ object construction
3. Why `free` must not be paired with `new`
4. Why `delete` must not be paired with `malloc`
5. When low-level allocation APIs may be appropriate

### E. Modern C++ ownership
1. RAII
2. `std::unique_ptr`
3. `std::shared_ptr`
4. `std::weak_ptr`
5. Custom deleters
6. Ownership transfer and shared ownership costs
7. Avoiding unnecessary raw owning pointers
8. `std::make_unique` and `std::make_shared`

### F. Advanced memory engineering
1. Allocator requirements and `std::allocator_traits`
2. Custom allocators
3. Memory pools and arenas
4. `std::pmr` and polymorphic memory resources
5. Object pools
6. Cache locality and allocation patterns
7. Fragmentation and allocation overhead
8. Embedded/system-level memory constraints

**Exit criteria:** Explain the complete lifecycle from obtaining storage through object construction, use, destruction, and storage release. Correctly use and diagnose raw allocation, and choose RAII/smart-pointer ownership where appropriate.

## Phase 11 — Exception Handling and Robustness

1. `try`, `catch`, and `throw`
2. Stack unwinding
3. Exception specifications and `noexcept`
4. Exception safety guarantees
5. RAII and exception-safe design
6. Exception behavior in constructors and destructors
7. Standard exception hierarchy
8. Error handling alternatives and API design
9. `std::expected` awareness (C++23; outside the C++20 core target)

## Phase 12 — C++ Multithreading and Concurrency

1. `std::thread` and thread lifecycle
2. Mutexes and lock guards
3. `unique_lock` and `shared_mutex`
4. Condition variables
5. Futures, promises, and async
6. Atomics and memory ordering
7. Data races and race conditions
8. Deadlocks and lock ordering
9. Happens-before and synchronization
10. `jthread`, stop tokens, and cooperative cancellation
11. Lock-free programming fundamentals
12. Thread-safe design and performance trade-offs

## Phase 13 — Advanced C++ Internals

1. Object model and object representation in depth
2. Undefined, unspecified, and implementation-defined behavior
3. Strict aliasing and effective type considerations
4. Alignment and low-level object construction
5. Type erasure
6. ABI, name mangling, and binary compatibility
7. C interoperability and `extern "C"`
8. Compiler optimizations and the as-if rule
9. Linkers, symbols, and shared libraries
10. Preprocessor and macro techniques/hazards
11. Standard-library implementation differences: libstdc++ vs libc++
12. C++20 modules in depth
13. Coroutines in depth: promise types, handles, suspension, and resumption
14. `constexpr` programming in depth
15. C++20 ranges internals: views, laziness, iterators, and sentinels

## Phase 14 — C++ Performance Engineering

1. Measuring before optimizing
2. Profiling and benchmarking
3. Cache locality and data-oriented design
4. Allocation and deallocation costs
5. Copy/move and temporary costs
6. Inlining and optimization
7. Branch prediction and data layout
8. False sharing
9. Contention and synchronization costs
10. Compile-time vs runtime trade-offs
11. Embedded and latency-sensitive optimization
12. Reading compiler output and assembly

## Phase 15 — Testing, Debugging, and Engineering Practices

1. Unit testing and test design
2. GoogleTest or equivalent frameworks
3. Assertions and invariants
4. GDB/LLDB debugging
5. AddressSanitizer, UndefinedBehaviorSanitizer, and ThreadSanitizer
6. Valgrind awareness
7. Static analysis and compiler warnings
8. CMake and build configuration
9. CI basics
10. Code review and maintainability
11. API and library design
12. Debugging production/system-level failures

## Additional specialist topics

These are depth extensions, not prerequisites for completing the main roadmap:

- C++ memory model and happens-before in greater depth
- Allocator propagation and container copy/move behavior
- ABI stability across compiler and standard-library versions
- Advanced coroutine design and lifetime hazards
- Advanced ranges composition and view lifetime
- Embedded-specific allocation-free and deterministic designs
- Compiler-specific behavior, with standard guarantees clearly separated

## Separate learning tracks

These are important for the target roles but are not C++ language phases:

- Data Structures and Algorithms
- Linux systems programming
- Operating systems and process/thread internals
- Networking
- System design
- Embedded architecture and hardware interfaces

## Current progress snapshot

| Area | Status |
|---|---|
| Phase 0 — Core C++ Language Fundamentals | Not yet formally assessed as a dedicated phase |
| Phase 1 — Classes and Object Model | Completed |
| Phase 2 — Constructors | Completed; destructors and object lifetime pending |
| Phase 3 onward | Not started |

Previously completed chapter notes:
- Chapter 1 — Class Fundamentals
- Chapter 2 — Object Memory and Layout
- Chapter 3 — Constructors

The next lesson in the existing sequence is **Chapter 4 — Destructors and Object Lifetime**. The addition of Phase 0 does not automatically invalidate completed work. Use a diagnostic assessment to identify any foundational gaps and fill them without unnecessarily restarting mastered material.

## Mastery scale

| Level | Meaning |
|---|---|
| 0 | Not studied |
| 1 | Recognize the concept; explanation is incomplete |
| 2 | Explain correctly and solve basic examples |
| 3 | Apply in unfamiliar code; explain trade-offs and common pitfalls |
| 4 | Deep mastery; reason about edge cases, implementation details, and interview-level scenarios |

## Definition of completion

A topic is not complete merely because notes have been read. Completion requires:
1. A clear explanation in the learner's own words.
2. Correct reasoning about code snippets and edge cases.
3. Practical implementation or debugging exercises.
4. An interview-style assessment.
5. Notes and mistakes updated in the repository.

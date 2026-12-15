# OOP in C++ Notes

Simple notes on Object-Oriented Programming in C++, each topic in its own file, with explanations, real-life examples and code that compiles.

![Four pillars of OOP](images/pillars.svg)

## Topics

| # | Topic | File |
|---|-------|------|
| 1 | What is OOP and why we use it | [01-introduction.md](01-introduction.md) |
| 2 | Class and Object | [02-class-and-object.md](02-class-and-object.md) |
| 3 | Access Modifiers | [03-access-modifiers.md](03-access-modifiers.md) |
| 4 | Encapsulation | [04-encapsulation.md](04-encapsulation.md) |
| 5 | Constructors, `this` and Destructors | [05-constructors-and-destructors.md](05-constructors-and-destructors.md) |
| 6 | Inheritance | [06-inheritance.md](06-inheritance.md) |
| 7 | Polymorphism | [07-polymorphism.md](07-polymorphism.md) |
| 8 | Abstraction | [08-abstraction.md](08-abstraction.md) |
| 9 | Static Keyword | [09-static-keyword.md](09-static-keyword.md) |
| 10 | Interview Questions | [10-interview-questions.md](10-interview-questions.md) |

## How to compile

```bash
g++ -std=c++17 file.cpp -o file
./file
```

Every example assumes these lines at the top:

```cpp
#include <iostream>
#include <string>
using namespace std;
```

# 2. Class and Object

- **Class:** a blueprint. It describes what every object will have.
- **Object:** a real thing made from the blueprint. It holds its own values.

**Real life:** one car design (class) is used to build a red car and a white car (objects).

![Class and objects](images/class-object.svg)

## Syntax

```cpp
class ClassName {
    // properties (attributes)
    // functions (methods / member functions)
};
```

## Example

```cpp
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
    string color;                                   // property
    void start() { cout << color << " car starts\n"; }  // method
};

int main() {
    Car c1, c2;          // two objects
    c1.color = "Red";
    c2.color = "White";
    c1.start();          // Red car starts
    c2.start();          // White car starts
}
```

## Key points

- One class can create any number of objects.
- Each object has its own copy of the data.
- Use the dot operator (`.`) to reach members: `c1.color`.
- Memory for data is allocated when an object is created.

## More details

### Defining a function outside the class

Use the scope resolution operator `::`.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Car {
public:
    string color;
    void start();             // declaration
};

void Car::start() {           // definition outside
    cout << color << " car starts\n";
}

int main() {
    Car c;
    c.color = "Blue";
    c.start();
}
```

### Objects on the stack and on the heap

```cpp
Car c1;                  // stack: destroyed automatically at the end of scope
c1.color = "Red";

Car* c2 = new Car;       // heap: you must delete it
c2->color = "Blue";      // use -> with a pointer
delete c2;
```

### class vs struct

The only difference in C++: members are **private by default in a class** and **public by default in a struct**.

### Real-life example: Amazon products

Each product has a name, price and description. Instead of separate variables for every product, create one `Product` class and make many objects: `p1`, `p2`, `p3`.

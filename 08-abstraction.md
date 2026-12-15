# 8. Abstraction (Pillar 2)

**Abstraction** means showing only the **important features** and hiding the inner details. The user knows **what** a function does, not **how**.

**Real life:** you press the brake and the car stops. You do not need to know how the braking system works.

![Abstraction](images/abstraction.svg)

## Data hiding vs abstraction

| Data hiding | Abstraction |
|-------------|-------------|
| Hides data using `private` | Hides implementation and shows only what is needed |
| A technique | A design idea |

## Abstract class

- Has at least one **pure virtual function**.
- **Cannot create objects** of it.
- Meant to be inherited. It defines an **interface** for derived classes.
- A derived class must implement the pure virtual functions, or it is abstract too.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() = 0;      // pure virtual function
    virtual ~Shape() {}
};

class Circle : public Shape {
public:
    void draw() override { cout << "Drawing a circle\n"; }
};

class Square : public Shape {
public:
    void draw() override { cout << "Drawing a square\n"; }
};

int main() {
    // Shape s;                   // Error: abstract class
    Circle c1;
    c1.draw();
}
```

## More details

### How to achieve abstraction in C++

1. **Access modifiers:** hide internals with `private`.
2. **Abstract classes:** declare a pure virtual interface.
3. **Header files:** users include the declaration and never see the implementation.

### Another example: payment

```cpp
#include <iostream>
using namespace std;

class Payment {
public:
    virtual void pay(double amount) = 0;
    virtual ~Payment() {}
};

class CardPayment : public Payment {
public:
    void pay(double amount) override {
        cout << "Paid " << amount << " by card\n";
    }
};

class CashPayment : public Payment {
public:
    void pay(double amount) override {
        cout << "Paid " << amount << " in cash\n";
    }
};

int main() {
    Payment* p = new CardPayment;
    p->pay(500);          // the caller does not care how it is paid
    delete p;
}
```

### Abstract class vs concrete class

| Abstract class | Concrete class |
|----------------|----------------|
| Has a pure virtual function | All functions are implemented |
| Cannot create objects | Can create objects |
| Used as a base | Used directly |

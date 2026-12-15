# 7. Polymorphism (Pillar 4)

*Poly* = many, *morph* = forms. **One name, different behaviour** depending on context.

**Real life:** one person is a teacher in class, a customer in a shop and a parent at home.

## Compile time vs run time

- **Compile time:** the compiler translates your code into machine language **before** the program runs.
- **Run time:** the program is **actually running**.

![Compile time vs run time polymorphism](images/polymorphism-overview.svg)

## 1. Compile-time polymorphism

The compiler decides which function to call.

### Function overloading
Same name, **different parameters**.

```cpp
#include <iostream>
using namespace std;

class Print {
public:
    void show(int x)  { cout << "int: " << x << endl; }
    void show(char c) { cout << "char: " << c << endl; }
};

int main() {
    Print p;
    p.show(101);   // int
    p.show('A');   // char
}
```

Constructor overloading is another example.

## 2. Run-time polymorphism

The function is chosen **while the program runs**, based on the actual object.

### Function overriding
Parent and child have the **same function** with different code.

```cpp
class Parent {
public:
    void show() { cout << "Parent class\n"; }
};

class Child : public Parent {
public:
    void show() { cout << "Child class\n"; }
};

int main() {
    Child c1;
    c1.show();   // Child class
}
```

### Virtual functions
A **virtual function** is expected to be redefined in the child class. Use it with a **base class pointer** to get true run-time behaviour.

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() { cout << "Some sound\n"; }
    virtual ~Animal() {}
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof\n"; }
};

class Cat : public Animal {
public:
    void speak() override { cout << "Meow\n"; }
};

int main() {
    Animal* animals[] = { new Dog, new Cat };
    for (Animal* a : animals) {
        a->speak();    // Woof, then Meow
        delete a;
    }
}
```

> Without `virtual`, the call through `Animal*` would always run `Animal::speak()`.

![Virtual function dispatch](images/virtual-dispatch.svg)

## Summary

| | Compile time | Run time |
|---|--------------|----------|
| Also called | Static | Dynamic |
| Example | Overloading | Overriding with `virtual` |
| Decided by | Compiler | Actual object at execution |

## More details

### Operator overloading

Operators such as `+` can be given new meaning for your own classes. This is also compile-time polymorphism.

```cpp
#include <iostream>
using namespace std;

class Complex {
    int re, im;
public:
    Complex(int r, int i) : re(r), im(i) {}
    Complex operator+(const Complex& o) {
        return Complex(re + o.re, im + o.im);
    }
    void print() { cout << re << "+" << im << "i\n"; }
};

int main() {
    Complex a(1, 2), b(3, 4);
    (a + b).print();      // 4+6i
}
```

### How virtual functions work

A class with virtual functions gets a hidden **virtual table (vtable)**, a list of function addresses. Each object stores a hidden pointer to its class's vtable. At run time `a->speak()` looks in that table and calls the right version.

### Rules and tips

- Use `override` in the child. The compiler then catches spelling or signature mistakes.
- The function signature must be **identical** to override.
- Make the base class destructor `virtual` if you delete through a base pointer.
- Without a pointer or reference to the base class, you do not get run-time behaviour.

### Overloading vs overriding

| | Overloading | Overriding |
|---|-------------|------------|
| Where | Same class | Parent and child |
| Signature | Different parameters | Same |
| `virtual` needed | No | Yes (for run-time behaviour) |
| Decided | Compile time | Run time |

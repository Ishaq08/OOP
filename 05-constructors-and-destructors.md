# 5. Constructors, `this` and Destructors

## Constructor

A **special function that runs automatically when an object is created**. It is used for initialisation.

![Life of an object](images/constructor-lifecycle.svg)

Rules:

- Same name as the class.
- No return type.
- Called automatically, once per object.
- Usually `public` (a private constructor cannot be called from `main`, except in special designs).
- If you write none, C++ creates a default one.

### Types

1. **Non-parameterized (default)**
2. **Parameterized**
3. **Copy**

```cpp
#include <iostream>
#include <string>
using namespace std;

class Teacher {
public:
    string name;
    string department;
    double salary;

    // non-parameterized
    Teacher() {
        cout << "Default constructor\n";
        department = "Computer Science";
    }

    // parameterized
    Teacher(string name, string department, double salary) {
        this->name = name;
        this->department = department;
        this->salary = salary;
    }

    void getInfo() {
        cout << name << ", " << department << ", " << salary << endl;
    }
};

int main() {
    Teacher t1;                                   // default
    Teacher t2("Ali", "Computer Science", 23000); // parameterized
    t2.getInfo();
}
```

### Constructor overloading

A class can have several constructors. The **arguments you pass decide** which one runs. This is **compile-time polymorphism**.

## The `this` pointer

`this` points to the **current object**. It separates a member from a parameter with the same name:

```cpp
this->name = name;   // member = parameter
```

## Copy constructor

Creates a new object as a **copy** of an existing one.

```cpp
Teacher t1("Ali", "Computer Science", 23000);
Teacher t2(t1);      // copy constructor
t2.getInfo();
```

The default copy constructor makes a **shallow copy** (copies values as they are). If a class holds a pointer to dynamic memory, both objects would point to the same memory, so you need a **deep copy** (copy the memory too).

![Shallow vs deep copy](images/shallow-vs-deep-copy.svg)

| Shallow copy | Deep copy |
|--------------|-----------|
| Copies pointer addresses | Copies the data the pointer points to |
| Objects share memory | Objects have separate memory |

## Destructor

Runs **automatically when an object is destroyed**. It is used to release memory or resources.

```cpp
class Teacher {
public:
    ~Teacher() {
        cout << "Object destroyed\n";
    }
};
```

- Name is `~ClassName`.
- No parameters, no return type.
- Only one per class.
- Order for inheritance: **parent constructor, then child constructor**. Destruction is the reverse.

## More details

### Initializer list

A cleaner and often more efficient way to set members.

```cpp
class Point {
    int x, y;
public:
    Point(int x, int y) : x(x), y(y) {}
};
```

### Order of constructors and destructors

```cpp
#include <iostream>
using namespace std;

class A {
public:
    A()  { cout << "A constructor\n"; }
    ~A() { cout << "A destructor\n"; }
};

class B : public A {
public:
    B()  { cout << "B constructor\n"; }
    ~B() { cout << "B destructor\n"; }
};

int main() {
    B b;
}
```

Output:

```
A constructor
B constructor
B destructor
A destructor
```

### Deep copy example

```cpp
#include <iostream>
using namespace std;

class Buffer {
    int* data;
    int size;
public:
    Buffer(int n) : size(n) { data = new int[n](); }

    Buffer(const Buffer& other) : size(other.size) {   // deep copy
        data = new int[size];
        for (int i = 0; i < size; i++) data[i] = other.data[i];
    }

    ~Buffer() { delete[] data; }

    void set(int i, int v) { data[i] = v; }
    int get(int i) { return data[i]; }
};

int main() {
    Buffer a(3);
    a.set(0, 10);
    Buffer b(a);          // copy constructor
    b.set(0, 99);
    cout << a.get(0) << " " << b.get(0);   // 10 99
}
```

If you wrote the default shallow copy here, changing `b` would also change `a`, and both destructors would `delete[]` the same memory (a bug).

> **Rule of three:** if a class needs a custom destructor, it usually also needs a custom copy constructor and copy assignment operator.

### Constructors summary

| Type | When it runs |
|------|--------------|
| Default | `Teacher t;` |
| Parameterized | `Teacher t("Ali", ...);` |
| Copy | `Teacher t2(t1);` |

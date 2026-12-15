# 3. Access Modifiers

They control **who can use** the data and functions of a class.

![Access modifiers table](images/access-modifiers.svg)

| Modifier | Accessible from |
|----------|-----------------|
| `private` | Inside the class only |
| `protected` | Inside the class and its derived (child) classes |
| `public` | Everywhere |

> In a C++ `class`, members are **private by default**. (In a `struct`, they are public by default.)

## Example

```cpp
#include <iostream>
using namespace std;

class Demo {
private:
    int a = 1;       // only inside Demo
protected:
    int b = 2;       // Demo and its children
public:
    int c = 3;       // everyone
};

int main() {
    Demo d;
    cout << d.c;     // OK
    // cout << d.a;  // Error: private
    // cout << d.b;  // Error: protected
}
```

## More details

### Using private data through a public function

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    int marks = 80;
public:
    int getMarks() { return marks; }
};

int main() {
    Student s;
    cout << s.getMarks();   // 80 (direct s.marks would be an error)
}
```

### Protected in action

A `protected` member is hidden from outside, but a child class can use it.

```cpp
#include <iostream>
using namespace std;

class Base {
protected:
    int id = 7;
};

class Derived : public Base {
public:
    void show() { cout << id; }   // allowed: protected
};

int main() {
    Derived d;
    d.show();      // 7
    // cout << d.id;   // Error from outside
}
```

### Which one should I choose?

- Make data `private` by default.
- Make functions `public` if outside code needs them.
- Use `protected` only when child classes really need access.

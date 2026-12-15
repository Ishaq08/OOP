# 9. Static Keyword

## Static variable inside a function

Created and initialised **once** for the lifetime of the program. It keeps its value between calls.

```cpp
#include <iostream>
using namespace std;

void fun() {
    static int x = 0;     // initialised only once
    cout << "x: " << x << endl;
    x++;
}

int main() {
    fun();   // x: 0
    fun();   // x: 1
    fun();   // x: 2
}
```

## Static member of a class

A static data member is **shared by all objects** of the class (one copy only).

![Static member shared by objects](images/static-member.svg)

```cpp
#include <iostream>
using namespace std;

class Student {
public:
    static int count;                 // shared
    Student() { count++; }
};

int Student::count = 0;               // define outside the class

int main() {
    Student s1, s2, s3;
    cout << Student::count << endl;   // 3
}
```

## More details

### Static member function

It belongs to the class, not to an object, so it can be called without creating one. It can use only static members.

```cpp
#include <iostream>
using namespace std;

class Counter {
    static int count;
public:
    Counter() { count++; }
    static int getCount() { return count; }
};

int Counter::count = 0;

int main() {
    Counter a, b;
    cout << Counter::getCount();   // 2
}
```

### Where static is useful

- Counting how many objects exist.
- Constants shared by all objects.
- Utility functions that need no object.

### Static vs normal member

| Normal member | Static member |
|---------------|---------------|
| One copy per object | One copy for the whole class |
| Needs an object | Can use `ClassName::member` |

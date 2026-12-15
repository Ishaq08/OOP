# 6. Inheritance (Pillar 3)

**Inheritance** means a new class (**child / derived**) takes the properties and functions of an existing class (**parent / base**). It gives **code reusability**.

**Real life:** every student is a person. A student has a name and age, plus a roll number.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {
public:
    string name;
    int age;
};

class Student : public Person {
public:
    int rollNo;

    void getInfo() {
        cout << "Name: " << name << endl;
        cout << "Age: " << age << endl;
        cout << "Roll no: " << rollNo << endl;
    }
};

int main() {
    Student s1;
    s1.name = "Khan";
    s1.age = 21;
    s1.rollNo = 123;
    s1.getInfo();
}
```

When a child object is created, the **parent constructor runs first**, then the child constructor.

## Modes of inheritance

Private members of the parent are **inherited but not directly accessible** in the child.

| Parent member | Public mode | Protected mode | Private mode |
|---------------|-------------|----------------|--------------|
| public | public | protected | private |
| protected | protected | protected | private |
| private | not accessible | not accessible | not accessible |

## Types of inheritance

![Types of inheritance](images/inheritance-types.svg)

### 1. Single
One parent, one child: `Person` to `Student`.

### 2. Multilevel
A chain: `Person` to `Student` to `GradStudent`.

```cpp
class Person { public: string name; };
class Student : public Person { public: int rollNo; };
class GradStudent : public Student { public: string researchArea; };

int main() {
    GradStudent g1;
    g1.name = "Ali";
    g1.researchArea = "AI";
}
```

### 3. Multiple
Two parents, one child.

```cpp
class A { };
class B { };
class C : public A, public B { };
```

### 4. Hierarchical
One parent, many children.

```cpp
class Person { public: string name; int age; };
class Student : public Person { public: int rollNo; };
class Teacher : public Person { public: string subject; };
```

### 5. Hybrid
A **combination of two or more** of the types above.

## More details

### Calling the parent constructor with arguments

```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {
public:
    string name;
    Person(string n) : name(n) {}
};

class Student : public Person {
public:
    int rollNo;
    Student(string n, int r) : Person(n), rollNo(r) {}
};

int main() {
    Student s("Khan", 123);
    cout << s.name << " " << s.rollNo;
}
```

### Access to inherited members

```cpp
class Base {
protected:
    int id = 7;      // child can use it
private:
    int secret = 1;  // inherited, but the child cannot access it directly
};
```

### Why use inheritance?

- Avoid writing the same code again.
- Model an **is-a** relationship (a Student *is a* Person).
- Prepare for polymorphism.

### The diamond problem

In hybrid or multiple inheritance, a class can inherit the same grandparent twice (A to B and C, then D from both). C++ solves this with **virtual inheritance**: `class B : virtual public A`.

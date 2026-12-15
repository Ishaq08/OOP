# 1. What is OOP and Why We Use It

## What is OOP?

**Object-Oriented Programming (OOP)** is a way of writing programs by dividing them into **objects**, like things in the real world. An object combines:

- **Properties (data):** what it knows, such as name and roll number.
- **Functions (behaviour):** what it does, such as study or give an exam.

**Real life:** a university has students, teachers and courses. In OOP, each one becomes an object.

## Why do we use OOP?

Small programs work fine without OOP. Large programs become hard to manage without it.

| Benefit | Meaning |
|---------|---------|
| Organised | Related data and functions stay together |
| Reusable | Write a class once, create many objects |
| Secure | Important data can be hidden |
| Easy to maintain | A change is made in one place |

### Without OOP

```cpp
string t1Name, t1Dept;
string t2Name, t2Dept;
string t3Name, t3Dept;   // new variables for every teacher
```

### With OOP

```cpp
class Teacher {
public:
    string name, dept;
};

Teacher t1, t2, t3;
```

## The 4 pillars

![Four pillars of OOP](images/pillars.svg)

1. Encapsulation
2. Abstraction
3. Inheritance
4. Polymorphism

## More details

### Procedural vs object-oriented

| Procedural (C style) | Object-oriented (C++) |
|----------------------|------------------------|
| Program is a list of functions | Program is a set of objects |
| Data and functions are separate | Data and functions are together |
| Data is usually open to every function | Data can be hidden |
| Hard to manage as the program grows | Easier to extend and reuse |
| Example: C | Example: C++, Java, Python |

### Why not just use OOP everywhere?

OOP is a tool, not a rule. Small scripts and simple calculations are often fine without classes. OOP pays off when a program has many related things (students, accounts, products) that share data and behaviour.

### Terms to remember

| Term | Meaning |
|------|---------|
| Class | Blueprint |
| Object | Instance of a class |
| Attribute / property | Data inside a class |
| Method / member function | Function inside a class |
| Instance | Another word for object |

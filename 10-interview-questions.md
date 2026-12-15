# 10. Interview Questions

**What is OOP?**
Writing programs around objects that combine data and functions.

**Class vs object?**
A class is a blueprint. An object is an instance created from it.

**What are the four pillars?**
Encapsulation, abstraction, inheritance, polymorphism.

**Encapsulation vs abstraction?**
Encapsulation wraps data and functions and restricts access. Abstraction hides implementation details and shows only what is needed.

**What is a constructor?**
A special function with the class name and no return type, called automatically when an object is created.

**Types of constructors?**
Default, parameterized, copy.

**Overloading vs overriding?**
Overloading: same name, different parameters, in one class, decided at compile time. Overriding: a child redefines a parent's virtual function, decided at run time.

**What is a virtual function?**
A function meant to be overridden. It enables run-time polymorphism through base pointers.

**Why a virtual destructor?**
So deleting a derived object through a base pointer also runs the derived destructor.

**What is an abstract class?**
A class with at least one pure virtual function. It cannot be instantiated.

**Shallow vs deep copy?**
Shallow copies pointer addresses, so objects share memory. Deep copies the pointed data, so each object has its own.

**What does `this` mean?**
A pointer to the current object.

**What does `static` do in a class?**
The member is shared by all objects.

**Can a constructor be virtual?**
No. A virtual function needs an existing object, and the constructor creates it. Destructors can and should be virtual in base classes.

**What is the diamond problem?**
A class inherits the same grandparent through two paths. Virtual inheritance solves it.

**What is the vtable?**
A hidden table of function addresses used to find the right virtual function at run time.

**What is `override` for?**
It asks the compiler to check that you really override a virtual function.

**Can we overload a function by return type only?**
No. Parameters must differ.

**Can an abstract class have a constructor?**
Yes. It runs when a derived object is created.

**What is the rule of three?**
If you define a destructor, copy constructor or copy assignment operator, you usually need all three.

**Stack vs heap objects?**
Stack objects are destroyed automatically. Heap objects (`new`) must be released with `delete`.

**Which members are not inherited?**
Constructors, destructors and assignment operators are not inherited. Private members are inherited but not accessible.

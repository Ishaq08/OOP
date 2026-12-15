# 4. Encapsulation (Pillar 1)

**Encapsulation** means wrapping data and the functions that use it **together in one class**, and controlling access to that data.

- `private` data cannot be changed directly from outside.
- `public` functions are the safe way to use that data.
- A function can **validate** a value before accepting it.
- This is also called **data hiding**.

**Real life:** you cannot type a new balance into your bank account. You use deposit or withdraw.

![Encapsulation](images/encapsulation.svg)

## Getter and setter

```cpp
#include <iostream>
#include <string>
using namespace std;

class Teacher {
private:
    double salary;               // hidden data
public:
    string name;
    string department;

    void setSalary(double s) {   // setter
        if (s > 0) salary = s;
    }
    double getSalary() {         // getter
        return salary;
    }
};

int main() {
    Teacher t1;
    t1.name = "Ali";
    t1.setSalary(2000);
    cout << t1.name << " earns " << t1.getSalary() << endl;
}
```

## Bank account example

```cpp
class Account {
private:
    double balance = 0;
public:
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
    double getBalance() { return balance; }
};
```

## More details

### Benefits

- **Security:** outside code cannot corrupt the data.
- **Validation:** setters can reject wrong values (for example a negative age).
- **Flexibility:** the inside of a class can change without breaking other code.
- **Easier debugging:** only the class's own functions can change its data.

### Read-only getter with `const`

A `const` function promises not to change the object.

```cpp
double getBalance() const { return balance; }
```

### Full example

```cpp
#include <iostream>
#include <string>
using namespace std;

class Account {
public:
    string name;
    string accountNumber;
private:
    double balance = 0;
    string password;
public:
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
    bool withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;                    // not enough money
    }
    double getBalance() const { return balance; }
};

int main() {
    Account a;
    a.deposit(1000);
    a.withdraw(300);
    cout << a.getBalance();              // 700
}
```

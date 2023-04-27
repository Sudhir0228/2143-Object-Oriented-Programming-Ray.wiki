Inheritance is one of the key features of Object-oriented programming in C++. It allows us to create a new class (derived class) from an existing class (base class). The derived class inherits the features from the base class and can have additional features of its own.
Some of the benefits of inheritance are:
* Code reuse: Inheritance allows code to be reused across multiple classes. By defining common functionality in a parent class,derived classes can inherit that functionality without having to implement it again.
* Polymorphism: Inheritance enables polymorphism, which allows objects of different classes to be treated as if they were of the same class. This can simplify code and make it more flexible.
* Hierarchical organization: Inheritance allows classes to be organized hierarchically based on their relationships to one another. This can make the code easier to understand and maintain.

### Example:

```c++
class Animal {
    // eat() function
    // sleep() function
};

class Dog : public Animal {
    // bark() function
};
```
In this example, class Dog inherits from class Animal.
Polymorphism simply means more than one form. That is, the same entity (function or operator) behaves differently in different scenarios. Polymorphism is the ability of different functions can be called using the same name. There are two main forms of polymorphism:

**Static Polymorphism**: Static Polymorphism is the case of where two functions have the same name but different parameters. This is usually done by overloading functions. Static Polymorphism is also known as Compile Time Polymorphism.

### Example:
```c++
class Calculator {
public:
    int add(int x, int y) {
        return x + y;
    }

    double add(double x, double y) {
        return x + y;
    }
};
```
Here, function add will behave differently according to the values passed to it.



**Dynamic Polymorphism**: Dynamic Polymorphism is this when functions are defined using the keyword virtual. Dynamic Polymorphism is also known as Runtime Polymorphism. This can be done by using virtual functions.

### Example:
```c++
class Shape {
public:
    virtual void draw() { 
        // default implementation
    }
};

class Circle : public Shape {
public:
    void draw() override {
        // implementation specific to Circle
    }
};
```
In this example, function draw is being overridden in derived class.

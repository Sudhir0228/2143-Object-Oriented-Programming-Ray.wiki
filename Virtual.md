Virtual is a keyword used to define a method in a base class that can be overridden by a derived class. When a method is declared as virtual in a base class, a derived class can provide its own implementation of that method, which will be called instead of the base class implementation when the method is called on an object of the derived class.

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
In this example, the Shape class has a virtual method draw() that can be overridden by derived classes. The Circle class is a derived class of Shape, and provides its own implementation of the draw() method.

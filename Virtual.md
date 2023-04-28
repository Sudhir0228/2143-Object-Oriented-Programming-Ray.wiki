Virtual is a keyword used to define a method in a base class that can be overridden by a derived class. When a method is declared as virtual in a base class, a derived class can provide its own implementation of that method, which will be called instead of the base class implementation when the method is called on an object of the derived class.
```c++
Copy code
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

Public, Private, and Protected are access modifiers that determine the visibility and accessibility of class members. 
* **Public**: Public members are accessible from anywhere, both inside and outside the class. This means that any function or object can access public members of a class. 
* **Private**: Private members are only accessible from within the class. This means that no function or object outside the class can access private members.
* **Protected**: Protected members are similar to private members, but they are also accessible from within derived classes. This means that derived classes can access protected members of their base class, but other functions or objects cannot. 

### Example:
```c++
class MyClass {
    public:
        int publicVar;
    private:
        int privateVar;
    protected:
        int protectedVar;
};
```
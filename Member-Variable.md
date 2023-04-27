Member variable is a variable that is associated with a class. It is a data member of the class that can be accessed by any member function of the class. Member variables are used to represent the state of the class and can have the same value for all instances of the class. They are usually declared as private or protected members of a class to ensure that they are accessed and modified only through the class's public interface, such as methods or properties.

### Example:
```c++
class MyClass {
  private:
    int memberVar;
  public:
    MyClass(int instanceVar) {
      memberVar = instanceVar;
    }
};
```
In this example, class MyClass has a member variable memberVar. 
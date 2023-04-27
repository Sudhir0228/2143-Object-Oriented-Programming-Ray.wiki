Encapsulation is the practice of bundling data and methods that operate on that data within a single unit, typically called a class. It helps in data hiding, abstraction and modularity.

### Example:
```c++
class Rectangle {
  private:
    int age;

  public:
    void setLength(int len) {
      if (len >= 0)
        length = len;
    }
};
```
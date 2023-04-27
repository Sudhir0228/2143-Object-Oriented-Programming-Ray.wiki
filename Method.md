A method is a programmed procedure that is defined as part of a class and is available to any object instantiated from that class. It is is associated with a class or an object. Methods are usually defined within the class definition, and they can be either public or private. 

### Example:
```c++
class Rectangle {
  private:
    int length;
    int width;

  public:
    Rectangle(int l, int w) {
      length = l;
      width = w;
    }

    int getArea() {
      return length * width;
    }
};
```
In this example, getArea() is a public method of class Rectangle.
A class is a template definition of the methods and variables in a particular kind of [object](https://github.com/Sudhir0228/2143-Object-Oriented-Programming-Ray/wiki/Object). The class is one of the defining ideas of object-oriented programming. Among the important ideas about classes are:

* A class can have subclasses that can inherit all or some of the characteristics of the class. In relation to each subclass, the class becomes the superclass.
* Subclasses can also define their own methods and variables that are not part of their superclass.
* The structure of a class and its subclasses is called the class hierarchy.

### Example:

``` c++
class Rectangle {
    private:
        int width, height;
    public:
        Rectangle(int w, int h) {
            width = w;
            height = h;
        }
};
```
In this example, Rectangle is a class with private members width and height. The class also has a constructor takes two arguments to initialize the width and height of the rectangle.
A constructor is a special method of a class or structure in object-oriented programming that initializes a newly created object of that type. Whenever an object is created, the constructor is called automatically. Constructors are typically called when an object is created, and they are responsible for setting the initial state or values of the object's instance variables.

### Example:
``` c++
class Die {
    int sides;

public:
    Die() : sides{6} {}
    Die(int sides) : sides{sides} {}
};
```
In this example, class Die has a constructor that sets the value of sides as the user passes. If the user doesn't pass any value for sides, the constructor sets the value of sides to six.




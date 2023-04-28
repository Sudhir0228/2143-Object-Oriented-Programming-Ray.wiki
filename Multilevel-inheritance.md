Multilevel inheritance is a type of inheritance in object-oriented programming where a derived class inherits from a base class, which in turn inherits from another base class. This means that the derived class has access to the properties and methods of both the immediate base class and the base class above it in the inheritance hierarchy.

### Example:

```c++
class Character {
public:
    //public methods
};

class Mage : public Character {
public:
    //public methods
};

class Sorcerer : public Mage {
public:
    //public methods
}

private:
    //private methods
};
```
In this example, class Sorcerer inherits from both Mage and Character class.


    Character
        |
        |
        |
       Mage
        |
        |
        |
    Sorcerer

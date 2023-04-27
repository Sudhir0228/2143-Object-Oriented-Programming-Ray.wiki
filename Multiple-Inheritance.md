In multiple inheritance an object or class can inherit features from more than one parent object or parent class. 

### Example:
```c++
class Character {
public:
     //public methods
};

class Weapon {
public:
     //public methods
};

class Fighter : public Character, public Weapon {
public:
    //public methods
};
```
In this example, class Fighter inherits from both class Weapon and class Character.

            Character      Weapon
               |             |
                \           /
                 \        /
                  \     /
                   \  /
                  Fighter
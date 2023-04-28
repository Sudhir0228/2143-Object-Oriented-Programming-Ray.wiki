hierarchical inheritance is a type of inheritance relationship where multiple subclasses inherit from the same superclass.

### Example:
```c++
class Weapon {
public:
   //public methods
};

class Sword : public Weapon {
public:
    //public methods
};

class Bow : public Weapon {
public:
    //public methods
};
```
In this example, class Weapon is inherited by both class Bow and class Sword.

          Weapon
            / \
           /   \
          /     \
        Sword   Bow


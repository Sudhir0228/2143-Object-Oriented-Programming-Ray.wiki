A friend function or a class is defined as a function or a class that can access private, protected and public members of another class which is declared as its friend. It is used to grant access to the private and protected members of a class to another class.

### Example:

```c++
class Rogue;

class Wizard{
private:
     int mana_;
public:
     friend Rogue;
};

class Rogue{
public:
     void StealMana(Wizard &wizard) {wizard.mana_ -= 10;}
};
```
Here class Wizard has class Rogue as its friend so it can access its private member mana_.

Composition is the design technique in object-oriented programming to implement has-a relationship between objects.  In other words, a composite object is made up of other objects that are its parts. It can be a convenient way for code reusual.

### Example: 

```c++
class Weapon {
public:
    virtual void attack() = 0;
};

class Sword : public Weapon {
public:
    void attack() override {
        // Perform sword attack
    }
};

class Character {
public:
    void set_weapon(Weapon* weapon) {
        weapon_ = weapon;
    }

    void attack() {
        weapon_->attack();
    }

private:
    Weapon* weapon_;
};
```
In this example, we have a Weapon class that is a separate class from Character, but each Character object has an associated Weapon object. So we composition as Weapon is an independent entity that is associated with Character.


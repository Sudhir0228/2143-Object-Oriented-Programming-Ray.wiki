A class variable is a variable that is defined within a class and is shared by all instances (objects) of that class. It is a variable that belongs to the class itself, not to any specific instance of the class.

### Example:

``` c++
class Dog {
    public:
        // class variable
        static string species;

        string name;
        int age;

        Dog(string n, int a) {
            name = n;
            age = a;
        }
};
```
In this example, class Dog has a class variable species which is declared as static.
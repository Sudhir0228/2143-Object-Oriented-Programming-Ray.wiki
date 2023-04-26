Abstraction is one of the key concepts in object-oriented programming (OOP). It refers to the process of hiding implementation details while exposing only the relevant information to the user. It allows the programmer to focus on the essential features of an object, rather than getting bogged down in the implementation details. It also helps in making the code more modular and reusable.

### Example:

```c++
class Point{
private:
 int x;
 int y;
public:
 Point();
 Point(int,int);
 Move(int,int);
 Jump(int,int);
};

```

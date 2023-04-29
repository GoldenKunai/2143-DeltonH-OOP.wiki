#### Object
**Defintion:** The things you think about first in designing a program and they are also the units of code that are eventually derived from the process
```
#include <iostream>

class Person {
private:
    std::string name;
    int age;
    
public:
    Person(std::string n, int a) : name(n), age(a) {}
    
    void sayHello() {
        std::cout << "Hello, my name is " << name << " and I am " << age << " years old." << std::endl;
    }
};

int main() {
    Person p("John", 30);
    p.sayHello(); // calls the sayHello() method of the Person object p
    
    return 0;
}

```
><img src="https://media.licdn.com/dms/image/C4D12AQHk1I-XJxqg4g/article-inline_image-shrink_1000_1488/0/1576765668721?e=1687996800&v=beta&t=hXOvXgaByM6b83CcxEZoPzYbyRNJnv136KXves4NQOA" width=250>


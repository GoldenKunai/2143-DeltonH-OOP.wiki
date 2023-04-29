#### Composition

> **Definition:** A class that references one or more objects of other classes in instance variables. 
> **Code Example:**
```
#include <iostream>
#include <string>

using namespace std;

class Engine {
public:
    Engine(string model) : m_Model(model) {}
    void start() { cout << "Starting engine " << m_Model << endl; } //<--- here
private:
    string m_Model;
};

class Car {
public:
    Car(string make, string model, Engine engine)
        : m_Make(make), m_Model(model), m_Engine(engine) {}
    void start() { m_Engine.start(); } <--here
private:
    string m_Make;
    string m_Model;
    Engine m_Engine;
};

int main() {
    Engine engine("V6");
    Car car("Toyota", "Camry", engine);
    car.start();
    return 0;
}

``` 
><img src="https://miro.medium.com/v2/resize:fit:828/format:webp/0*J_Dm57bKTppN51oZ.png" width=250>

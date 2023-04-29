#### Encapsulation

> **Definition:** A class that references one or more objects of other classes in instance variables. 

**Code Example:**
```
class Engine {
public:
    void start() { /* implementation */ }
    void stop() { /* implementation */ }
};

class Car {
private:
    Engine engine;
public:
    void start() { engine.start(); }
    void stop() { engine.stop(); }
};

```
>
><img src="https://www.simplilearn.com/ice9/free_resources_article_thumb/Encapsulation_in_Java.png" width=250>


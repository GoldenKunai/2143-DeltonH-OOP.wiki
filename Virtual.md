#### Virtual

> **Definition:** A function is a member function which is inside a base class and overridden by a derived class. 
> 
> **Code Example:**
```
class base {
    public:
        void fun_1() { cout << "base-1\n"; }
        virtual void fun_2() { cout << "base-2\n"; }
        virtual void fun_3() { cout << "base-3\n"; }
        virtual void fun_4() { cout << "base-4\n"; }
    };

```
><img src="https://www.sandordargo.com/assets/img/diamon-inheritance.png" width=250>


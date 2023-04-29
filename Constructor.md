#### Constructor

> **Definition:** It initializes a newly created object of that type. This could be a copy, default, or even a parameterized constructor. 
> **Code Example:**
```
//Default Constructor 
    Car(){
        make = "Chevorlet";
        model = "Colorado";
        year = "2017";
        price = "$36,000";
    } 
//Copy Constructor
    Car(const Car& other) {
        make = other.make;
        model = other.model;
        year = other.year;
        price = other.price;
    }

//Parameterized Constructor
 Car(string make, string model, int year, float price) {
        this->make = make;
        this->model = model;
        this->year = year;
        this->price = price;
    }
```
><img src="https://static.javatpoint.com/images/core/java-constructor.png" width=250>


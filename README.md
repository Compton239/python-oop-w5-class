## Overview

This Python script (`oop_assignment.py`) demonstrates Object-Oriented Programming (OOP) concepts in Python, including classes, constructors, methods, inheritance, encapsulation, and polymorphism. It consists of two main parts:

1. **Design Your Own Class: Superhero**  
   - Defines a `Superhero` class with attributes (name, power, health) and methods (attack, heal).  
   - Introduces inheritance with a `FlyingSuperhero` subclass that adds a `fly_speed` attribute, overrides the `attack` method, and adds a `fly` method.  
   - This showcases encapsulation (attributes stored within the class), inheritance, and basic polymorphism (method overriding).

2. **Polymorphism Challenge: Vehicles**  
   - Defines a base `Vehicle` class with a `move` method.  
   - Subclasses `Car` and `Plane` override the `move` method to provide specific implementations.  
   - Demonstrates polymorphism by treating different vehicle types uniformly in a loop, calling the appropriate `move` method based on the object's type.

The script includes demonstration functions (`demo_superhero` and `demo_polymorphism`) that create instances and execute methods, printing results to the console.

## Requirements

- Python 3.x (tested on Python 3.12.3, but compatible with most versions).  
- No external libraries are required; the script uses only built-in Python features.

## Usage

1. **Run the Script**:  
   Execute the script from the command line:  
   ```bash
   python oop_assignment.py
   ```  
   This will run the demonstrations for both parts and print the output to the console.

2. **Expected Output**:  
   - Part 1 will create and interact with `Superhero` and `FlyingSuperhero` instances, showing attacks, healing, and flying (for the subclass).  
   - Part 2 will demonstrate polymorphism by calling `move()` on a list of vehicles, outputting "Driving 🚗" and "Flying ✈️".

Example output snippet:  
```
Part 1: Design Your Own Class - Superhero
Created: Batman with power Gadgets and health 100
Batman attacks with Gadgets!
Batman heals by 10. Health now: 110
Created: Superman with power Laser Eyes, health 150, fly speed 500
Superman attacks from the air with Laser Eyes!
Superman heals by 20. Health now: 170
Superman flies at 500 speed!

Part 2: Polymorphism Challenge - Vehicles
Driving 🚗
Flying ✈️
```

## Code Structure

- **Superhero Class**: Basic class with constructor and methods.  
- **FlyingSuperhero Class**: Extends `Superhero`, overrides `attack()`, adds `fly()`.  
- **Vehicle Class**: Base class for polymorphism demo.  
- **Car and Plane Classes**: Subclasses overriding `move()`.  
- **demo_superhero()**: Function to showcase Part 1.  
- **demo_polymorphism()**: Function to showcase Part 2.  
- Main block: Runs both demos if the script is executed directly.

## Learning Objectives

- Understand how to define classes and use constructors (`__init__`).  
- Implement methods and access/modify attributes.  
- Use inheritance with `super()` to extend base classes.  
- Apply polymorphism through method overriding and uniform treatment of subclasses.

## Contributing

This is a simple educational script. Feel free to modify it for learning purposes, such as adding more subclasses or methods.

## License

This project is unlicensed and provided for educational use only.

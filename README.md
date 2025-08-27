# Week 5 – OOP Assignment  

This repository contains two projects demonstrating key **Object-Oriented Programming (OOP)** concepts in Python.  

---

## 1. Musical Instruments 🎶 (Encapsulation & Inheritance)  
- A base class `Instrument` is created with private attributes (`name`, `type`).  
- **Encapsulation** ensures attributes can only be accessed via methods (`play`, `get_info`).  
- **Inheritance** is shown with classes like `Guitar` and `Piano` extending `Instrument`, each overriding `play()` to behave differently.  

### Example  
```python
g = Guitar("Acoustic Guitar", "String")
g.play()   # Guitar strums 🎸
p = Piano("Grand Piano", "Keyboard")
p.play()   # Piano plays 🎹


## 2. – Polymorphism Assignment 🐍🚗✈️

This project demonstrates **Polymorphism** in Object-Oriented Programming (OOP).  
Multiple classes share the same method `move()`, but each implements it differently.

---

## Classes & Behaviors
- **Car** → `move()` prints *"Driving 🚗"*
- **Plane** → `move()` prints *"Flying ✈️"*
- **Boat** → `move()` prints *"Sailing ⛵"*
- **Dog** → `move()` prints *"Running 🐕"*
- **Snake** → `move()` prints *"Slithering 🐍"*

---

## Example Usage
```python
actors = [Car(), Plane(), Boat(), Dog(), Snake()]
for actor in actors:
    actor.move()

# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="1270" height="652" alt="Screenshot 2026-12-18 152614" src="https://github.com/user-attachments/assets/71c8e8e8-4ecd-409b-920a-52b867f44051" />
<img width="1263" height="282" alt="Screenshot 2026-12-18 152624" src="https://github.com/user-attachments/assets/f0c76f94-1450-46c1-a03a-856c846381eb" />


## Sample Output
<img width="1280" height="357" alt="Screenshot 2026-12-18 152632" src="https://github.com/user-attachments/assets/ec1e1128-6215-4723-bf84-dbc3f8f59fb5" />


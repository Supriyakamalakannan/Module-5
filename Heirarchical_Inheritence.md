# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** Details
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
<img width="882" height="647" alt="Screenshot 2026-12-18 152401" src="https://github.com/user-attachments/assets/aa798e34-e03c-478e-83d6-1988da934e49" />
<img width="885" height="625" alt="Screenshot 2026-12-18 152409" src="https://github.com/user-attachments/assets/e45e312d-a9cb-42a4-8e40-f843880eee32" />

# Sample Output
<img width="1268" height="365" alt="Screenshot 2026-12-18 152030" src="https://github.com/user-attachments/assets/db342346-265b-4946-8bed-f43e69ad90da" />


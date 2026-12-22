# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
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
```
class Details:
    def __init__(self, name, age):
        self.name, self.age = name, age

    def getName(self): return self.name
    def getAge(self): return self.age

class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id, self.department = employee_id, department

    def getEmployeeDetails(self):
        print(f"\nEmployee: {self.getName()}, Age: {self.getAge()}, ID: {self.employee_id}, Dept: {self.department}")

class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id, self.disease = patient_id, disease

    def getPatientDetails(self):
        print(f"Patient: {self.getName()}, Age: {self.getAge()}, ID: {self.patient_id}, Disease: {self.disease}")

# Input & Output
emp = Employee(input("Emp Name: "), int(input("Emp Age: ")), input("Emp ID: "), input("Dept: "))
pat = Patient(input("\nPat Name: "), int(input("Pat Age: ")), input("Pat ID: "), input("Disease: "))

emp.getEmployeeDetails()
pat.getPatientDetails()
```
## Sample Output
##### Employee Name: Rahul
##### Employee Age: 30
##### Employee ID: E101
##### Dept: IT

##### Patient Name: Anita
##### Patient Age: 45
##### Patient ID: P202
##### Disease: Fever

##### Employee: Rahul, Age: 30, ID: E101, Dept: IT
##### Patient: Anita, Age: 45, ID: P202, Disease: Fever
## Result 
Thus, Hierarchical Inheritance in Python using Details, Employee, and Patient classes was successfully implemented and verified.

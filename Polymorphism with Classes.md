# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program

<img width="569" height="598" alt="Screenshot 2026-12-10 113428" src="https://github.com/user-attachments/assets/eb6abc4c-8885-4de6-a3a1-1d9661146a72" />


## Output

<img width="273" height="147" alt="Screenshot 2026-12-10 113433" src="https://github.com/user-attachments/assets/7d294d84-bef4-475e-8b22-8f1bc10d9b13" />

## Result
Thus, the Python program to demonstrate polymorphism using the Beans and Mango classes and a generic function was written and executed successfully, and the output was verified.

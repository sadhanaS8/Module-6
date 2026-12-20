# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program

```
class Rectangle:
    def __init__(self):
        self.__length = 5
        self.__breadth = 3
        print(self.__length)
        print(self.__breadth)

```
## Output
<img width="1540" height="863" alt="class_output_with_call" src="https://github.com/user-attachments/assets/26e82a11-f78f-4d69-8c53-cbfee8e0c2ce" />


## Result
Thus, the Python program to implement encapsulation using private member variables in the Rectangle class was written and executed successfully, and the output was verified.

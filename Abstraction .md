# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program

```
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    length = 5
    breadth = 3

    def calculate_area(self):
        print("Rectangle:", self.length * self.breadth)


class Circle(Shape):
    radius = 7

    def calculate_area(self):
        print("Circle:", 3.14 * self.radius * self.radius)


Rectangle().calculate_area()
Circle().calculate_area()
```

## Output

<img width="1540" height="1506" alt="abstract_output_proper" src="https://github.com/user-attachments/assets/afa88e59-93dc-40b8-8516-9d55a6e1951b" />


## Result
Thus, the Python program to create an abstract class Shape and implement calculate_area in the Rectangle and Circle subclasses was written and executed successfully, and the output was verified.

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

def init(self, length, width):

self.__length = length # Private variable

self.__width = width # Private variable

def print_values(self):

print(self.__length)

print(self.__width)

rect = Rectangle(5, 3)

rect.print_values()
```
## Output
<img width="1172" height="274" alt="image" src="https://github.com/user-attachments/assets/c3ad0926-f2ac-4f80-ae19-c1650e725a17" />

## Result
Thus, the program is executed successfully

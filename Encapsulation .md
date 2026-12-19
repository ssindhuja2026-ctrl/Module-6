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
class Rectangle:
    def __init__(self):
        self.__length = int(input("Enter length: "))
        self.__breadth = int(input("Enter breadth: "))

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

r = Rectangle()
r.display()
## Output
<img width="537" height="167" alt="image" src="https://github.com/user-attachments/assets/668cf538-755a-403a-8813-4811306a73a4" />

## Result
Thus,**Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

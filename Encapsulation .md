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
   
    def __init__(self, length=10, breadth=5):
    
        self.__length = length
        
        self.__breadth = breadth
        
        print("Length:", self.__length)
        
        print("Breadth:", self.__breadth)

# Instantiate the object

rect = Rectangle()
## Output
Length: 10

Breadth: 5
## Result
Thus, the Python program implementing encapsulation by defining a Rectangle class with private member variables __length and __breadth, initializing them in the constructor, and printing their values from within the class was written and executed successfully.

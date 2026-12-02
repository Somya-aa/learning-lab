# Chapter 14: Object-Oriented Programming (OOP) in Python

## 1. What is Object-Oriented Programming?

Object-Oriented Programming (OOP) is a programming paradigm that organizes code around objects rather than functions and procedures. Objects contain both data (attributes) and behavior (methods).

### Key Concepts of OOP

| Concept | Description |
|---|---|
| Class | A blueprint for creating objects |
| Object | An instance of a class |
| Encapsulation | Bundling data and methods; restricting direct access |
| Inheritance | Creating a new class from an existing class |
| Polymorphism | Using the same interface for different data types |
| Abstraction | Hiding implementation details and showing only essential features |

## 2. Classes and Objects

### Defining a Class

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display(self):
        print(f"Name: {self.name}, Age: {self.age}")
```

### Creating Objects

```python
student1 = Student("Somya", 20)
student2 = Student("Amit", 22)

student1.display()
student2.display()
```

**Output:**
```text
Name: Somya, Age: 20
Name: Amit, Age: 22
```

## 3. The `__init__` Method (Constructor)

The `__init__` method is a special method called automatically when an object is created. It is used to initialize the object's attributes.

```python
class Car:
    def __init__(self, brand, model, year):
        self.brand = brand
        self.model = model
        self.year = year

    def info(self):
        print(f"{self.year} {self.brand} {self.model}")

car = Car("Toyota", "Corolla", 2023)
car.info()
```

**Output:**
```text
2023 Toyota Corolla
```

## 4. The `self` Parameter

`self` refers to the current instance of the class. It is used to access attributes and methods within the class.

`self` must be the first parameter of instance methods, but it is not passed explicitly when calling the method.

## 5. Instance, Class, and Static Methods

### Instance Methods

Operate on instance data and take `self` as the first parameter.

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

c = Circle(5)
print(c.area())
```

**Output:**
```text
78.53975
```

### Class Methods

Operate on class-level data and take `cls` as the first parameter. They are defined using the `@classmethod` decorator.

```python
class Student:
    count = 0

    def __init__(self, name):
        self.name = name
        Student.count += 1

    @classmethod
    def get_count(cls):
        return cls.count

s1 = Student("Somya")
s2 = Student("Amit")
print(Student.get_count())
```

**Output:**
```text
2
```

### Static Methods

Do not operate on instance or class data. They are defined using the `@staticmethod` decorator.

```python
class MathUtils:
    @staticmethod
    def add(a, b):
        return a + b

print(MathUtils.add(10, 20))
```

**Output:**
```text
30
```

## 6. Encapsulation

Encapsulation restricts direct access to some components of an object. In Python, this is achieved using naming conventions.

| Convention | Access Level |
|---|---|
| `name` | Public — accessible everywhere |
| `_name` | Protected — intended for internal use |
| `__name` | Private — name-mangled to restrict access |

### Example

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance  # Private attribute

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance

account = BankAccount("Somya", 1000)
account.deposit(500)
print(account.get_balance())
# print(account.__balance)  # AttributeError
```

**Output:**
```text
1500
```

## 7. Inheritance

Inheritance allows a class (child) to inherit attributes and methods from another class (parent).

### Single Inheritance

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print(f"{self.name} makes a sound")

class Dog(Animal):
    def speak(self):
        print(f"{self.name} barks")

dog = Dog("Buddy")
dog.speak()
```

**Output:**
```text
Buddy barks
```

### Multiple Inheritance

A class can inherit from multiple parent classes.

```python
class Father:
    def skills(self):
        print("Gardening, Programming")

class Mother:
    def skills(self):
        print("Cooking, Art")

class Child(Father, Mother):
    def own_skills(self):
        print("Sports")

child = Child()
child.skills()  # Method Resolution Order: Father first
child.own_skills()
```

**Output:**
```text
Gardening, Programming
Sports
```

### Multilevel Inheritance

```python
class Grandparent:
    def family(self):
        print("Grandparent family")

class Parent(Grandparent):
    def family(self):
        print("Parent family")

class Child(Parent):
    pass

child = Child()
child.family()
```

**Output:**
```text
Parent family
```

### The `super()` Function

`super()` is used to call methods from the parent class.

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)
        self.breed = breed

    def info(self):
        print(f"{self.name} is a {self.breed}")

dog = Dog("Buddy", "Labrador")
dog.info()
```

**Output:**
```text
Buddy is a Labrador
```

## 8. Polymorphism

Polymorphism allows objects of different classes to be used through the same interface.

### Method Overriding

```python
class Shape:
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return 3.14159 * self.radius ** 2

shapes = [Rectangle(5, 10), Circle(7)]

for shape in shapes:
    print(f"Area: {shape.area()}")
```

**Output:**
```text
Area: 50
Area: 153.93791
```

### Duck Typing

Python uses duck typing: if an object implements the required methods, it can be used regardless of its class.

```python
class Cat:
    def speak(self):
        return "Meow"

class Dog:
    def speak(self):
        return "Woof"

def animal_sound(animal):
    print(animal.speak())

animal_sound(Cat())
animal_sound(Dog())
```

**Output:**
```text
Meow
Woof
```

## 9. Abstraction

Abstraction hides implementation details and shows only essential features. In Python, abstract classes are created using the `abc` module.

```python
from abc import ABC, abstractmethod

class Vehicle(ABC):
    @abstractmethod
    def start(self):
        pass

    @abstractmethod
    def stop(self):
        pass

class Car(Vehicle):
    def start(self):
        print("Car started")

    def stop(self):
        print("Car stopped")

car = Car()
car.start()
car.stop()

# vehicle = Vehicle()  # TypeError: Can't instantiate abstract class
```

**Output:**
```text
Car started
Car stopped
```

## 10. Magic (Dunder) Methods

Magic methods (or dunder methods) start and end with double underscores. They enable operator overloading and customization of object behavior.

| Method | Description |
|---|---|
| `__init__` | Constructor |
| `__str__` | String representation (for `print()`) |
| `__repr__` | Official string representation |
| `__len__` | Defines behavior for `len()` |
| `__add__` | Defines behavior for `+` |
| `__eq__` | Defines behavior for `==` |
| `__lt__` | Defines behavior for `<` |
| `__getitem__` | Defines behavior for indexing |

### Example

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Point({self.x}, {self.y})"

    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

p1 = Point(1, 2)
p2 = Point(3, 4)
p3 = p1 + p2

print(p3)
print(p1 == p2)
```

**Output:**
```text
Point(4, 6)
False
```

## 11. Property Decorators

The `@property` decorator allows methods to be accessed like attributes, providing getter, setter, and deleter functionality.

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32

temp = Temperature(25)
print(f"{temp.celsius} C = {temp.fahrenheit} F")

temp.celsius = 100
print(f"{temp.celsius} C = {temp.fahrenheit} F")
```

**Output:**
```text
25 C = 77.0 F
100 C = 212.0 F
```

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting `self` in method definitions | Instance methods require `self` as the first parameter |
| Forgetting to call `super().__init__()` | Parent class attributes are not initialized |
| Confusing class and instance attributes | Class attributes are shared; instance attributes are unique |
| Using mutable class attributes | Mutable objects like lists are shared across instances |
| Not understanding MRO | Use `ClassName.mro()` to see the method resolution order |

## 13. What I Learned

After completing this chapter, I understand:

- What OOP is and its key concepts.
- How to create classes and objects.
- Constructors and the `self` parameter.
- Instance, class, and static methods.
- Encapsulation and access modifiers.
- Inheritance (single, multiple, multilevel).
- Polymorphism and duck typing.
- Abstraction using abstract classes.
- Magic methods and operator overloading.
- Property decorators.

## Summary

Object-Oriented Programming is a powerful paradigm that helps organize code into logical, reusable structures. Mastering OOP concepts — classes, objects, inheritance, encapsulation, polymorphism, and abstraction — is essential for building scalable and maintainable Python applications.

---

### Navigation

⬅️ Previous: [Exception Handling](13-Exception-Handling.md)

➡️ Next: [Python Best Practices](15-Python-Best-Practices.md)

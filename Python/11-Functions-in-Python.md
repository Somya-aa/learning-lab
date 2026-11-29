# Chapter 11: Functions in Python

## 1. What is a Function?

A function is a reusable block of code that performs a specific task. Functions help in organizing code, reducing repetition, and improving readability.

Python provides two types of functions:

- **Built-in Functions:** Provided by Python (e.g., `print()`, `len()`, `type()`).
- **User-defined Functions:** Created by the programmer.

## 2. Defining a Function

A function is defined using the `def` keyword followed by the function name, parentheses, and a colon.

### Syntax

```python
def function_name(parameters):
    """Docstring (optional)"""
    # Function body
    return value  # Optional
```

### Example

```python
def greet():
    print("Hello, Welcome to Python!")

greet()
```

**Output:**
```text
Hello, Welcome to Python!
```

## 3. Function Parameters and Arguments

Parameters are variables listed in the function definition. Arguments are the values passed to the function when it is called.

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Somya")
greet("Amit")
```

**Output:**
```text
Hello, Somya!
Hello, Amit!
```

### Multiple Parameters

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

**Output:**
```text
30
```

## 4. Types of Arguments

### A. Positional Arguments

Arguments are matched to parameters based on their position.

```python
def student_info(name, age):
    print(f"Name: {name}, Age: {age}")

student_info("Somya", 20)
```

**Output:**
```text
Name: Somya, Age: 20
```

### B. Keyword Arguments

Arguments are passed by explicitly naming the parameter.

```python
def student_info(name, age):
    print(f"Name: {name}, Age: {age}")

student_info(age=20, name="Somya")
```

**Output:**
```text
Name: Somya, Age: 20
```

### C. Default Arguments

Parameters can have default values that are used when no argument is provided.

```python
def greet(name="Guest"):
    print(f"Hello, {name}!")

greet()
greet("Somya")
```

**Output:**
```text
Hello, Guest!
Hello, Somya!
```

### D. Variable-Length Arguments

#### `*args` (Non-keyword Variable Arguments)

Allows a function to accept any number of positional arguments.

```python
def total(*numbers):
    return sum(numbers)

print(total(10, 20, 30))
print(total(5, 15))
```

**Output:**
```text
60
20
```

#### `**kwargs` (Keyword Variable Arguments)

Allows a function to accept any number of keyword arguments.

```python
def display_info(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

display_info(name="Somya", age=20, course="CSE")
```

**Output:**
```text
name: Somya
age: 20
course: CSE
```

## 5. Return Statement

The `return` statement sends a value back from the function to the caller.

```python
def square(n):
    return n ** 2

result = square(5)
print(result)
```

**Output:**
```text
25
```

### Returning Multiple Values

```python
def calculate(a, b):
    return a + b, a - b, a * b

addition, subtraction, multiplication = calculate(10, 5)

print(f"Addition: {addition}")
print(f"Subtraction: {subtraction}")
print(f"Multiplication: {multiplication}")
```

**Output:**
```text
Addition: 15
Subtraction: 5
Multiplication: 50
```

## 6. Scope of Variables

### Local Variables

Variables defined inside a function are local and cannot be accessed outside.

```python
def my_function():
    x = 10
    print(x)

my_function()
# print(x)  # This would cause a NameError
```

**Output:**
```text
10
```

### Global Variables

Variables defined outside any function are global and can be accessed anywhere.

```python
x = 100

def my_function():
    print(x)

my_function()
```

**Output:**
```text
100
```

### The `global` Keyword

To modify a global variable inside a function, use the `global` keyword.

```python
count = 0

def increment():
    global count
    count += 1

increment()
increment()
print(count)
```

**Output:**
```text
2
```

## 7. Lambda Functions

A lambda function is a small anonymous function defined using the `lambda` keyword.

### Syntax

```python
lambda parameters: expression
```

### Examples

```python
square = lambda x: x ** 2

print(square(5))
```

**Output:**
```text
25
```

```python
add = lambda a, b: a + b

print(add(10, 20))
```

**Output:**
```text
30
```

### Lambda with `map()`, `filter()`, and `sorted()`

```python
numbers = [1, 2, 3, 4, 5]

# Using map
squares = list(map(lambda x: x ** 2, numbers))
print(squares)

# Using filter
even = list(filter(lambda x: x % 2 == 0, numbers))
print(even)

# Using sorted
names = ["Somya", "Amit", "Ravi", "Neha"]
sorted_names = sorted(names, key=lambda x: len(x))
print(sorted_names)
```

**Output:**
```text
[1, 4, 9, 16, 25]
[2, 4]
['Ravi', 'Neha', 'Amit', 'Somya']
```

## 8. Recursive Functions

A recursive function is a function that calls itself to solve a smaller instance of the same problem.

### Example: Factorial

```python
def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

**Output:**
```text
120
```

### Example: Fibonacci Sequence

```python
def fibonacci(n):
    if n <= 0:
        return 0
    elif n == 1:
        return 1
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(8):
    print(fibonacci(i), end=" ")
```

**Output:**
```text
0 1 1 2 3 5 8 13
```

**Note:** Recursive functions must have a base case to prevent infinite recursion.

## 9. Docstrings

A docstring is a string placed at the beginning of a function to describe what it does.

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b

print(add.__doc__)
```

**Output:**
```text
Return the sum of two numbers.
```

## 10. Higher-Order Functions

A higher-order function is a function that takes another function as an argument or returns a function.

```python
def apply(func, value):
    return func(value)

result = apply(lambda x: x ** 2, 5)
print(result)
```

**Output:**
```text
25
```

## 11. Common Built-in Functions

| Function | Description |
|---|---|
| `print()` | Displays output |
| `len()` | Returns the length of an object |
| `type()` | Returns the type of an object |
| `input()` | Reads input from the user |
| `range()` | Generates a sequence of numbers |
| `int()`, `float()`, `str()` | Type conversion functions |
| `abs()` | Returns the absolute value |
| `max()`, `min()` | Returns the maximum or minimum value |
| `sum()` | Returns the sum of an iterable |
| `sorted()` | Returns a sorted list |
| `enumerate()` | Returns index and value pairs |
| `zip()` | Combines iterables into tuples |
| `map()` | Applies a function to each item |
| `filter()` | Filters items based on a condition |

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting parentheses when calling | `greet` refers to the function object, not the call |
| Using mutable default arguments | Default mutable objects (like lists) are shared across calls |
| Forgetting the `return` statement | The function returns `None` by default |
| Infinite recursion | Missing or incorrect base case |
| Modifying a global variable without `global` | Creates a new local variable instead |

## 13. What I Learned

After completing this chapter, I understand:

- How to define and call functions.
- Different types of arguments (positional, keyword, default, variable-length).
- How the `return` statement works.
- Local vs global scope.
- Lambda functions and their uses.
- Recursive functions and base cases.
- Higher-order functions.
- Docstrings and built-in functions.

## Summary

Functions are essential for writing clean, organized, and reusable Python code. They allow you to break complex problems into smaller, manageable parts and promote the DRY (Don't Repeat Yourself) principle.

---

### Navigation

⬅️ Previous: [Dictionaries in Python](10-Dictionaries-in-Python.md)

➡️ Next: [File Handling](12-File-Handling.md)

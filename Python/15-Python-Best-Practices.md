# Chapter 15: Python Best Practices

## 1. Why Best Practices Matter

Following best practices helps you write code that is clean, readable, maintainable, and efficient. Good coding habits make collaboration easier and reduce bugs and technical debt.

## 2. Code Style and PEP 8

PEP 8 is the official Python style guide. Following PEP 8 ensures consistency across Python projects.

### Key PEP 8 Guidelines

| Guideline | Recommendation |
|---|---|
| Indentation | Use 4 spaces per level |
| Line Length | Maximum 79 characters |
| Blank Lines | 2 blank lines before top-level definitions; 1 before methods |
| Imports | One import per line; group standard, third-party, and local imports |
| Naming | `snake_case` for functions and variables; `PascalCase` for classes |
| Spaces | No spaces inside brackets; spaces around operators |

### Good Example

```python
import os
import sys

from datetime import datetime


class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display_info(self):
        print(f"Name: {self.name}, Age: {self.age}")


def calculate_average(numbers):
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)
```

### Bad Example

```python
import os, sys
from datetime import datetime
class student:
  def __init__(self,name,age):
    self.name=name
    self.age=age
  def DisplayInfo(self):
    print(f"Name: {self.name}, Age: {self.age}")
def CalculateAverage(numbers):
  if not numbers: return 0
  return sum(numbers)/len(numbers)
```

## 3. Meaningful Naming

Use descriptive names that explain the purpose of variables, functions, and classes.

| Bad | Good |
|---|---|
| `x` | `student_count` |
| `fn` | `calculate_total` |
| `d` | `date_of_birth` |
| `lst` | `student_names` |
| `Cls` | `DatabaseConnection` |

## 4. Writing Clean Functions

### Keep Functions Small

Each function should do one thing and do it well.

```python
# Good: Single responsibility
def calculate_area(radius):
    return 3.14159 * radius ** 2

def display_area(radius):
    area = calculate_area(radius)
    print(f"Area: {area}")
```

### Use Docstrings

Document what a function does, its parameters, and return values.

```python
def calculate_bmi(weight, height):
    """
    Calculate Body Mass Index.

    Args:
        weight: Weight in kilograms.
        height: Height in meters.

    Returns:
        BMI as a float.
    """
    return weight / (height ** 2)
```

### Avoid Global Variables

Minimize the use of global variables. Pass data through function parameters instead.

## 5. Use List Comprehensions Wisely

List comprehensions are concise but should remain readable.

```python
# Good: Clear and readable
even_numbers = [x for x in range(20) if x % 2 == 0]

# Bad: Too complex
result = [x ** 2 for x in range(100) if x % 2 == 0 if x % 3 == 0 if x > 10]

# Better: Use a regular loop for complex logic
result = []
for x in range(100):
    if x % 2 == 0 and x % 3 == 0 and x > 10:
        result.append(x ** 2)
```

## 6. Exception Handling Best Practices

### Catch Specific Exceptions

```python
# Good
try:
    value = int(user_input)
except ValueError:
    print("Please enter a valid number")

# Bad
try:
    value = int(user_input)
except:
    print("Something went wrong")
```

### Use Context Managers for Resources

```python
# Good
with open("data.txt", "r") as file:
    content = file.read()

# Bad
file = open("data.txt", "r")
content = file.read()
file.close()
```

## 7. Use Type Hints

Type hints improve code readability and help tools catch errors.

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"

def calculate_average(numbers: list[float]) -> float:
    if not numbers:
        return 0.0
    return sum(numbers) / len(numbers)
```

## 8. Virtual Environments

Always use virtual environments to isolate project dependencies.

```bash
# Create a virtual environment
python -m venv myenv

# Activate (Windows)
myenv\Scripts\activate

# Activate (Linux/Mac)
source myenv/bin/activate

# Install dependencies
pip install requests

# Save dependencies
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt
```

## 9. Project Structure

Organize your project with a clear folder structure.

```text
my_project/
├── src/
│   ├── __init__.py
│   ├── main.py
│   └── utils.py
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── docs/
├── requirements.txt
├── README.md
└── .gitignore
```

## 10. Writing Tests

Write tests to verify that your code works correctly.

### Using `unittest`

```python
import unittest

def add(a, b):
    return a + b

class TestAdd(unittest.TestCase):
    def test_positive_numbers(self):
        self.assertEqual(add(2, 3), 5)

    def test_negative_numbers(self):
        self.assertEqual(add(-1, -1), -2)

    def test_zero(self):
        self.assertEqual(add(0, 0), 0)

if __name__ == "__main__":
    unittest.main()
```

### Using `pytest`

```python
def add(a, b):
    return a + b

def test_add():
    assert add(2, 3) == 5
    assert add(-1, -1) == -2
    assert add(0, 0) == 0
```

## 11. Logging

Use the `logging` module instead of `print()` for production code.

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def divide(a, b):
    if b == 0:
        logger.error("Division by zero attempted")
        return None
    result = a / b
    logger.info(f"Division result: {result}")
    return result

divide(10, 2)
divide(10, 0)
```

## 12. Version Control with Git

Use Git for tracking changes and collaborating.

### Essential Git Commands

| Command | Description |
|---|---|
| `git init` | Initialize a repository |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit changes |
| `git branch branch_name` | Create a branch |
| `git checkout branch_name` | Switch to a branch |
| `git merge branch_name` | Merge a branch |
| `git push` | Push changes to remote |
| `git pull` | Pull changes from remote |

### Writing Good Commit Messages

```text
# Good
git commit -m "Add user authentication feature"
git commit -m "Fix null pointer exception in login module"

# Bad
git commit -m "fix"
git commit -m "update"
git commit -m "changes"
```

## 13. Security Best Practices

| Practice | Description |
|---|---|
| Never hardcode secrets | Use environment variables or secret managers |
| Validate user input | Prevent injection attacks |
| Use HTTPS | Encrypt data in transit |
| Keep dependencies updated | Patch known vulnerabilities |
| Use `.gitignore` | Exclude sensitive files from version control |

### Using Environment Variables

```python
import os

database_url = os.environ.get("DATABASE_URL")
api_key = os.environ.get("API_KEY")

if not api_key:
    raise ValueError("API_KEY environment variable not set")
```

## 14. Performance Tips

| Tip | Description |
|---|---|
| Use generators for large data | `yield` instead of returning large lists |
| Use built-in functions | `map()`, `filter()`, `sum()` are optimized in C |
| Avoid unnecessary copies | Use slicing carefully with large data |
| Use `set` for membership testing | `in` on a set is O(1) vs O(n) for a list |
| Profile before optimizing | Use `cProfile` or `timeit` to find bottlenecks |

### Generator Example

```python
# Memory efficient
def read_large_file(file_path):
    with open(file_path, "r") as file:
        for line in file:
            yield line.strip()

# Instead of loading everything into memory
# lines = file.readlines()
```

## 15. Summary of Best Practices

| Category | Key Points |
|---|---|
| Code Style | Follow PEP 8; use meaningful names |
| Functions | Keep them small; use docstrings |
| Error Handling | Catch specific exceptions; use `with` |
| Type Hints | Add type annotations for clarity |
| Testing | Write tests; use `unittest` or `pytest` |
| Logging | Use `logging` instead of `print()` |
| Security | Never hardcode secrets; validate input |
| Performance | Profile first; use generators and built-ins |
| Project Structure | Organize files logically |
| Version Control | Use Git; write descriptive commit messages |

## 16. What I Learned

After completing this chapter, I understand:

- The importance of PEP 8 and code style.
- How to write clean, readable functions.
- Best practices for exception handling.
- Using type hints and docstrings.
- Virtual environments and project structure.
- Writing tests with `unittest` and `pytest`.
- Using logging in production code.
- Security and performance best practices.

## Summary

Following best practices is essential for writing professional Python code. These practices help create maintainable, secure, and efficient software. As you grow as a developer, consistently applying these principles will improve the quality of your work and make collaboration with others smoother.

---

### Navigation

⬅️ Previous: [OOP in Python](14-OOP-in-Python.md)

➡️ Back to: [Python README](README.md)

# Chapter 13: Exception Handling in Python

## 1. What is an Exception?

An exception is an error that occurs during the execution of a program. When an exception occurs, the normal flow of the program is interrupted.

Python provides a mechanism to handle exceptions gracefully using `try`, `except`, `else`, and `finally` blocks.

## 2. Common Python Exceptions

| Exception | Description |
|---|---|
| `SyntaxError` | Invalid Python syntax |
| `NameError` | Variable or function not defined |
| `TypeError` | Operation on incompatible types |
| `ValueError` | Function receives an argument of correct type but inappropriate value |
| `IndexError` | List index out of range |
| `KeyError` | Dictionary key not found |
| `FileNotFoundError` | File does not exist |
| `ZeroDivisionError` | Division by zero |
| `AttributeError` | Invalid attribute reference |
| `ImportError` | Module not found |
| `IOError` | Input/Output operation failure |
| `StopIteration` | Iterator has no more items |

## 3. The `try-except` Block

The `try` block contains the code that may cause an exception. The `except` block handles the exception if one occurs.

### Syntax

```python
try:
    # Code that may raise an exception
except ExceptionType:
    # Code to handle the exception
```

### Example

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Error: Cannot divide by zero")
```

**Output:**
```text
Error: Cannot divide by zero
```

## 4. Catching Multiple Exceptions

### Separate `except` Blocks

```python
try:
    numbers = [1, 2, 3]
    print(numbers[5])
except IndexError:
    print("Error: Index out of range")
except TypeError:
    print("Error: Invalid type")
```

**Output:**
```text
Error: Index out of range
```

### Single `except` Block with Multiple Exceptions

```python
try:
    value = int("hello")
except (ValueError, TypeError) as e:
    print(f"Error: {e}")
```

**Output:**
```text
Error: invalid literal for int() with base 10: 'hello'
```

## 5. Catching All Exceptions

Using a bare `except` or `Exception` catches all exceptions. This should be used carefully.

```python
try:
    result = 10 / 0
except Exception as e:
    print(f"An error occurred: {e}")
```

**Output:**
```text
An error occurred: division by zero
```

## 6. The `else` Block

The `else` block runs only if no exception occurs in the `try` block.

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero")
else:
    print(f"Result: {result}")
```

**Output:**
```text
Result: 5.0
```

## 7. The `finally` Block

The `finally` block always executes, regardless of whether an exception occurred. It is typically used for cleanup actions.

```python
try:
    file = open("example.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found")
finally:
    print("Execution completed")
```

**Output (if file does not exist):**
```text
File not found
Execution completed
```

## 8. Complete Exception Handling Structure

```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num
except ValueError:
    print("Invalid input. Please enter a number.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print(f"Result: {result}")
finally:
    print("Program finished.")
```

## 9. Raising Exceptions

The `raise` keyword is used to manually raise an exception.

### Syntax

```python
raise ExceptionType("Error message")
```

### Example

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    print(f"Age is set to {age}")

try:
    set_age(-5)
except ValueError as e:
    print(e)
```

**Output:**
```text
Age cannot be negative
```

## 10. Custom Exceptions

You can create custom exception classes by inheriting from the `Exception` class.

```python
class InvalidAgeError(Exception):
    def __init__(self, age, message="Age is not valid"):
        self.age = age
        self.message = message
        super().__init__(self.message)

    def __str__(self):
        return f"{self.message}: {self.age}"


def verify_age(age):
    if age < 0 or age > 150:
        raise InvalidAgeError(age)
    print(f"Age {age} is valid")


try:
    verify_age(200)
except InvalidAgeError as e:
    print(e)
```

**Output:**
```text
Age is not valid: 200
```

## 11. The `assert` Statement

The `assert` statement is used for debugging. It raises an `AssertionError` if the condition is `False`.

### Syntax

```python
assert condition, "Error message"
```

### Example

```python
def divide(a, b):
    assert b != 0, "Denominator cannot be zero"
    return a / b

try:
    print(divide(10, 0))
except AssertionError as e:
    print(f"Assertion Error: {e}")
```

**Output:**
```text
Assertion Error: Denominator cannot be zero
```

## 12. Exception Chaining

Python allows you to chain exceptions using `from` to indicate that one exception was caused by another.

```python
try:
    value = int("abc")
except ValueError as e:
    raise RuntimeError("Failed to process value") from e
```

This is useful for providing additional context about the error.

## 13. Best Practices for Exception Handling

| Practice | Description |
|---|---|
| Catch specific exceptions | Avoid bare `except`; handle known exceptions |
| Use `finally` for cleanup | Close files, database connections, etc. |
| Don't suppress exceptions silently | Always log or handle errors meaningfully |
| Use custom exceptions | Create descriptive exceptions for your application |
| Keep `try` blocks small | Only include the code that may raise an exception |
| Use `else` for success logic | Separate error handling from normal flow |
| Use logging instead of `print` | Use the `logging` module for production code |

## 14. Common Mistakes

| Mistake | Explanation |
|---|---|
| Using bare `except` | Catches all exceptions, including system exits |
| Ignoring exceptions | Empty `except` blocks hide bugs |
| Raising strings instead of exceptions | Always raise exception objects |
| Too broad exception handling | Makes debugging difficult |
| Placing too much code in `try` | Makes it unclear which line caused the error |

## 15. What I Learned

After completing this chapter, I understand:

- What exceptions are and common types.
- How to use `try`, `except`, `else`, and `finally`.
- How to catch specific and multiple exceptions.
- How to raise exceptions manually.
- How to create custom exception classes.
- The `assert` statement and its use.
- Best practices for exception handling.

## Summary

Exception handling is a critical part of writing robust and reliable Python programs. It allows programs to respond to errors gracefully, provide meaningful feedback, and continue operating when possible.

---

### Navigation

⬅️ Previous: [File Handling](12-File-Handling.md)

➡️ Next: [OOP in Python](14-OOP-in-Python.md)

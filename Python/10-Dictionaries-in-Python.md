# Chapter 10: Dictionaries in Python

## 1. What is a Dictionary?

A dictionary is an unordered, mutable collection of key-value pairs.

Each key must be unique and immutable (such as a string, number, or tuple), while values can be of any type.

Dictionaries are defined using curly braces `{}` with key-value pairs separated by colons.

```python
student = {
    "name": "Somya",
    "age": 20,
    "course": "CSE"
}

print(student)
```

**Output:**
```text
{'name': 'Somya', 'age': 20, 'course': 'CSE'}
```

## 2. Creating a Dictionary

### Using Curly Braces

```python
person = {"name": "Amit", "city": "Delhi"}

print(person)
```

**Output:**
```text
{'name': 'Amit', 'city': 'Delhi'}
```

### Using the `dict()` Constructor

```python
person = dict(name="Amit", city="Delhi")

print(person)
```

**Output:**
```text
{'name': 'Amit', 'city': 'Delhi'}
```

### Creating an Empty Dictionary

```python
empty_dict = {}

print(type(empty_dict))
```

**Output:**
```text
<class 'dict'>
```

## 3. Accessing Dictionary Values

### Using Square Brackets

```python
student = {"name": "Somya", "age": 20}

print(student["name"])
```

**Output:**
```text
Somya
```

If the key does not exist, a `KeyError` is raised.

### Using the `get()` Method

```python
student = {"name": "Somya", "age": 20}

print(student.get("name"))
print(student.get("grade", "Not Found"))
```

**Output:**
```text
Somya
Not Found
```

The `get()` method returns `None` or a specified default value if the key is not found, instead of raising an error.

## 4. Adding and Updating Elements

### Adding a New Key-Value Pair

```python
student = {"name": "Somya", "age": 20}

student["course"] = "CSE"

print(student)
```

**Output:**
```text
{'name': 'Somya', 'age': 20, 'course': 'CSE'}
```

### Updating an Existing Value

```python
student = {"name": "Somya", "age": 20}

student["age"] = 21

print(student)
```

**Output:**
```text
{'name': 'Somya', 'age': 21}
```

### Using the `update()` Method

```python
student = {"name": "Somya", "age": 20}

student.update({"age": 21, "course": "CSE"})

print(student)
```

**Output:**
```text
{'name': 'Somya', 'age': 21, 'course': 'CSE'}
```

## 5. Removing Elements

| Method | Description |
|---|---|
| `pop(key)` | Removes and returns the value for the specified key |
| `popitem()` | Removes and returns the last inserted key-value pair |
| `del dict[key]` | Deletes a specific key-value pair |
| `clear()` | Removes all elements from the dictionary |

### Examples

```python
student = {"name": "Somya", "age": 20, "course": "CSE"}

removed = student.pop("course")
print(removed)
print(student)
```

**Output:**
```text
CSE
{'name': 'Somya', 'age': 20}
```

```python
student = {"name": "Somya", "age": 20, "course": "CSE"}

del student["age"]

print(student)
```

**Output:**
```text
{'name': 'Somya', 'course': 'CSE'}
```

## 6. Looping Through a Dictionary

### Looping Through Keys

```python
student = {"name": "Somya", "age": 20, "course": "CSE"}

for key in student:
    print(key)
```

**Output:**
```text
name
age
course
```

### Looping Through Values

```python
for value in student.values():
    print(value)
```

**Output:**
```text
Somya
20
CSE
```

### Looping Through Key-Value Pairs

```python
for key, value in student.items():
    print(f"{key}: {value}")
```

**Output:**
```text
name: Somya
age: 20
course: CSE
```

## 7. Dictionary Methods

| Method | Description |
|---|---|
| `keys()` | Returns all keys |
| `values()` | Returns all values |
| `items()` | Returns all key-value pairs as tuples |
| `get(key)` | Returns the value for a key |
| `update()` | Updates the dictionary with another dictionary |
| `pop(key)` | Removes and returns a value by key |
| `popitem()` | Removes and returns the last inserted pair |
| `clear()` | Removes all elements |
| `copy()` | Returns a shallow copy of the dictionary |
| `setdefault()` | Returns the value if key exists; otherwise inserts the key with a default value |

## 8. Checking if a Key Exists

```python
student = {"name": "Somya", "age": 20}

if "name" in student:
    print("Key 'name' exists")

if "grade" not in student:
    print("Key 'grade' does not exist")
```

**Output:**
```text
Key 'name' exists
Key 'grade' does not exist
```

## 9. Nested Dictionaries

A dictionary can contain other dictionaries as values.

```python
students = {
    "student1": {"name": "Somya", "age": 20},
    "student2": {"name": "Amit", "age": 22}
}

print(students["student1"]["name"])
```

**Output:**
```text
Somya
```

## 10. Dictionary Comprehension

Dictionary comprehension provides a concise way to create dictionaries.

### Syntax

```python
new_dict = {key: value for item in iterable}
```

### Example

```python
squares = {x: x ** 2 for x in range(1, 6)}

print(squares)
```

**Output:**
```text
{1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```

### With a Condition

```python
even_squares = {x: x ** 2 for x in range(1, 11) if x % 2 == 0}

print(even_squares)
```

**Output:**
```text
{2: 4, 4: 16, 6: 36, 8: 64, 10: 100}
```

## 11. Merging Dictionaries

### Using `update()`

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}

dict1.update(dict2)

print(dict1)
```

**Output:**
```text
{'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

### Using the `|` Operator (Python 3.9+)

```python
dict1 = {"a": 1, "b": 2}
dict2 = {"c": 3, "d": 4}

merged = dict1 | dict2

print(merged)
```

**Output:**
```text
{'a': 1, 'b': 2, 'c': 3, 'd': 4}
```

## 12. Common Mistakes

| Mistake | Explanation |
|---|---|
| Using a mutable type as a key | Keys must be immutable (no lists or sets) |
| Accessing a non-existent key with `[]` | Raises `KeyError`; use `get()` instead |
| Assuming dictionary order in older Python | Order is guaranteed from Python 3.7+ |
| Modifying a dictionary while iterating | Can cause unexpected behavior |

## 13. What I Learned

After completing this chapter, I understand:

- What dictionaries are and how to create them.
- How to access, add, update, and remove elements.
- Looping through keys, values, and items.
- Common dictionary methods.
- Nested dictionaries.
- Dictionary comprehension.
- How to merge dictionaries.

## Summary

Dictionaries are powerful and flexible data structures for storing key-value pairs. They allow fast lookups and are widely used in Python for organizing and accessing data efficiently.

---

### Navigation

⬅️ Previous: [Lists, Tuples, and Sets](09-Python-Lists-Tuples-and-Sets.md)

➡️ Next: [Functions in Python](11-Functions-in-Python.md)

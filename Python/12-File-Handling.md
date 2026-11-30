# Chapter 12: File Handling in Python

## 1. What is File Handling?

File handling allows Python programs to create, read, write, and manipulate files stored on disk. It is essential for working with data persistence, logging, configuration, and data processing.

Python provides built-in functions and methods for file operations without requiring any external libraries.

## 2. Opening a File

The `open()` function is used to open a file. It returns a file object.

### Syntax

```python
file = open("filename", "mode")
```

### File Modes

| Mode | Description |
|---|---|
| `"r"` | Read (default). Opens for reading; error if file does not exist |
| `"w"` | Write. Creates a new file or overwrites existing content |
| `"a"` | Append. Adds content to the end of the file |
| `"x"` | Create. Creates a new file; error if file already exists |
| `"r+"` | Read and Write |
| `"b"` | Binary mode (used with other modes, e.g., `"rb"`, `"wb"`) |
| `"t"` | Text mode (default) |

## 3. Reading Files

### Reading the Entire File

```python
file = open("example.txt", "r")
content = file.read()
print(content)
file.close()
```

### Reading Line by Line

```python
file = open("example.txt", "r")
line = file.readline()
print(line)
file.close()
```

### Reading All Lines into a List

```python
file = open("example.txt", "r")
lines = file.readlines()
print(lines)
file.close()
```

### Looping Through Lines

```python
file = open("example.txt", "r")
for line in file:
    print(line.strip())
file.close()
```

## 4. Writing to Files

### Writing (Overwriting)

```python
file = open("output.txt", "w")
file.write("Hello, World!\n")
file.write("Welcome to Python File Handling.\n")
file.close()
```

This creates a new file or overwrites existing content.

### Appending to a File

```python
file = open("output.txt", "a")
file.write("This line is appended.\n")
file.close()
```

### Writing Multiple Lines

```python
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]

file = open("output.txt", "w")
file.writelines(lines)
file.close()
```

## 5. The `with` Statement

The `with` statement automatically closes the file after the block is executed, even if an error occurs. This is the recommended way to handle files.

### Reading with `with`

```python
with open("example.txt", "r") as file:
    content = file.read()
    print(content)

# File is automatically closed here
```

### Writing with `with`

```python
with open("output.txt", "w") as file:
    file.write("Written using the with statement.\n")
```

## 6. File Methods

| Method | Description |
|---|---|
| `read()` | Reads the entire file content |
| `read(n)` | Reads `n` characters |
| `readline()` | Reads one line |
| `readlines()` | Reads all lines into a list |
| `write(text)` | Writes a string to the file |
| `writelines(list)` | Writes a list of strings to the file |
| `close()` | Closes the file |
| `seek(offset)` | Moves the file cursor to a specific position |
| `tell()` | Returns the current position of the file cursor |
| `flush()` | Flushes the internal buffer |

## 7. File Cursor Position

### Using `tell()`

```python
with open("example.txt", "r") as file:
    print(file.tell())
    file.read(5)
    print(file.tell())
```

### Using `seek()`

```python
with open("example.txt", "r") as file:
    file.read()
    file.seek(0)  # Move cursor back to the beginning
    content = file.read()
    print(content)
```

## 8. Checking if a File Exists

Use the `os` module to check for file existence before performing operations.

```python
import os

if os.path.exists("example.txt"):
    print("File exists")
else:
    print("File does not exist")
```

## 9. Deleting a File

```python
import os

if os.path.exists("output.txt"):
    os.remove("output.txt")
    print("File deleted")
else:
    print("File does not exist")
```

## 10. Working with Directories

```python
import os

# Create a directory
os.mkdir("new_folder")

# List directory contents
print(os.listdir("."))

# Remove a directory
os.rmdir("new_folder")
```

## 11. Working with CSV Files

CSV (Comma-Separated Values) files are commonly used for storing tabular data.

### Writing a CSV File

```python
import csv

with open("students.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerow(["Name", "Age", "Course"])
    writer.writerow(["Somya", 20, "CSE"])
    writer.writerow(["Amit", 22, "ECE"])
```

### Reading a CSV File

```python
import csv

with open("students.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)
```

**Output:**
```text
['Name', 'Age', 'Course']
['Somya', '20', 'CSE']
['Amit', '22', 'ECE']
```

## 12. Working with JSON Files

JSON (JavaScript Object Notation) is a popular format for structured data.

### Writing JSON

```python
import json

data = {
    "name": "Somya",
    "age": 20,
    "course": "CSE"
}

with open("student.json", "w") as file:
    json.dump(data, file, indent=4)
```

### Reading JSON

```python
import json

with open("student.json", "r") as file:
    data = json.load(file)
    print(data)
    print(data["name"])
```

**Output:**
```text
{'name': 'Somya', 'age': 20, 'course': 'CSE'}
Somya
```

## 13. Binary File Handling

Binary files contain data in binary format (images, audio, etc.).

### Reading a Binary File

```python
with open("image.png", "rb") as file:
    data = file.read()
    print(type(data))
```

**Output:**
```text
<class 'bytes'>
```

### Copying a Binary File

```python
with open("source.png", "rb") as source:
    with open("copy.png", "wb") as destination:
        destination.write(source.read())
```

## 14. Common Mistakes

| Mistake | Explanation |
|---|---|
| Forgetting to close the file | Use `with` to ensure the file is closed automatically |
| Opening a non-existent file in read mode | Raises `FileNotFoundError`; check existence first |
| Using `"w"` mode unintentionally | Overwrites existing content; use `"a"` for appending |
| Not using `newline=""` with CSV | May cause extra blank rows on some systems |
| Forgetting to handle encoding | Use `encoding="utf-8"` for text files with special characters |

## 15. What I Learned

After completing this chapter, I understand:

- How to open, read, write, and close files.
- Different file modes and their uses.
- The `with` statement for safe file handling.
- File cursor management with `tell()` and `seek()`.
- Working with CSV and JSON files.
- Binary file operations.
- Directory operations using the `os` module.

## Summary

File handling is a fundamental skill in Python programming. It enables programs to store, retrieve, and process data beyond the program's runtime. Using the `with` statement and understanding file modes are key to writing reliable file operations.

---

### Navigation

⬅️ Previous: [Functions in Python](11-Functions-in-Python.md)

➡️ Next: [Exception Handling](13-Exception-Handling.md)

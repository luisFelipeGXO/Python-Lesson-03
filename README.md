# Iteration and Loop Control in Python

## Overview

This project demonstrates fundamental iteration constructs in Python using:

* `while` loops
* `for` loops
* The `range()` function
* Reverse iteration
* The `break` statement

The notebook is designed for educational purposes and illustrates how repetition and loop control mechanisms work in Python.

---

## Features

* Counter-based iteration using `while`
* Iteration over numeric sequences with `range()`
* Custom start, stop, and step values
* Descending iteration
* Early loop termination using `break`

---

## Code Structure

### 1. While Loop Example

A simple counter that prints numbers from 1 to 5.

```python
count = 1
while count <= 5:
    print(count)
    count += 1
```

Concepts demonstrated:

* Loop condition evaluation
* Incrementing counters
* Avoiding infinite loops

---

### 2. For Loop with `range()`

The `range()` function follows this structure:

```
range(start, stop, step)
```

Important behavior:

* The `stop` value is exclusive
* The step can be negative
* If `start` is omitted, it defaults to 0

Example:

```python
for n in range(0, 10):
    print(n)

for n in range(1, 11):
    print(n)
```

This demonstrates standard forward iteration over a sequence.

---

### 3. Descending Iteration

Example of reverse iteration using a negative step value:

```python
for n in range(10, 0, -1):
    print(n)
```

Concept demonstrated:

* Controlled decrement using a negative step

---

### 4. Using `break` to Stop Execution Early

The `break` statement immediately exits the loop when a condition is met.

```python
for n in range(0, 10):
    if n == 4:
        break
    print(n)
```

In this example:

* The loop terminates before printing 4
* Demonstrates conditional loop interruption

---

## Environment

* Python 3.12.4
* Jupyter Notebook
* Conda base environment

---

## Learning Objectives

This notebook reinforces understanding of:

* Iterative control structures
* Loop termination conditions
* Sequential execution
* Flow control manipulation

These concepts form the foundation for more advanced topics such as:

* Data structure traversal
* Algorithm implementation
* Input validation loops
* Performance optimization

---

## Possible Enhancements

To extend this project:

* Wrap logic inside reusable functions
* Accept user input for dynamic ranges
* Add loop validation safeguards
* Compare `while` vs `for` performance behavior
* Implement nested loops

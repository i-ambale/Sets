# Python Sets Exercise

## Overview
This notebook explores **Python sets** and how to manipulate them. Sets are a built-in Python data structure used to store collections of **unique, unordered elements**. They are useful when you need to remove duplicates, test membership quickly, or perform mathematical set operations.

---

## Learning Objectives

By the end of this exercise, you will be able to:

1. **Convert a List to a Set**
   - Transform a list into a set.
   - Observe how duplicate values are automatically removed.

2. **Understand Core Characteristics of Sets**
   - Sets store **unique elements only**.
   - Sets are **unordered** (no fixed position).
   - Sets are **non-indexed** (you cannot access items using indexes).

3. **Test Membership in a Set**
   - Use membership operators (`in`, `not in`) to check whether an element exists in a set.

---

## Key Concepts

### Creating a Set
```python
my_set = {1, 2, 3, 4}
```
### Converting a List to a Set
```python
my_list = [1, 2, 2, 3, 4, 4]
my_set = set(my_list)
print(my_set)  # Output: {1, 2, 3, 4}
```
### Membership Testing
```python
3 in my_set      # True
5 not in my_set  # True
```
### Important Properties

 - No duplicates allowed
  
 - Unordered
  
 - Not indexable
  
 - Mutable (you can add or remove items)

### Common Set Operations
  | Operation            | Method                          | Example            |
| -------------------- | ------------------------------- | ------------------ |
| Add item             | `add()`                         | `my_set.add(5)`    |
| Remove item          | `remove()`                      | `my_set.remove(2)` |
| Union                | `union()` or `\|`               | `A \| B`           |
| Intersection         | `intersection()` or `&`         | `A & B`            |
| Difference           | `difference()` or `-`           | `A - B`            |
| Symmetric Difference | `symmetric_difference()` or `^` | `A ^ B`            |

### Why Use Sets?

 - Remove duplicates from data.
  
 - Fast membership checks.
  
 - Perform mathematical set logic efficiently.
### Prerequisites

 - Basic Python syntax
  
 - Understanding of lists and variables

### Author

*Ibrahim Ambale*

### License

MIT License


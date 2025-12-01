
# Activity 14: Whiteboarding Practice for Code Review

## Overview
In this activity, you will practice whiteboarding coding problems in small groups, using specific problems that reflect the types of questions you will encounter during code review. While you will be asked about the specific code in your project during your actual code review, this activity will help you prepare for it using example code snippets.

### Problem Types to Whiteboard

For each type of code review question below, you must pick and complete at least one problem from the three provided. You may work on more if you wish, but you must submit at least one per type.

#### 1. Execution Tracing (Pick 1)

**A. multiply_list**
```python
def multiply_list(numbers):
    result = 1
    for n in numbers:
        result *= n
    return result
```
Trace with input `[2, 4, 3]`. Show the value of `result` at each iteration and the final output.

**B. count_vowels**
```python
def count_vowels(s):
    count = 0
    for char in s:
        if char.lower() in 'aeiou':
            count += 1
    return count
```
Trace with input `'Hello World'`. Show the value of `count` at each step and the final output.

**C. sum_dict_values**
```python
def sum_dict_values(my_dict):
    total = 0
    for value in my_dict.values():
        total += value
    return total
```
Trace with input `{'a': 3, 'b': 7, 'c': 2}`. Show the value of `total` at each step and the final output.

#### 2. Edge Case Analysis (Pick 1)

**A. get_first_element**
```python
def get_first_element(lst):
    return lst[0]
```
What happens if you call `get_first_element("hello")` or `get_first_element(42)`? How could you modify the code to handle cases where the input is not a list? Demonstrate the behavior before and after your change.

**B. divide_numbers**
```python
def divide_numbers(a, b):
    return a / b
```
What happens if you call `divide_numbers(10, 0)`? How could you modify the code to handle division by zero? Demonstrate the behavior before and after your change.

**C. find_key**
```python
def find_key(my_dict, key):
    return my_dict[key]
```
What happens if the key is not present in the dictionary? How could you modify the code to handle missing keys gracefully? Demonstrate the behavior before and after your change.

#### 3. Code Modification (Pick 1)

**A. is_even**
```python
def is_even(num):
    return num % 2 == 0
```
Modify the function so it returns `True` only for positive even numbers (i.e., `is_even(-4)` should return `False`). Show the modified code. Demonstrate the result for inputs `4`, `-4`, and `0`.

**B. greet_user**
```python
def greet_user(name):
    return f"Hello, {name}!"
```
Modify the function so it returns "Hello, guest!" if no name is provided (i.e., name is `""` or name is `None`). Show the modified code. Demonstrate the result for inputs `'Alice'`, `''`, and `None`.

**C. filter_positive**
```python
# Original code: includes zeros
def filter_positive(nums):
    positives = []
    for num in nums:
        if num >= 0:
            positives.append(num)
    return positives
```
Modify the function so it also removes zeros (i.e., only strictly positive numbers remain). Show the modified code. Demonstrate the result for inputs `[0, -2, 5, 0, 3]`.

## Instructions

- Work in groups of 2-3 or individually (see below).
- Pick one problem from each problem type above.
- Whiteboard your solution, and trace through the code with sample and edge case inputs.
- Practice modifying your code and explaining the changes.

## Submission

You may choose one of the following options:

1. **Team Option:** Work in a team and submit a photo of your whiteboard solution or show the instructor.
2. **Individual Option:** Submit your whiteboarding work in a markdown file using the provided template (`whiteboard.md`).

See the `whiteboard.md` template in this folder for guidance.

## Assessment (0 or 1)

- **1 point:** Submitted a whiteboarded solution
- **0 points:** Did not submit a whiteboarded solution

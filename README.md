## SHEJASHRI L J (26016939)
# PYTHON MODULE 3

# 1. List Operations in Python: Sum of List Items

## 🎯 Aim

To write a Python program that calculates the sum of all elements in a list.

## 🧠 Algorithm

1. Define a list of numbers.
2. Use Python's built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

```python
numbers = [10, 20, 30, 40, 50]
total = sum(numbers)

print("Sum of list items:", total)
```

## Output

```text
Sum of list items: 150
```

## Result

Thus, the Python program to calculate the sum of all items in a list using the built-in sum() function was executed successfully.

---

# 2. Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim

To write a Python program that filters out and returns all elements from a list that do not contain the letter 'e', using regular expressions (regex).

## 🧠 Algorithm

1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains 'e'.
   - If not, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

```python
import re

words = ["apple", "banana", "mango", "orange", "grape"]

result = [word for word in words if not re.search("e", word)]

print("Words without 'e':", result)
```

## Output

```text
Words without 'e': ['banana', 'mango']
```

## Result

Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions was executed successfully.

---

# 3. Strings - Remove Nth Index Character from a String

## 🎯 Aim

To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm

1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program

```python
string = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

result = string[:n] + string[n+1:]

print("String after removing character:", result)
```

## Output

```text
Enter a string: Python
Enter the index to remove: 2
String after removing character: Pyhon
```

## Result

Thus, the Python program to remove the character at the specified index from a string was executed successfully.

---

# 4. Strings - Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim

To write a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.

## 🧠 Algorithm

1. Assign the string "google" to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

```python
string = input("Enter a string: ")
rev = ""

for i in string:
    rev = i + rev

if string == rev:
    print("Palindrome")
else:
    print("Not Palindrome")
```

## Output

```text
Enter a string: madam
Palindrome
```

## Result

Thus, the Python program to check whether a given string is a palindrome without using built-in functions was executed successfully.

---

# 5. Tuple in Python: Check Element Existence

## 🎯 Aim

To write a Python program that checks if the element 'n' and the element 8 exist within a given tuple.

## 🧠 Algorithm

1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string 'n' exists within the tuple.
3. Use the `in` operator to check if the integer 8 exists within the tuple.
4. Print the results.

## 🧾 Program

```python
my_tuple = (10, 20, 30, 40, 50)

n = int(input("Enter an element to search: "))

if n in my_tuple:
    print("Element exists in tuple")
else:
    print("Element does not exist in tuple")
```

## Output

```text
Enter an element to search: 30
Element exists in tuple
```

## Result

Thus, the Python program to check whether an element exists in a tuple using the membership operator in was executed successfully.

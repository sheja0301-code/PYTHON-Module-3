# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
my_tuple = (10, 20, 30, 40, 50)

n = int(input("Enter an element to search: "))

if n in my_tuple:
    print("Element exists in tuple")
else:
    print("Element does not exist in tuple")
```

## Output
```
Enter an element to search: 30
Element exists in tuple
```
## Result
Thus, the Python program to check whether an element exists in a tuple using the membership operator in was executed successfully.

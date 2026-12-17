## CHITTESH R (26018514)

# 1. List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python's built-in `sum()` function to calculate the total.
3. Print the result.

## 💻 Program
```py
lst=[10, 20, 30, 40, 50]
print("Sum of elements in given list is:", sum(lst))
```

## Output
![Output](images/m3_p1.png)

## Result
Successfully wrote a Python program to calculate the **sum of all elements** in a list.

# 2. Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words: `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`.
4. Iterate through each word and use `re.search(r"e", i)` to filter words without `'e'`.
5. Print the final filtered list.

## 💻 Program
```py
import re
l1=[]
items=['goal', 'new', 'user', 'sit', 'eat', 'dinner']
for i in items:
    if not re.search(r"e", i):
        l1.append(i)
print(l1)
```

## Output
![Output](images/m3_p2.png)

## Result
Successfully wrote a Python program using **regex** to filter words that do not contain the letter `'e'`.

# 3. Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index and append characters where `i != n`.
5. Return and print the modified string `a`.

## 💻 Program
```py
def remove(s):
    n=int(input())
    a=""
    for i in range(len(s)):
        if i!=n:
            a=a+s[i]
    return a

s=input()
print(remove(s))
```

## Output
![Output](images/m3_p3.png)

## Result
Successfully wrote a Python program that removes the character at the nth index from a string.

# 4. Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string ` "google" ` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string and print the result.

## 💻 Program
```py
s="google"
if s==s[::-1]:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")
```

## Output
![Output](images/m3_p4.png)

## Result
Successfully wrote a Python program to check whether ` "google" ` is a **palindrome** without built-in functions.

# 5. Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if `'n'` exists within the tuple.
3. Use the `in` operator to check if `8` exists within the tuple.
4. Print the results.

## 💻 Program
```py
x=('p', 'y', 't', 'h', 'o', 'n', 8, 2)
print('n' in x)
print(8 in x)
```

## Output
![Output](images/m3_p5.png)

## Result
Successfully wrote a Python program to check element existence in a tuple.

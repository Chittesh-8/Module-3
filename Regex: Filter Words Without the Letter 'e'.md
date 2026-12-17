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

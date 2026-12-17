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

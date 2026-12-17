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

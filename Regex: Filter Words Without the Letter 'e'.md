# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
import re

# Initialize an empty list to store results
l1 = []

# Define a list of words
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

# Iterate through each word in the list
for i in items:
    # Check if the word does not contain the letter 'e'
    if not re.search(r"e", i):
        l1.append(i)

# Print the final filtered list
print("Original list:", items)
print("Words without 'e':", l1)

## Output
<img width="646" height="86" alt="image" src="https://github.com/user-attachments/assets/cdb7b426-7f9c-4a21-a0fc-dea8e1bc6e44" />

## Result
The Python program to filter out elements from a list that do not contain the letter 'e' using the re module was successfully executed, and the output was verified.

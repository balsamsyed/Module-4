# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
d = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

print("Dictionary sorted by keys:")
print(dict(sorted(d.items())))

print("Dictionary sorted by values:")
print(dict(sorted(d.items(), key=lambda x: x[1])))
```


## Sample Output
```
Dictionary sorted by keys:
{'a': 'apple', 'b': 'banana', 'c': 'cherry'}

Dictionary sorted by values:
{'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```


## Result
Thus, the Python program to sort dictionary keys and values in alphabetical order was executed successfully.




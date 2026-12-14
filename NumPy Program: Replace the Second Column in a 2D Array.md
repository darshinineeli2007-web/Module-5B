# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

x = np.array([10, 20, 30, 40, 50]) 
y = np.array([15, 20, 25, 35, 60])
greater_than = x > y 
equal_to = x == y
condition = x >= y 
indices = np.where(condition)
print("x:", x) 
print("y:", y) 
print("x >= y condition:", condition) 
print("Indices where x >= y:", indices[0])
```

## Output
<img width="1237" height="413" alt="image" src="https://github.com/user-attachments/assets/118ad02e-796b-4660-9edf-7d397185e51f" />

## Result
Thus To write a Python program using NumPy that finds the indices where elements in array x are greater than or equal to their corresponding elements in array y. Hence the code has been executed successfully.

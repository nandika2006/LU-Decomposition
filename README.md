# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Import the NumPy library using import numpy as np.

2. Get the elements of the matrix from the user and store them in a NumPy array.

3. Use the scipy.linalg.lu() function to perform LU decomposition and obtain the Lower (L) and Upper (U) triangular matrices.

4. Display the Permutation (P), Lower (L), and Upper (U) matrices using the print() statement.

## Program:
(i) To find the L and U matrix
```
/*
Program to find the L and U matrix.
Developed by: Nandika S
RegisterNumber: 212224230175
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)

*/
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: Nandika S
RegisterNumber: 212224230175
# To print X matrix (solution to the equations)
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A=np.array(eval(input()))
b=np.array(eval(input()))
lu,plv=lu_factor(A)
X=lu_solve((lu,plv),b)
print(X)

 
*/
```

## Output:
Output (i):
<img width="1219" height="621" alt="Screenshot 2026-12-11 140531" src="https://github.com/user-attachments/assets/3466a438-1149-4930-ae4e-e8f8c8fe0e97" />



Output (ii):
<img width="1144" height="327" alt="Screenshot 2026-12-11 140543" src="https://github.com/user-attachments/assets/391c32e8-a1fd-45e3-9a25-66e596d0d820" />



## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.


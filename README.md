# INVERSE-OF-A-MATRIX
## Name: KIRUTHIKA N
## Register Number: 212224230127
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step1 :
Read the given square matrix. 
### Step 2:
Augment the matrix with the identity matrix of the same order. 
### Step 3:
Apply row operations to convert the given matrix into the identity matrix.
### Step 4:
The transformed identity matrix becomes the inverse of the given matrix.
## Program:
```
#Program to find the inverse of a matrix.
#Developed by: KIRUTHIKA N
#RegisterNumber: 212224230127

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"

import numpy as np
A = np.array([[2, 1, 1],
              [1, 1, 1],
              [1, -1, 2]])
B = np.linalg.inv(A)
print(B)
```
## Output:
<img width="1292" height="347" alt="3" src="https://github.com/user-attachments/assets/2cf0a251-fb20-4c1b-8e83-e9564c39d011" />


## Result:
Thus the inverse of given matrix is successfully solved using python program

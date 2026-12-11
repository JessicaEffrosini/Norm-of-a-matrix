# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
	1. Get the input matrix using np.array()   
    2. Find the 2-norm of the matrix using np.linalg.norm()
	3. Print the norm of the matrix in two decimal places.
## Program:
```Python
# Register No:212224110026
# Developed By:L Jessica Effrosini
# 1-Norm of a Matrix
```import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,1)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)

```



# 2-Norm of a Matrix
```

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,2)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)
```



# Infinity Norm of a Matrix
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,np.inf)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)




```
## Output:
### 1-Norm of a Matrix
<br>
<br>
<br>
<img width="1917" height="983" alt="image" src="https://github.com/user-attachments/assets/ddf7ecbd-4fc1-4b16-ac42-4e13edfb741a" />

### 2-Norm of a Matrix
<br>
<br>
<img width="1917" height="988" alt="image" src="https://github.com/user-attachments/assets/c016097d-4b28-41b0-ab17-76d76b3a6f6f" />

<br>

### Infinity Norm of a Matrix
<br>
<br>
<img width="1916" height="982" alt="image" src="https://github.com/user-attachments/assets/d6eb30e1-7a23-4251-a4c5-96d4272373d8" />

<br>

## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.

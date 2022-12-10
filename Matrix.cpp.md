_## **This page notes basic function for Matrix function**_
# createMat()

Create Matrix

```c++
Matrix	createMat(int _rows, int _cols);
```

# arr2Mat()

Transfer array elements to Matrix

```c++
Matrix   arr2Mat(double* _1Darray, int _rows, int _cols)
```

**Parameters**

+ _1Darray : Array which want to move elements
+ _rows : Matrix 행의 개수
+ _cols : Matrix 열의 개수

example code :

```c++
	double a[] = { 1,2,3,4,5,6 };
	Matrix b = arr2Mat(a, 3, 2);
```

```
b =
       1.000000        2.000000
       3.000000        4.000000
       5.000000        6.000000
```

# freeMat()

Deallocate Memory

```c++
void	freeMat(Matrix _A);
```

**Parameters**

+ _A : Matrix form. (Should be nxn square.)

# txt2Mat()

Bring .txt File to Matrix

```c++
Matrix	txt2Mat(std::string _filePath, std::string _fileName);
```

# printMat()

Print the Matrix

```c++
void	printMat(Matrix _A, const char* _name);
```

**Parametersc**

+ _A : Matrix form.
+ char*_name: Explaining what this Matrix is.

# initMat()

Initialize Matrix elements

```c++
void	initMat(Matrix _A, double _val);
```

**Parameters**

+ _A : Matrix form. (Should be nxn square.)
+ _val : Initializing Matrix element with this value.

# zeros()

Create matrix of all zeros

```c++
Matrix	zeros(int _rows, int _cols);
```

**Parameters**

+ _rows : Set the number of rows
+ _cols : Set the number of cols

# eye()

Create identity Matrix

```c++
Matrix	eye(int _rows, int _cols);
```

**Parameters**

+ _rows : Set the number of rows
+ _cols : Set the number of cols

# transpose()

Transpose the Matrix

```c++
Matrix	transpose(Matrix _A);
```

**Parameters**

+ _A : Matrix form. (Should be nxn square.)

# copyMat()

Copy the Matrix

```c++
Matrix	copyMat(Matrix _A)
```

**Parameters**

+ _A : Matrix form. (Should be nxn square.)

# copyVal()

Copy the Matrix elements from _A to _B

```c++
void	copyVal(Matrix _A, Matrix _B);
```

**Parameters**

+ _A : Matrix which want to copy.  

+ _B : Matrix which want to paste.

  ** A  matrix's number of rows and columns should be same with _B*

# multiply()

Multiply Matrix _A and _B  

ex) P = AB 

```c++
Matrix multiply(Matrix _A, Matrix _B);
```

**Parameters**

+ _A : Matrix form. (Should be nxn Matrix.)

+ _B : Matrix form. (Should be nxn Matrix.)

  ** A  matrix's number of rows and columns should be same with _B*

# subMat()

Subtract Matrix _A - _B

ex) P = A - B

```c++
Matrix subMat(Matrix _A, Matrix _B);
```

**Parameters**

+ _A : Matrix form. (Should be nxn Matrix.)

+ _B : Matrix form. (Should be nxn Matrix.)

  ** A  matrix's number of rows and columns should be same with _B*

# xMat()

Multiply scalar with Matrix

ex) P = c * A

```c++
Matrix xMat(Matrix _A, double _c);
```

**Parameters**

+ _A : Matrix form.
+ _c : Scalar which want to multiply

# volMat()

Get volume of Matrix

```c++
double volMat(Matrix _A);
```

**Parameters**

+ _A : Matrix form.
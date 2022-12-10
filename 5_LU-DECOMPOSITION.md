## LUdecomp()

Decompose Matrix A into L and U

PA = P(LU)

A 행렬을 L 행렬과 U 행렬로 나누는 과정에서 0으로 나뉘는 것을 방지하기 위해 scaled pivoting 기법이 사용되었다.

이때 변화한 주소값 P를 반환하여 solveLU() 함수에서 사용한다.

```c++
void LUdecomp(Matrix A, Matrix L, Matrix U, Matrix P)
```

**Parameters**

+ A : Input Matrix. (nxn)
+ U : Output Matrix (upper triangular matrix) (nxn)
+ L : Output Matrix (Lower triangular matrix) (nxn)
+ P : Pivoting Matrix (Permutation Matrix) (nxn)



사용 예제는 다음과 같다.

```c++
Matrix matA = txt2Mat(path, "matA");
Matrix matU = zeros(matA.rows, matA.cols);
Matrix matL = zeros(matA.rows, matA.cols);
Matrix matP = eye(matA.rows, matA.cols);

LUdecomp(matA, matL, matU, matP);
```

```
================= Input =================
matrix A =
       0.000000        4.000000        2.000000       -2.000000        8.000000
       1.000000        1.000000        2.000000        1.000000        3.000000
       1.000000        2.000000        1.000000        2.000000        2.000000
       2.000000        2.000000        1.000000       -1.000000        4.000000
       1.000000        2.000000        5.000000       -1.000000        4.000000
       
================= Output =================
matrix U =
       1.000000        2.000000        1.000000        2.000000        2.000000
       0.000000       -1.000000        1.000000       -1.000000        1.000000
       0.000000        0.000000       -3.000000       -3.000000       -2.000000
       0.000000        0.000000        0.000000      -12.000000        8.000000
       0.000000        0.000000        0.000000        0.000000       -5.333333

matrix L =
       1.000000        0.000000        0.000000        0.000000        0.000000
       1.000000        1.000000        0.000000        0.000000        0.000000
       2.000000        2.000000        1.000000        0.000000        0.000000
       0.000000       -4.000000       -2.000000        1.000000        0.000000
       1.000000       -0.000000       -1.333333        0.583333        1.000000

matrix P =
       0.000000        0.000000        1.000000        0.000000        0.000000
       0.000000        1.000000        0.000000        0.000000        0.000000
       0.000000        0.000000        0.000000        1.000000        0.000000
       1.000000        0.000000        0.000000        0.000000        0.000000
       0.000000        0.000000        0.000000        0.000000        1.000000
```

## solveLU()

Solve Matrix which is decomposed LU

원래 Ax = b 였던 방정식을 pivoting을 포함한 LU로 분해하였다.

LU에는 pivoting이 적용되었으므로 b에도 P를 곱해줘야 한다.

```c++
void solveLU(Matrix L, Matrix U, Matrix P, Matrix b, Matrix x)
```

**LUx = Pb**

**L(Ux) = Pb --> Ux = y**

**Ly = Pb 방정식에서 fwdSub() 함수를 이용하여 y를 구할 수 있다.**

**그 다음 Ux = y 방정식에서 backSub() 함수를 이용하여 최종적으로 x를 구할 수 있다.**

**Parameters**

+ L : Input Matrix (Lower triangular matrix)
+ U : Input Matrix (upper triangular matrix)
+ P : Pivoting Matrix (Permutation Matrix)
+ b : Vector for fwdSub()
+ x : Vector for backSub() , **FINAL OUTPUT**



사용 예제는 다음과 같다.

```c++
Matrix matA = txt2Mat(path, "matA");
Matrix matU = zeros(matA.rows, matA.cols);
Matrix matL = zeros(matA.rows, matA.cols);
Matrix matP = eye(matA.rows, matA.cols);
Matrix vecb = txt2Mat(path, "vecb");
Matrix vecx = createMat(vecb.rows, vecb.cols);

LUdecomp(matA, matL, matU, matP);
solveLU(matL, matU, matP, vecb, vecx);
```

```
================= Input =================
matrix A =
      75.000000      -20.000000        0.000000
     -20.000000       35.000000      -15.000000
       0.000000      -15.000000       15.000000

vector b =
      19.620001
      29.430000
      14.715000

matrix U =
      75.000000      -20.000000        0.000000
       0.000000       29.666667      -15.000000
       0.000000        0.000000        7.415730

matrix L =
       1.000000        0.000000        0.000000
      -0.266667        1.000000        0.000000
       0.000000       -0.505618        1.000000

================= Output =================
vector x =
       1.159364
       3.366614
       4.347614
```
## fwdSub()

Solving Lower Matrix

LUdecomp() 함수에서 반환 받은 L, U행렬 solveLU() 함수 안에서 각각 L과 y에 넣어 Ly=b 방정식에서 y 행렬을 반환한다.

```c++
Matrix fwdSub(Matrix L, Matrix b, Matrix y);
```

**Parameters**

+ U : Upper Matrix form. (nxn)
+ b : Vector (nx1)
+ y : Answers  (nx1)





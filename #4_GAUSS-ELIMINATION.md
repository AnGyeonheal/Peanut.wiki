# gaussElim()

Transform the linear system into an equivalent form with an upper and lower triangular matrix

Ay=b 인 시스템을 Ux = d 로 변환한다.

Gauss Elimination 과정에서 0으로 나눠지는 것을 방지하기 위해 Partial Pivoting 기법이 들어갔는데 이 때 P는 Pivoting된 위치이다.



```c++
void gaussElim(Matrix A, Matrix b, Matrix U, Matrix d, Matrix P);
```



**Parameters**

+ A : Input Matrix. (nxn)
+ b : Input Vector. (nx)
+ U : Output Matrix (upper triangular matrix) (nxn)
+ d : Output Vector (nx1)
+ P : Pivoting Matrix (Permutation Matrix)



사용 예제는 다음과 같다.

```c++
Matrix matA = txt2Mat(path, "matA");
Matrix vecb = txt2Mat(path, "vecb");
Matrix matU = zeros(matA.rows, matA.cols);
Matrix vecd = zeros(vecb.rows, vecb.cols);
Matrix P = eye(matA.rows, matA.cols);

gaussElim(matA, vecb, matU, vecd, P);
```

```
================= Input =================
matrix A =
       1.000000        3.000000       -2.000000        4.000000
       2.000000       -0.100000        3.000000       -1.000000
      -1.000000        7.000000       -4.000000        2.000000
       3.000000       -1.000000        4.000000        2.000000

vector b =
      12.000000
     -16.000000
      14.000000
      10.000000
      
================= Output =================
matrix U =
       3.000000       -1.000000        4.000000        2.000000
       0.000000        6.666667       -2.666667        2.666667
       0.000000        0.000000       -2.000000        2.000000
       0.000000        0.000000        0.000000       -2.000000

vector d =
      12.000000
     -20.000000
      28.000000
      11.540000

vector x =
      31.340000
      -8.600000
     -19.770000
      -5.770000

P =
       0.000000        0.000000        0.000000        1.000000
       0.000000        0.000000        1.000000        0.000000
       1.000000        0.000000        0.000000        0.000000
       0.000000        1.000000        0.000000        0.000000
```



# backSub()

Solve Upper Matrix 

gaussElim() 함수에서 반환 받은 U행렬과 d행렬을 각각 U와 y에 넣어 Ux=y 방정식에서 x 행렬을 반환한다.

또는 solveLU() 함수 안에서 U 행렬

U --> U

d --> y



```c++
Matrix	backSub(Matrix U, Matrix y, Matrix x);
```



**Parameters**

+ U : Upper Matrix form. (nxn)
+ y : Vector (nx1)
+ x : Answers (nx1)



사용 예제는 다음과 같다.

```c++
Matrix matA = txt2Mat(path, "matA");
Matrix vecb = txt2Mat(path, "vecb");
Matrix matU = zeros(matA.rows, matA.cols);
Matrix vecd = zeros(vecb.rows, vecb.cols);
Matrix P = eye(matA.rows, matA.cols);
Matrix x = createMat(vecd.rows, 1);       	// backSub 함수에서 x행렬을 받아오기 위해 행렬 생성

gaussElim(matA, vecb, matU, vecd, P);
	
Matrix vecx = backSub(matU, vecd, x);		// 새로운 행렬로 받아야 함
```

```
================= Input =================
matrix U =
       3.000000       -1.000000        4.000000        2.000000
       0.000000        6.666667       -2.666667        2.666667
       0.000000        0.000000       -2.000000        2.000000
       0.000000        0.000000        0.000000       -2.000000

vector d =
      12.000000
     -20.000000
      28.000000
      11.540000
      
================= Output =================
vector x =
      31.340000
      -8.600000
     -19.770000
      -5.770000
```
# invMat()

Get inverse Matrix

```c++
double invMat(Matrix A, Matrix Ainv);
```

**Parameters**

+ A : Input Matrix which want to get inverse Matrix.
+ Ainv : Output Matrix (inversed Matrix of Matrix A)

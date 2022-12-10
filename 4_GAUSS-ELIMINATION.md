### gaussElim()

Transform the linear system into an equivalent form with an upper and lower triangular matrix

Ay=b 인 시스템을 Ux = d 로 변환한다.

Gauss Elimination 과정에서 0으로 나눠지는 것을 방지하기 위해 Partial Pivoting 기법이 들어갔는데 이 때 P는 Pivoting된 위치이다.



```c++
void gaussElim(Matrix A, Matrix b, Matrix U, Matrix d, Matrix P);
```



#### Parameters

+ A : Input Matrix. (nxn matrix)
+ b : Input Vector. (nx1 matrix)
+ U : Output Matrix (upper triangular matrix) (nxn matrix)
+ d : Output Vector (d1~d3) (nx1 matrix)
+ P : Pivoting Matrix (Permutation Matrix)



사용 예제는 다음과 같다.

```
Matrix matA = txt2Mat(path, "prob1_matA");
Matrix vecb = txt2Mat(path, "prob1_vecb");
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
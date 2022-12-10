# newtonRoot()

newtonRaphson 방법으로 행렬의 성질을 이용하여 해를 구하는 함수이다.

![image](https://user-images.githubusercontent.com/118132313/206871691-1bb5c117-30b5-427e-91e1-ea4c7b5e1ef6.png)

```c++
void newtonRoot(Matrix X, void myfunc(Matrix X, Matrix F), void myjacob(Matrix X, Matrix J), double tol);
```

**Parameters**

+ x : 주어진 초기값들
+ myfunc : 주어진 function
+ myjacob : myfunc의 jacobian function
+ tol : 오차 허용치



사용 예제는 다음과 같다.

```c++
void myjacob(Matrix X, Matrix J);
void myfunc(Matrix X, Matrix F);

int main(int argc, char* argv[]) {

	double xval[] = { 10.0 / 180 * PI, 10, 10 };
	Matrix X = createMat(3, 1);
	X = arr2Mat(xval, 3, 1);

	newtonRoot(X, myfunc, myjacob, tol);
	
	system("pause");
	return 0;
}

void myjacob(Matrix X, Matrix J) {
	double x0 = 0;
	double x1 = 0;
	double y0 = 100;
	double y1 = -100;
	double th = 0;
	double dx = 0;
	double dy = 0;

	th = X.at[0][0];
	dx = X.at[1][0];
	dy = X.at[2][0];

	J.at[0][0] = -y0 * cos(th) - x0 * sin(th);
	J.at[0][1] = 1;
	J.at[0][2] = 0;
	J.at[1][0] = x0 * cos(th) - y0 * sin(th);
	J.at[1][1] = 0;
	J.at[1][2] = 1;
	J.at[2][0] = -y1 * cos(th) - x1 * sin(th);
	J.at[2][1] = 1;
	J.at[2][2] = 0;
}

void myfunc(Matrix X, Matrix F) {
	double x0 = 0;
	double x1 = 0;
	double y0 = 100;
	double y1 = -100;
	double th = 0;
	double dx = 0;
	double dy = 0;
	double x0_new = 50;
	double y0_new = 186.6025;
	double x1_new = 150;
	double y1_new = 13.3975;

	th = X.at[0][0];
	dx = X.at[1][0];
	dy = X.at[2][0];

	F.at[0][0] = x0 * cos(th) - y0 * sin(th) + dx - x0_new;
	F.at[1][0] = x0 * sin(th) + y0 * cos(th) + dy - y0_new;
	F.at[2][0] = x1 * cos(th) - y1 * sin(th) + dx - x1_new;
}
```

```
=========Input===========
X0 =
       0.174533
      10.000000
      10.000000
=========Output===========
X =
       0.523599
     100.000000
      99.999960
```


# sys2RK2

![image](https://user-images.githubusercontent.com/118132313/206869202-5637f4e5-3ca3-4030-a473-f98328623499.png)

sys2RK2() is method for solving 2nd order ODE.

This function uses Runge-Kutta 2nd order method.

![image](https://user-images.githubusercontent.com/118132313/206869710-801a1c0b-aba6-4ab1-8fef-381ec6adce5e.png)

```c++
void sys2RK2(void mckfunc(const double t, const double Y[], double dYdt[]), double y1[], double y2[], double t0, double tf, double h, double y1_init, double y2_init);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
  + Y[0] = y(t)
  + Y[1] = y'(t)
+ y1 : 2계 미분방정식에서 y의 해 배열
+ y2 : 2계 미분방정식에서 y'의 해 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y1_init : y의 초기값 = y(0)
+ y2_init : y'의 초기값 = y'(0)



사용 예제는 다음과 같다.

```c++
void mckfunc(const double t, const double Y[], double dYdt[]);

int main(int argc, char* argv[]) {
	int t0 = 0;
	double tf = 1;
	double h = 0.01;
	double y1[200] = { 0 };
	double y2[200] = { 0 };
	double y1_init = 0;
	double y2_init = 0.2;
	double N = (tf - t0) / h + 1;
	double t = 0;

	sys2RK2(mckfunc, y1, y2, t0, tf, h, y1_init, y2_init);

	for (int k = 0; k < N; k++) {
		printf("t = %f \n y(t) = %f \n z(t) = %f \n\n", t + k * h, y1[k], y2[k]);
		//printf("%f\n", y1[k]);
	}
	system("pause");
	return 0;
}
void mckfunc(const double t, const double Y[], double dYdt[]) {
	double m = 1;
	double c = 7;
	double k = 6.9;
	double f = 5;
	double A = 2;

	double Fin = A * cos(2 * PI * f * t);								// 예제
	/*double Fin = A;*/
	/*double Fin = 0;		*/					
																		// Y[0]  = y(t) , Y[1] = z(t)
	dYdt[0] = Y[1];														// dydt == z(t)
	dYdt[1] = (-k * Y[0] - c * Y[1] + Fin) / m;							// dzdt
}
```

```
=============OUTPUT=============
t = 1.000000
y(t) = 0.010953
z(t) = -0.000956
```


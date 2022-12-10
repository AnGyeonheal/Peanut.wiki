# ode()

주어진 미분방정식의 그래프를 그린다.

```c++
void ode(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0, int method);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
+ y : 받아올 y 좌표 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y0 : y의 초기값
+ method : 사용할 ode solver 



사용 예제는 다음과 같다.

![image](https://user-images.githubusercontent.com/118132313/206867372-d26eafd6-db7c-4084-a463-86fdaa755982.png)

```c++
double myfunc(const double t, const double y);
int main(int argc, char* argv[]) {

	double t0 = 0;
	double tf = 0.1;
	double h = 0.001;
	double y[101] = { 0 };
	double y0 = 0;

	ode(myfunc, y, t0, tf, h, y0, EU);
	ode(myfunc, y, t0, tf, h, y0, EM);
	ode(myfunc, y, t0, tf, h, y0, RK2);
	ode(myfunc, y, t0, tf, h, y0, RK3);

	system("pause");
	return 0;
}
double myfunc(const double t, const double y) {

	double tau = 1;
	double T = 1 / tau;
	double f = 10;
	double Vm = 1;
	double w = 2 * PI * f;
	
	double F = -T * y + T * Vm * cos(w * t);

	return F;
} 												// 예) 미분 방정식 
```



## odeEU()

![image](https://user-images.githubusercontent.com/118132313/206868304-1aa1f42f-ed0e-4dd3-b504-f716690605bf.png)

odeEU() is Euler method . One of the method that solves ODE problem

```c++
void odeEU(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
+ y : 받아올 y 좌표 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y0 : y의 초기값



## odeEM()

![image](https://user-images.githubusercontent.com/118132313/206868688-d5fa8ec6-b837-4b20-a1a9-d4051dc89b1b.png)

odeEM() is Euler Modified method . One of the method that solves ODE problem

```c++
void odeEM(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
+ y : 받아올 y 좌표 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y0 : y의 초기값



## odeRK2

![image](https://user-images.githubusercontent.com/118132313/206868856-23a8d794-028d-477a-807e-bc3417cfb2e7.png)

odeRK2() is Runge-Kutta 2nd order method . One of the method that solves ODE problem

```c++
void odeRK2(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
+ y : 받아올 y 좌표 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y0 : y의 초기값



## odeRK3()

![image-20221211030026509](C:\Users\82107\AppData\Roaming\Typora\typora-user-images\image-20221211030026509.png)

odeRK3() is Runge-Kutta 3rd order method . One of the method that solves ODE problem

```c++
void odeRK3(double myfunc(const double t, const double y), double y[], double t0, double tf, double h, double y0);
```

**Parameters**

+ myfunc() : 주어진 미분 방정식
+ y : 받아올 y 좌표 배열
+ t0 : 시작 지점
+ tf : 종료 지점
+ h : t 간격
+ y0 : y의 초기값


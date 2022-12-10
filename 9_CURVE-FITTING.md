# linearRegression()

linearRegression()은 주어진 좌표를 이용하여 추세선을 그려 다음 값을 예측하는 함수이다.

이는 total residual error를 최소화 하는 기울기 a0와 y절편 a1을 구한다.

![image](https://user-images.githubusercontent.com/118132313/206870250-0f7ce064-3fbf-412b-8829-2b25cc0acb72.png)



```c++
double linearRegression(double x[], double y[], int m, double z[]);
```

**Parameters**

+ x : 주어진 x 좌표들의 배열 (x와 y의 배열 요소 수는 같다)
+ y : 주어진 y 좌표들의 배열 (x와 y의 배열 요소 수는 같다)
+ m : x와 y의 배열 수
+ z : 받아올 a1 과 a0
  + z[0] = a1
  + z[1] = a0

$$
y = a_0x + a_1
$$

사용 예제는 다음과 같다.

```c++
int main(int argc, char* argv[]) {

	printf("	    < Linear_Regression	> \n\n");

	double xi[] = { 30, 40, 50, 60, 70, 80 };
	double yi[] = { 1.05, 1.07, 1.09, 1.14, 1.17, 1.21 };
	double z[2] = { 0 };
	int m = sizeof(xi) / sizeof(xi[0]);
	
	linearRegression(xi, yi, m, z);

	printf("a1 = z[0] = %f \na0 = z[1] = %f \n\nP = a0 * T + a1\n\n", z[0], z[1]);		// a1 = z[0], a0 = z[1]
	double T = 100;
	double Pr = 0;
	Pr = z[1] * T + z[0];																// a0*T + a1
	printf("Pressure  = %f\n\n", Pr);
    
    system("pause");
	return 0;
}
```

```
< Linear_Regression >

a1 = z[0] = 0.940952
a0 = z[1] = 0.003286

P = a0 * T + a1

Pressure  = 1.269524
```



# polyfit()

polyfit() 또한 주어진 좌표를 이용하여 n차 방정식의 계수들을 구하는 함수이다.

![image](https://user-images.githubusercontent.com/118132313/206871251-7f203b06-b7d1-4cdc-add2-807662c8d2e0.png)

![image](https://user-images.githubusercontent.com/118132313/206871296-c61b75b2-06c8-44af-aa73-76f99ad5ea23.png)

```c++
void polyfit(Matrix x, Matrix y, Matrix z, int n);
```

**Parameters**

+ x : 주어진 x 좌표들
+ y : 주어진 y 좌표들
+ z : 받아올 n차 방정식의 계수들
+ n : 'n'차 방정식



사용 예제는 다음과 같다.

```c++
int main(int argc, char* argv[]) {
    
	printf("		 < Polyfit >				   \n\n");

	double yt[] = { 0, 3, 4.5, 5.8, 5.9, 5.8, 6.2, 7.4, 9.6, 15.6, 20.7, 26.7, 31.1, 35.6, 39.3, 41.5 };
	int N = sizeof(yt) / sizeof(double);
	int n = 4;

	Matrix Y = createMat(N, 1);
	Matrix X = zeros(N, 1);
	Matrix Z = zeros(n + 1, 1);
	for (int i = 0; i < N; i++) {
		X.at[i][0] = 0.4 * i;
		Y.at[i][0] = yt[i];
	}

	polyfit(X, Y, Z, n);

	printf("polynomial : [ %d ]\n\n", n);
	printMat(Z, "z");

	system("pause");
	return 0;
}
```

```
  < Polyfit >

iteration = 67

polynomial : [ 4 ]

z =
      -0.264389
       3.118549
     -10.192668
      12.877980
      -0.274607
```


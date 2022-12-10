### bisection()

Bisection method to get root number

```c++
double bisection(double func(double x), float _a0, float _b0, float _tol)
```

#### Parameters

+ func(double x) : number parameter that in function
+ _a0 : initial number which is left side of root number
+ _b0 : initial number which is right side of root number
+ _tol : tolerance

### newtonRaphson()

NewtonRaphson method to get root number

```c++
double newtonRaphson(double dfunc(double x), double d2func(double x), double _x0, double _tol)
```

#### Parameters

+ dfunc(double x) : number parameter that in differential function
+ d2func(double x) : number parameter that in twice differential function
+ _x0 : root number
+ _tol : tolerance
# gradient1D()

Getting gradient of function that is series of number using Three-point FWD, mid-point and Three-point BWD.

```c++
void gradient1D(double x[], double y[], double dydx[], int m)
```

**Parameters**

+ x[] : number of X axis
+ y[] : number of Y axis
+ dydx[] : gradient number
+ m : times 

# gradientFunc()

Getting gradient from own function using gradient1D() function

```c++
void gradientFunc(double func(const double x), double x[], double dydx[], int m)
```

**Parameters**

+ func(const double x) : function number
+ double x[] : number of X axis
+ dydx[] : gradient number
+ m : times 

# acceleration()

Getting twice differentiated number.

```c++
void acceleration(double x[], double y[], double dy2dx[], int m)
```

**Parameters**

+ x[] : number of X axis
+ y[] : number of Y axis
+ dy2dx[] : twice differentiated number
+ m : times 
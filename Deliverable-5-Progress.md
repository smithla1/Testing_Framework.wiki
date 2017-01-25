## Fault #1
The pow(x, y) function was changed so that if both arguments are integers, they will be multiplied rather than the first being raised to the power of the second.
![](http://i.imgur.com/jpXE899.png)

## Fault #2
We added a fault to the variable angle_scaling in functions.py. This variable is assigned a value of 1.0 normally and it is used in the calculations of sine, cosine, and tangent values. Changing this value cased the calculation of our cosine values to be incorrect.
![](http://i.imgur.com/YR7ZTIj.png)

## Fault #3
We added a fault to the rational class so that it would skip some of the steps it takes upon initialization based on an erroneous boolean expression.
![](http://i.imgur.com/2kictpP.png)

## Fault #4: sqrt(x)
The sqrt(x) function was casting the variable, x, to a float.  This was changed to be a cast to an int.  
![](https://i.imgur.com/mnh1dgO.png)
Only one of our test cases had significant digits after the decimal point, so that was the only test that failed.

## Fault #5: add(x, y)
All that was changed in the add(x, y) function was the addition of one indent.
![](https://i.imgur.com/Wsl5EoY.png)
This caused the add(x, y) function to return nothing for all of our tests, so they all failed.  This didn't break the test script, however.
# Welcome to the cmathlib wiki!

most functions do not use and ```expression``` this means they only accept single float numbers.
e.g the ```cmathcalc.roots.Sqrt()``` function

```py
def Sqrt(item, noDecimal = False):
            a =  float(item)
            if noDecimal == True:
                return int(a**(1/2))
            else:
                return a**(1/2)
```
All Functions that use ```noDecimal``` basically return an Integer __without__ rounding.
All Imports are from python's **cmath** Library

## The Normal() Function


```py
cmathcalc.Normal()
```
the Function uses the clever mechanic of asking python to do all arithmetic calculations. There is nothing special about this function.
```py
 def Normal(expression, noDecimal = False):
        a = float(expression)
        if noDecimal == True:
            return int(a)
        else:
            return a
```
Most commands including Normal() has an optional noDecimal parameter this parameter. basically makes the expressions results into an integer
This **DOES NOT** round the numbers up or down
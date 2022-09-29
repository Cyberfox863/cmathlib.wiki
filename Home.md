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

# Welcome to the cmathlib wiki!


most functions do not use an ```expression``` this means they only accept single float numbers.
e.g the ```cmathcalc.roots.Sqrt()``` function

---
## Roots!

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
* You can have up to fifteen roots. find out more using ```Help()```

---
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

---

## The Power() Function

```py
cmathcalc.Power()
```

Similar stuff with Normal() but this function has two required parameters.
```py
def Power(expression, power, noDecimal = False):
        a = float(expression)
        b = a**power
        if noDecimal == True:
            return int(b)
        else:
            return b
```
```expression``` takes an expression like ```15*64-0.992```and solves it first.
```power``` then takes the result of the expression and raises it to that number.

---
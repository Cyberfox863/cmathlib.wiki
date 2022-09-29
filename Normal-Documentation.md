## ```Normal()```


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
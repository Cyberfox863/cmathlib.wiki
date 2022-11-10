## Here are some few Code examples on how to use the module

#### Calculate the area of a circle

```py
from cmathlib.cmathlib import *
r = int(input("Enter radius >"))
a = cmathcalc.Normal(cmathcalc.constants["pi"]*cmathcalc.Power(r,2))
print(a)
```
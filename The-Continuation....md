# Page 2

```py
class cmathutil():
    def Bubble(arr):
        n =  len(arr)
        swapped = True
        while n > 0 and swapped == True:
            swapped = False
            n -= 1
        
            for i in range(n):
                if arr[i] > arr[i+1]:
                    arr[i],arr[i+1]=arr[i+1],arr[i]
                    swapped = True
        return arr
```

Bubble Sort Algorithm. That's it. Just a sorting Algrorithm

* needs and array.

---

```py
    # Constants
    constants = {
        "pi" : 3.14159265359,
        "pythagorus": 1.41421356237,
        "theodorus" : 1.73205080757,
        "euler": 1.73205080757
    }
    # -----------------------
```
Added Constants, Expect Changes in the future.

Access by using `cmathcalc.Constants["{}"]` where `{}` is a constant name
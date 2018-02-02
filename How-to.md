# Using the classes

The package `utils` contains all the modules you will need. To use them simply import and have fun.

An example:

```
from utils import adder, multiplier

A = adder.Adder()
P = multiplier.Multiplier()

numbers = [1, 2, 3]

print("Sum = {}".format(A.add(*numbers)))
print("Product = {}".format(P.mult(*numbers)))
```

You are also free to add and delete anything in the repo, some things to improve for those seeking to build:

* Create even more classes

* Add other non-math related functionality


#Class Notebook 1: 

Goals- How to solve electrical circuit problems using python.

```python
import numpy as np
def resistors(R1,R2,R3):
  "Finding total resisitance of 3 parallel resisitors"
  equivalent_resistance = 1/(1/R1+1/R2+1/R3)
  return equivalent_resistance
```
The code above is the sample base code that I wrote and modified for the remainder of the lab.
```python
def resistors(R1,R2,R3):
  "Finding total resisitance of 3 parallel resistors"
  equivalent_resistance = 1/(1/R1 + 1/R2 + 1/R3)

  return print(f"expected outcome = 54.54; actual outcome = '{equivalent_resistance:.2f}'")

resistors(100, 200, 300)
```
The code above shows one of the example questions using the previous base code after being modified.
```python
def addresistors(resistors):
  "Finding total resistance of any number of parallel resistors"
  total_R = 0
  for i in range(0,len(resistors)):
    total_R = total_R + 1/resistors[i]

    return 1/total_R

resistor_list = [30, 75, 100]
print(f"expected outcome = 17.65; actual outcome = '{addresistors(resistor_list)}'")
```
This final code was written in order to find the total resistance of a set of resistors of 2, 3, 4, or more resistors. Although this final code didn't get a perfectly expected answer, it would be more efficient to modify the base equation to be able to take more than three resistors.
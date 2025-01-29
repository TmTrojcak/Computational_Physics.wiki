#Lab 1: 

# Goals- How to solve electrical circuit problems using python.

```python
import numpy as np
def resistors(R1,R2,R3):
  "Finding total resisitance of 3 parallel resisitors"
  equivalent_resistance = 1/(1/R1+1/R2+1/R3)
  return equivalent_resistance
```

```python
def resistors(R1,R2,R3):
  "Finding total resisitance of 3 parallel resistors"
  equivalent_resistance = 1/(1/R1 + 1/R2 + 1/R3)

  return print(f"expected outcome = 54.54; actual outcome = '{equivalent_resistance:.2f}'")

resistors(100, 200, 300)
```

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
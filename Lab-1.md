# Goals- 
The goal of this notebook is to help you review some of the basics of python.

# Overview-

### Fixer-Upper
```python
myage = 50 # Or fill in your age here

print("My age is", myage)
```
```python
from math import factorial

factorial(4)
```
The first section included various extremely basic prompts using basic functions such as print and math functions.

### Formatted Printing
```python
# print pi to 5 decimal places
print(f"pi is approximately equal to: {pi:.5f}")
```
After touching up skills on basic printing we moved onto formatted printing.

### Lists
```python
# Make an empty list and use the append function to add to it the following numbers.
empty = []
# 16
empty.append(16)
# 25
empty.append(25)
# 121
empty.append(121)
# 169
empty.append(169)
# 225
empty.append(225)



print(empty)
```
```python
# Make a list of two lists. Add to the first ``sub" list the following words
sublist1 = ['One', 'Two', 'Three']
sublist2 = [1, 2, 3]
list = [sublist1, sublist2]
# 'One'
# 'Two'
# 'Three'
#  and add to the second list
# 1
# 2
# 3

print(list)
```
```python
# Print out the entry with 3
print(list[1][2])
```
Next we moved onto lists and the various operations involving lists such as appending, sublists, and printing values from lists.

### Loops
```python
# Use a for loop to add up the multiples of 3 that are less than 100.
total = 0
for i in range(3,100,3):
  total += i
print(total)

# Use a while loop to add up the multiples of 3 (starting at 0), while the total is less than 100.
total = 0
i = 0
while total + i < 100:
  i += 3
  total +=i
print(total)
```
Next we reviewed how to use loos such as for loops and while loops.

### Conditionals
```python
# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"

if x == y:
  print('x and y are equal')
else:
  print('x and y are not equal')

for i in range(len(x)):
  if x[i] != y[i]:
    print(f"x[{i}] and y[{i}] are not equal")
```
One of our last sections was reviewing how to use conditionals and combining them with loops and other functions to solve a problem.

### Plotting
```python
# Your code here
g = 9.8
v0 = 15
h0 = 50

def height(t):
  return h0 + v0*t - 0.5*g*t**2
def velocity(t):
  return v0 -g*t
def acceleration(t):
  return -g + t*0

t = np.linspace(0,6,100)

height = height(t)
velocity = velocity(t)
acceleration = acceleration(t)

plt.figure(figsize=(12,6))

plt.plot(t,acceleration)
plt.title("Acceleration vs. Time")
plt.xlabel("Time (s)")
plt.ylabel("Acceleration (m/s^2)")
plt.grid()

plt.plot(t,velocity)
plt.title("Velocity vs. Time")
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
plt.grid()

plt.plot(t,height)
plt.title("Position vs. Time")
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.grid()
```
![image](https://github.com/user-attachments/assets/fe5d48c5-409e-4d9d-a243-9dc6436ccabf)
![image](https://github.com/user-attachments/assets/e07fdad8-5bfb-4278-ac24-83797d1a9c8a)

Finally, we put all of our reviewed knowledge together to solve a kinematic problem and graph the acceleration, Velocity, and position of a ball falling from a cliff.
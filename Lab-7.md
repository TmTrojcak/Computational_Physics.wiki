# Goals-
In this lab, we will write code to implement the trapezoid method of integration. We will use this function to calculate the integral in several different physical situations.

# Overview-

### Part 1: Write a Function to Implement the Trapezoid Integration Method
```python
# write your function here
def trap(y, x):
  areatotal = 0
  for i in range(1, len(x)):
    area = 0.5 * ((y[i] + y[i-1]) * (x[i] - x[i-1]))
    areatotal = areatotal + area
  return areatotal
```
This lab begins right away without warm-up as we create a function to integrate under a curve using trapezoids and adding their individual areas together to find the area total under the curve given. This function is the bases of the lab with all the other sections revolving around it.

### Part 2: Calculate the Area Under the Half Circle
```python
# write your function mycircle here
def mycircle(x,r=2):
  y = np.sqrt(r**2 - x**2)
  return y
```
At the start of the next section we create a new function to find the shape of the curve which is based on the distances created by x and the radius of the circle which is set to a default of 2.

```python
x = np.linspace(-2, 2, 100)
y = mycircle(x)
areatotal = trap(y, x)
print(f'The area under the circle found using the trap function is {areatotal:.5f}')

accepted_area = 6.283185 # Integration of np.sqrt(4-x**2) over x = -2 to 2
percent_error = (accepted_area - areatotal)/accepted_area * 100
print(f'The percent error is {percent_error:.2f}%')
```
We test the accuracy of our functions by testing the results against the accepted value, the area under the circle is found to be 6.27644 which has a percent error of 0.11%.

```python
x = np.linspace(-2, 2, 1000)
y = mycircle(x)
areatotal = trap(y, x)
print(f'The area under the circle found using the trap function is {areatotal:.5f}')

accepted_area = 6.283185 # Integration of np.sqrt(4-x**2) over x = -2 to 2
percent_error = (accepted_area - areatotal)/accepted_area * 100
print(f'The percent error is {percent_error:.2f}%')
```
Finally, we repeat the test with a x with more steps or in our case, trapezoids. By observing the answer and how it compares to the accepted we can see how increasing the amount of steps or trapezoids increases the accuracy greatly. This is because the measurements have to become smaller and more precise to compensate with the increased number of steps.

### Part 3: Integral of the Gaussian Distribution
```python
def mygauss(x, mean, sigma):
  f = 1/(np.sqrt(2*np.pi)*sigma) * np.exp((-1/2)*((x - mean)/sigma)**2)
  return f
```
This section is slightly different as we set out to investigate a Gauss curve using the function above.

```python
mean = 0
sigma = 1
x = np.linspace(-1*sigma, 1*sigma, 1000)
f = mygauss(x, mean, sigma)
area = trap(f, x)
print(f'The area under the gaussian found using the trap function is {area:.5f} compared to the accepted answer of 1.00000')

percent_error = (1 - area)/1 * 100
print(f'The percent error is {percent_error:.2f}%')

mean = 0
sigma = 1
x = np.linspace(-2*sigma, 2*sigma, 1000)
f = mygauss(x, mean, sigma)
area = trap(f, x)
print(f'The area under the gaussian found using the trap function is {area:.5f} compared to the accepted answer of 1.00000')
percent_error = (1 - area)/1 * 100
print(f'The percent error is {percent_error:.2f}%')

mean = 0
sigma = 1
x = np.linspace(-3*sigma, 3*sigma, 1000)
f = mygauss(x, mean, sigma)
area = trap(f, x)
print(f'The area under the gaussian found using the trap function is {area:.5f} compared to the accepted answer of 1.00000')
percent_error = (1 - area)/1 * 100
print(f'The percent error is {percent_error:.2f}%')
```
We then test the function several times at different spreads of data. Upon testing we can see the same relationship as the half circle as the spread increases the accuracy greatly increases in turn.

### Part 4: Using Python Built-In Functions
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid

# set up x and y arrays for the half circle
x = np.linspace(-2, 2, 100)
y = mycircle(x)

# call scipy.integrate.trapezoid to perform the integration
trapA = trapezoid(y, x)

accepted_area = 6.283185 # Integration of np.sqrt(4-x**2) over x = -2 to 2
percent_error = (accepted_area - trapA)/accepted_area * 100


# print your result and the expected answer in a formatted print statement
print(f'The area under the circle found using the trap function is {trapA:.5f}')
print(f'The percent error is {percent_error:.2f}% when compared to the actual answer of {accepted_area:.5f}')
```
We then use python's built in packages to repeat what our first function does. This gives us a similar answer to what our initial "traps" function gave us in the area under the curve as 6.27644 with a percent error of 0.11% when compared to the actual answer of 6.28318.

```python
# set up x and y arrays for the gaussian
mean = 0
sigma = 1
x = np.linspace(-2*sigma, 2*sigma, 1000)
f = mygauss(x, mean, sigma)

# call scipy.integrate.trapezoid to perform the integration.
trapAg = trapezoid(f, x)

accepted_area = 1 # Integration of np.sqrt(4-x**2) over x = -2 to 2
percent_error = (accepted_area - trapAg)/accepted_area * 100

# print your result and the expected answer in a formatted print statement
print(f'The area under the gaussian found using the trap function is {trapAg:.5f}')
print(f'The percent error is {percent_error:.2f}% when compared to the actual answer of {accepted_area:.5f}')
```
We then use the same built in packages to find the area under a Gaussian curve once more. This gives us an area of 0.95450 once more just like when we used the "mygauss" function with the range -2*sigma, 2*sigma. This answer comes with a percent error of 4.55% when compared to the actual answer of 1.00000.

### Part 5: Calculating Area Using Monte Carlo
```python
# your monte carlo function here
def mcintegrate(visualize=False):
  xrandom = np.random.uniform(low = -2, high = 2, size = 10000)
  yrandom = np.random.uniform(low = 0, high = 2, size = 10000)
  x = np.linspace(-2, 2, 10000)
  y = mycircle(x)
  yran = mycircle(xrandom)
  areatotal = 0
  for i in range(1, len(x)):
    area = 0.5 * ((y[i] + y[i-1]) * (x[i] - x[i-1]))
    areatotal = areatotal + area
  if visualize == True:
    plt.plot(x, y, color = 'black', label = 'function', linewidth = '5')
    plt.scatter(xrandom[yrandom < yran], yrandom[yrandom < yran], color = 'blue', label = 'good')
    plt.scatter(xrandom[yrandom > yran], yrandom[yrandom > yran], color = 'red', label = 'bad')
    plt.title(f'The area under the circle is {areatotal:.5f}')
    plt.xlabel('x')
    plt.ylabel('y')
    plt.legend()
    plt.show()
  return
```
Finally, we test one last method being that of the Monte Carlo method, this uses random generation of points which we can then assign a color to based on whether they are above or below the curve allowing us to sketch out a correct curve to visualize.

```python
# your code to calculate the area of a half circle using monte carlo
mcintegrate(visualize=True)
```
![image](https://github.com/user-attachments/assets/931dbb2e-d827-451c-9cfd-7c5453625855)

The image above shows the Monte Carlo method in action as the red dots represent those above the curve while blue dots show points under the curve.
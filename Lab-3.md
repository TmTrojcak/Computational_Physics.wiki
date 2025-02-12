# Goals- 
Adapting the Euler Method for Integrating Ordinary Differential Equations

# Background-
* Ordinary Differential Equation - An ordinary differential equation (ODE) is a differential equation (DE) dependent on only a single independent variable.
* Taylor Expansion - The expansion of a function is an infinite sum of terms that are expressed in terms of the function's derivatives at a single point
* The Euler Method - A numerical technique used to approximate the solution to a differential equation by essentially "following the slope" of the derivative at each point.

# Overview- 
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.

### Function Warm Up
```python
# your function here
def my_mean_std(my_list):
  return np.mean(np.array(my_list)), np.std(np.array(my_list))

myvalues = np.random.normal(size=100,loc=100,scale=20)

# Feed the following array into your function
my_mean_std(myvalues)
# print out the mean and standard deviation using a formatted print statement
# to print two decimal places
print(f"Mean: {my_mean_std(myvalues)[0]:.2f}, Std: {my_mean_std(myvalues)[1]:.2f}")
```
To start off we reviewed function writing with a warm-up. We were tasked with making a function to get the mean and standard deviation of a list of values which is shown above.

### Initializing Variables
```python
# write function initialize here
def initialize(N0, tau, tmax, dt):
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```
To begin the central task of the lab we wrote a function to "initialize" the variables. This involved finding the number of steps for the function and creating a array full of zero's for the number of nuclei and time. This was to prepare the two to have a length equal to the steps to be appended later. We then set the first value of the number of nuclei to N0 to have a starting point.

```python
# write your calculate function here
def calculate(t, n_nuclei, dt, tau):
  for i in range(1, len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```
We then created a calculate function to find all of the measured values of specifically time and number of nuclei once the initial variables were defined. We do this by calculating the change in time at every point and change in number of nuclei at each point. This creates a slope which is built off of each previous point, all the way to a final point or time.

```python
# define initial values
N0 = 100
tau = 1
tmax = 5
dt = 0.05

# call initialize function
t, n_nuclei = initialize(N0, tau, tmax, dt)

# call your calculate function
calculate(t, n_nuclei, dt, tau)
```
We then defined the variables and ran the initialize function, pulling out t and n_nuclei to make sure they were defined variables outside of the initialize function.

```python
# plot the number of nuclei versus time using black squares
plt.plot(t, n_nuclei, 's', color='black')

# plot the analytic solution using a solid black line
plt.plot(t, N0*np.exp(-t/tau), color='red')

# Add Legend
plt.legend(['Euler', 'Analytic'])
# Label Axes
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
# Add Title
plt.title('Number of Nuclei vs. Time: Euler & Analytical')
```
![image](https://github.com/user-attachments/assets/3fd1d5e5-1c82-4773-8248-09d32146ad66)
Next we used the values that came from the calculate function and generated a plot which compared the actual values to those from the Euler's Method and our calculate function.

```python
##########################################################
## code to get number of nuclei and time for dt = 0.05 s
##########################################################

# initialize the arrays
dt = 0.05
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp05, np05 (time for dt=.05s, number for dt=.05s)
calculate(t, n_nuclei, dt, tau)
tp05 = t
np05 = n_nuclei

##########################################################
## code to get number of nuclei and time for dt = 0.2 s
##########################################################


# initialize the arrays
dt = 0.2
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp2, np2 (time for dt=.2s, number for dt=.2s)
calculate(t, n_nuclei, dt, tau)
tp2 = t
np2 = n_nuclei

##########################################################
## code to get number of nuclei and time for dt = 0.5 s
##########################################################


# initialize the arrays
dt = 0.5
t, n_nuclei = initialize(N0, tau, tmax, dt)
# call calculate, and save results to tp5, np5 (time for dt=.5s, number for dt=.5s)
calculate(t, n_nuclei, dt, tau)
tp5 = t
np5 = n_nuclei
```
Finally we changed dt to be equal to 0.05, 0.2, and 0.5 to be able to measure how the plots change as the number of steps decrease.

```python
# code to plot the 3 different results
plt.plot(tp05, np05, 's', color='green', label='dt = 0.05')
plt.plot(tp2, np2, 's', color='blue', label='dt = 0.2')
plt.plot(tp5, np5, 's', color='red', label='dt = 0.5')
# code to plot the analytic solution
plt.plot(t, N0*np.exp(-t/tau), color='black', label='Analytical')
# include a legend
plt.legend()
# label your axes
plt.xlabel('Time (s)')
plt.ylabel('Number of Nuclei')
# add a title
plt.title('Number of Nuclei vs. Time: 3 Eulers & Analytical')
```
![image](https://github.com/user-attachments/assets/8eab1b45-92fa-4bda-b1f0-5653a14e8afd)

As shown above, as the number of steps that the function takes to find values through Euler's Method decreases the curve created by those values gets further and further from the analytical line that the values should follow.


### Modeling Air Resistance with the Euler Method
```python
# your acceleration function here
def acceleration(P,m,v):
  return P/(m*v)

# initialize function here
def initialize(v0,tmax,dt):
  nsteps = int(tmax/dt)
  v = np.zeros(nsteps)
  t = np.zeros(nsteps)
  v[0] = v0
  return t,v

# your calculate function here
def calculate(t,v,dt,P,m):
  for i in range(1,len(t)):
    v[i] = v[i-1] + acceleration(P,m,v[i-1]) * dt
    t[i] = t[i-1] + dt
  return t,v
```
Through these function we are able to gain a powerful insight of how Euler's method can be used within functions, here we are beginning to model functions to model a cyclist on a road with no air resistance. 

```python
############################################################
# This is your main program that will call the functions.
############################################################


# define variables and initial conditions

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200

# call initialize and save output as t,v
t, v = initialize(v0,tmax,dt)
# call calculate, and save output as tnoair,vnoair
tnoair, vnoair = calculate(t,v,dt,P,m)

# plot velocity vs time with a line
# be sure to label the x and y axes
# include a legend and figure title
plt.plot(tnoair, vnoair)
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
plt.legend(["Velocity, No Air Res"])
plt.title("Velocity vs Time")
plt.show()
```
![image](https://github.com/user-attachments/assets/5ef03242-5a39-4297-990e-802edb777862)
We can see through here how through 2 uses of Euler's method a complex problem like this can be easily modeled.

```python
# your accel_resist function here
def accel_resist(P,m,v,B2):
  return (P/(m*v)) - (B2/m)*v**2

# your calculate_resist function
def calculate_resist(t,v,dt,P,m,B2):
  for i in range(1,len(t)):
    v[i] = v[i-1] + accel_resist(P,m,v[i-1],B2) * dt
    t[i] = t[i-1] + dt
  return t,v
```
Here again we can see Euler's method as we begin to create functions to model the cyclist with air resistance present this time.

```python
############################################################
# This is your main program that will call the functions.
############################################################

# set up variables

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33

# calculate B2
B2 = 0.5*C*rho*A

# call intialize from Part 1, save output as tnoair,vnoair
t, v = initialize(v0,tmax,dt)
# calculate the Euler method with no air resistance
# save output as tnoair, vnoair
tnoair, vnoair = calculate(t,v,dt,P,m)
# call intialize, save output as tair,vair
tair, vair = initialize(v0,tmax,dt)
# calculate the Euler method WITH air resistance
# save output as tair, vair
tair, vair = calculate_resist(tair,vair,dt,P,m,B2)

###############################################################
# PLOT YOUR RESULTS
###############################################################

# open a figure, and make your figure size (6,6)
plt.figure(figsize=(6,6))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair, vnoair, ls = 'solid')
# plot velocity with air resistance vs time with a dashed line
plt.plot(tair, vair, ls ='dashed')
# be sure to label the x and y axes
plt.xlabel("Time (s)")
plt.ylabel("Velocity (m/s)")
# include a legend and figure title
plt.legend(["Velocity, No Air Res", "Velocity, Air Res"])
plt.title("Velocity vs Time")
plt.show()
```
![image](https://github.com/user-attachments/assets/e1ebd145-6758-4dfe-b0af-1d6ffd9ca89f)
![image](https://github.com/user-attachments/assets/53420b50-286e-4a62-a870-57c6dae39777)

Finally, above shows the graph created using Euler's method as well as the expected plot and model of the problem. They are shown to be the exact same, vouching for the accuracy and further usefulness of Euler's Method.
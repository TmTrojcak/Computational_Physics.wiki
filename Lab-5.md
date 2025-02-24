# Goals-
The goal of this lab is to find other models rather than Euler's Method for modeling problems.

# Overview-

### Part 1: Visualize Data and Plot Solution for Simple Harmonic Oscillator
```python
# use astropy to read in your data file
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')

# code to plot your position vs time data here
plt.figure(figsize=(8,6))
plt.plot(time,position)
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.axhline(0, ls = '--', color ="k")
plt.show()
```
![image](https://github.com/user-attachments/assets/d5444010-643b-465a-88cd-158d304f3b94)
We start this lab by reading the data from a set and interpreting it as a plot for visualization.

```python
# values of period and amplitude from the graph

A = 0.043 # amplitude in m (Height of Peak)
T = 0.75 # period in sec (Peak to Peak)

# calculate omega
omega = 2*np.pi/T

# write a function to calculate the position of the SHO
# input = A, omega, phi, t
# return = position
def position_analytic(A,omega,phi,t):
  position = A*np.cos(omega*t + phi)
  return position

# enter your code to plot your data and analytic solution
# be sure to use your function
position_analytic = position_analytic(A, omega, 0.76, time)

plt.figure(figsize=(8,6))
plt.plot(time,position_analytic,label="Analytic")
plt.scatter(time,position,color='r',label="Euler")
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.axhline(0, ls = '--', color ="k")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/e2395373-e589-4ad0-a533-67e71d387ba4)
Next we use the formula for a harmonic oscillator, Acos(omega*t + phi), and trial and error to find phi (Phase Shift), A (Amplitude), and T (Period) to find omega which is 2pi/T. We Then measured our new plot with the old one to get it as close as possible, to have the data necessary for the next section.

### Part 2 - Model Motion with Euler Method
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k, m, x):
  """
  description: Calculates acceleration using Hooke's law

  parameters: Using initial values for k (Spring Constant), m (Mass), and x (Displacement)

  return: Acceleration
  """
  # your code here
  acceleration = -(k/m)*x
  return acceleration
```
```python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0, v0, tmax, dt):
  """
  description: Creates and initializes position array, velocity array, and time array

  parameters: Using initial values for x0 (Initial Position), v0 (Initial Velocity), tmax (Total Time), and dt (Time Step).

  return: Time Array, Position Array, and Velocity Array
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  time[0] = 0
  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
```
```python
# write your calculate function here
def calculate(time, x0, v0, k, m, dt):
  """
  description: Calculates position and velocity using Euler Method

  parameters: Using initial values for time, position, velocity, k (Spring Constant), m (Mass), and dt (Time Step).

  return: Time Array, Position Array, and Velocity Array
  """
  # your code here
  for i in range(1,len(time)):
    time[i] = time[i-1] + dt
    position[i] = position[i-1] + velocity[i-1]*dt
    velocity[i] = velocity[i-1] + acceleration(k, m, position[i-1])*dt
  return time, position, velocity
```
We start this next section creating several functions that use Euler's method to find the position and velocity at specific time as the function works.

```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = position[0]
vx0 = velocity[0]

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150
k = m*omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T

# call initialize
initialize(x0, vx0, tmax, dt)

# call calculate
calculate(time, x0, vx0, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time, position, label = 'Euler')
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.axhline(0, ls = '--', color ="k")


# overplot your analytic solution from Part 1

datatime = np.linspace(0,tmax,1000)
A = 0.043 # amplitude in m (Height of Peak)
T = 0.75 # period in sec (Peak to Peak)
omega = 2*np.pi/T


def position_analytic(A,omega,phi,t):
  position = A*np.cos(omega*t + phi)
  return position

position_analytic = position_analytic(A, omega, 0.76, datatime)

plt.plot(datatime, position_analytic, label="Analytic")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/2a057b5f-5786-4252-93ac-3766f8b8b2b5)
This shows the use of Euler's Method compared to the previous plot for modelling simple harmonic motion. As shown in the graph Euler's method may not be good for modelling these specific problems. 

```python
# Your plot of energy vs time here
energy = 0.5*m*velocity**2 + 0.5*k*position**2
plt.figure(figsize=(8,6))
plt.plot(time, energy)
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
```
![image](https://github.com/user-attachments/assets/574d379e-c4d1-44de-adef-8453d3e7faf8)

By plotting the the energy of the Euler method it can be seen that energy is increasing overtime which is not true with harmonic oscillators.

### Part 3 - Model Motion with the Euler-Cromer Method
```python
# your euler_cromer_calculate

def euler_cromer_calculate(time, x0, v0, k, m, dt):
  """
  description: Calculates position and velocity using Euler-Cromer Method

  parameters: Using initial values for time, position, velocity, k (Spring Constant), m (Mass), and dt (Time Step).

  return: Time Array, Position Array, and Velocity Array
  """
  for i in range(1,len(time)):
    time[i] = time[i-1] + dt
    velocity[i] = velocity[i-1] + acceleration(k, m, position[i-1])*dt
    position[i] = position[i-1] + velocity[i]*dt
  return time, position, velocity
```
With this section we rewrite the calculate function to use the Euler-Cromer Method instead, which uses v[i] instead of v[i-1].

```python
# copy your main function cell from above
# call euler_cromer_calculate instead of calculate

# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = position[0]
vx0 = velocity[0]

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.043
m = 0.150
k = m*omega**2

# Enter the period you determined from Part 1
T = 0.75
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = 5*T

# call initialize
initialize(x0, vx0, tmax, dt)

# call calculate
euler_cromer_calculate(time, x0, vx0, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize=(8,6))
plt.plot(time, position, label = 'Euler')
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.axhline(0, ls = '--', color ="k")


# overplot your analytic solution from Part 1

datatime = np.linspace(0,tmax,1000)
A = 0.043 # amplitude in m (Height of Peak)
T = 0.75 # period in sec (Peak to Peak)
omega = 2*np.pi/T


def position_analytic(A,omega,phi,t):
  position = A*np.cos(omega*t + phi)
  return position

position_analytic = position_analytic(A, omega, 0.76, datatime)

plt.plot(datatime, position_analytic, label="Analytic")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/1b868d74-eae1-4824-8519-c5e08156b48c)

As shown in the graph above the Euler-Cromer Method is far better for harmonic oscillators than Euler's Method.

```python
# copy your total energy vs time plot from above
# but plot the output from the Euler-Cromer solution here
energy = 0.5*m*velocity**2 + 0.5*k*position**2
plt.figure(figsize=(8,6))
plt.plot(time, energy)
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
```
![image](https://github.com/user-attachments/assets/16727165-8010-4da9-b0a2-cb11eae8eda6)
Redoing the process of plotting energy we can see that energy is now conserved as it should be.
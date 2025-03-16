# Goals-
The goal of this lab is to model the motion of a planet orbiting a star. We will start by modeling the Earth's motion around the Sun, but we write the code in such a way that it can be easily adapted to model other 2-body systems.

# Overview-

### Write the initialize function
```python
def initialize(x0, y0, v0x, v0y, tmax, dt):
  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  yarr = np.zeros(nsteps)
  vxarr = np.zeros(nsteps)
  vyarr = np.zeros(nsteps)
  xarr[0] = x0
  yarr[0] = y0
  vxarr[0] = v0x
  vyarr[0] = v0y
  return tarr, xarr, yarr, vxarr, vyarr
```
In order to start progressing on the main task of this lab we must first start with writing the functions, the first being the Initialize function which takes our variables and turns them into arrays of zeros with the same length that will be appended in the later functions.

### Distance Function
```python
def distance(x, y):
  r = np.sqrt(x**2 + y**2)
  return r
```
The next function to be written is the function which calculates the distance at each and every given x and y value.

### Calculate function
```python
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=True):

  for i in range(len(tarr)-1):
    tarr[i+1] = tarr[i] + dt
    if cromer:
      vxarr[i+1] = vxarr[i] - ((4*(np.pi)**2)*xarr[i])/(distance(xarr[i], yarr[i])**3)*dt
      vyarr[i+1] = vyarr[i] - ((4*(np.pi)**2)*yarr[i])/(distance(xarr[i], yarr[i])**3)*dt

      xarr[i+1] = xarr[i] + vxarr[i+1]*dt
      yarr[i+1] = yarr[i] + vyarr[i+1]*dt
    else:
      vxarr[i+1] = vxarr[i] - ((4*(np.pi)**2)*xarr[i-1])/(distance(xarr[i], yarr[i])**3)*dt
      vyarr[i+1] = vyarr[i] - ((4*(np.pi)**2)*yarr[i-1])/(distance(xarr[i], yarr[i])**3)*dt

      xarr[i+1] = xarr[i] + vxarr[i]*dt
      yarr[i+1] = yarr[i] + vyarr[i]*dt

  return tarr, xarr, yarr, vxarr, vyarr
```
The main function of this lab, as it is many, is the calculate function. This function uses a optional argument "cromer" which will distinct whether or not the function uses the Euler-Cromer or the Euler method to calculate and append the arrays. The function then returns completed arrays for time, positions, and velocities.

### Function to make plots
```python
def make_plots(tarr, xarr, yarr, vxarr, vyarr):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)
  plt.subplot(1,3,1)
  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,2)
  plt.plot(tarr, xarr, label='x')
  plt.plot(tarr, yarr, label='y')
  plt.plot(tarr, np.sqrt(xarr**2+yarr**2), label='r')
  plt.xlabel('Time (yr)')
  plt.ylabel('Position (AU)')
  plt.legend()

  plt.subplot(1,3,3)
  plt.plot(tarr, vxarr, label='vx')
  plt.plot(tarr, vyarr, label='vy')
  plt.plot(tarr, np.sqrt(vxarr**2+vyarr**2), label='v')
  plt.xlabel('Time (yr)')
  plt.ylabel('Velocity (AU/yr)')
  plt.legend()
  plt.show()
  return
```
The final function before working to call all of them with a main function  is a function that will make plots using the outputs from the calculate function.

### Definining the main function
```python
def main(x0, y0, v0x, v0y, tmax, dt, cromer=True):
  tarr, xarr, yarr, vxarr, vyarr = initialize(x0, y0, v0x, v0y, tmax, dt)

  tarr, xarr, yarr, vxarr, vyarr = calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer)

  make_plots(tarr, xarr, yarr, vxarr, vyarr)
  return
```
The main function is defined to call the initialize function first, next the calculate function, then it makes plots with the data from the calculate function called directly before.

### Run the Program
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.01 # time step in years


# call main
main(x0, y0, v0x, v0y, tmax, dt)
```
![image](https://github.com/user-attachments/assets/937ed10f-bfda-4b99-a934-39c824b5364c)

As shown in the images above the the orbit has a radius that fluctuates slightly as earth's orbit is not perfectly circular and the velocities change rapidly but always add to 2(pi) since that was what the initial velocity was set to.

### Modifying the initial values
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi + 1 # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01 # time step in years


# call main
main(x0, y0, v0x, v0y, tmax, dt)
```
![image](https://github.com/user-attachments/assets/ce68652b-8e8c-490a-8e3b-625b11f335d5)

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi - 1 # initial y velocity in AU/yr
tmax = 0.7 # time in years
dt = 0.01 # time step in years


# call main
main(x0, y0, v0x, v0y, tmax, dt)
```
![image](https://github.com/user-attachments/assets/f4376c66-8461-422f-81d1-bab392ecc90f)

```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 3 # time in years
dt = 0.01 # time step in years


# call main
main(x0, y0, v0x, v0y, tmax, dt)
```
![image](https://github.com/user-attachments/assets/66e27631-e104-4161-ad3e-a7521ce7aed1)

The above modifications can tell us a lot about how orbits work and the characteristics of orbits. The first two show how the increase or decrease of velocity can vastly change the radius and the overall shape of the orbit. The third is a showcase of how stable orbits are as even increasing the time that the orbit is plotted there is little to no visible change in the orbit at all.

### Euler vs. Euler-Cromer Method
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 4 # time in years
dt = 0.01 # time step in years


# call main
main(x0, y0, v0x, v0y, tmax, dt, cromer=False)
```
![image](https://github.com/user-attachments/assets/4a78749c-222c-468c-8992-0fa80f1a0fa9)

The final section of the lab shows the differences in using the Euler method compared to the Euler-Cromer method. Like with the simple harmonic oscillator the normal Euler method is not good at modelling orbits as unlike how it is meant to look, with the Euler method the orbit spirals out with an increasing radius.
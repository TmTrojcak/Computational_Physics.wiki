# Goals- 
The goal of this lab is to use the Euler method to model system that are changing with time.

# Overview-

### Warm-up Functions
```python
# your function here
def calculate_course_grade(grades, weights):
  total_grade = 0
  for i in range(len(grades)):
    total_grade += grades[i] * weights[i]
  return total_grade

# create a list of grades
gradelist = [85, 78, 88, 90, 84]

# create the list of weights
weightlist = [0.35, 0.15, 0.20, 0.10, 0.20]

# Feed the following array into your function
final_grade = calculate_course_grade(gradelist, weightlist)

# print out your course grade
# use a formatted print statement to print two decimal places
print(f"Final Course Grade: {final_grade}")
```
We begin this lab with a warm-up, creating a function to calculate the final grade based on how much sections are weighted and the grade that was achieved in those separate section.

### Air Resistance
```python
# calculate B2 here and save it as myB2
myB2 = 0.5*0.5*1.225*np.pi*(r**2)

# write your function to calculate the vertical acceleration
def calculate_vertical_acceleration(v, vy, m, B2=0):
  vert_accel = -(myB2/m)*v*vy + g
  return vert_accel

# write your function to calculate the horizontal acceleration
def calculate_horizontal_acceleration(v, vx, m, B2=0):
  horz_accel = -(myB2/m)*v*vx
  return horz_accel
```
We start the main task of the lab by defining several necessary functions such as the calculations for horizontal and vertical air resistance.

### Projectile Motion
```python
# Function to compute the coefficient of air resistance

# Main calculate function for Euler’s method
def calculate(m, r, v0, theta0_deg, dt=0.01):
    # Convert angle to radians
    theta = np.radians(theta0_deg)

    # Initial velocity components
    vx = v0 * np.cos(theta)
    vy = v0 * np.sin(theta)

    # Compute air resistance coefficient B2
    C = 0.5  # Drag coefficient
    rho = 1.225  # Air density (kg/m^3)
    B2 = myB2

    # Initialize lists
    x, y = [0], [0]  # Initial position
    vx_list, vy_list = [vx], [vy]
    t = 0.0

    # Store trajectory data
    x_vals = [x[0]]
    y_vals = [y[0]]
    vx_vals = [vx]
    vy_vals = [vy]

    # Euler time-stepping loop
    while y[-1] >= 0:  # Stop when cannonball hits ground
        v = np.sqrt(vx**2 + vy**2)  # Compute speed magnitude

        # Compute accelerations using helper functions
        ax = calculate_horizontal_acceleration(v, vx, m, B2)
        ay = calculate_vertical_acceleration(v, vy, m, B2)

        # Update velocity
        vx += ax * dt
        vy += ay * dt

        # Update position
        x.append(x[-1] + vx * dt)
        y.append(y[-1] + vy * dt)

        # Store updated velocities
        x_vals.append(x[-1])
        y_vals.append(y[-1])
        vx_list.append(vx)
        vy_list.append(vy)

    return x_vals, y_vals, vx_list, vy_list
```
The function above sets out to calculate the x and y positions at each step in the process all while it factors in the horizontal and vertical air resistances from before.

```python
# Call your function to run the calculation
m = 5  # Mass of cannonball (kg)
r = 1  # Radius of cannonball (m)
v0 = 200  # Initial velocity (m/s)
theta0_deg = 30  # Launch angle (degrees)
dt = 0.01  # Time step (seconds)

x_vals, y_vals, vx_vals, vy_vals = calculate(m, r, v0, theta0_deg, dt)

# Print sample results (first 5 values for verification)
print("X positions:", x_vals[:5])
print("Y positions:", y_vals[:5])
print("X velocities:", vx_vals[:5])
print("Y velocities:", vy_vals[:5])

# plot your results
plt.figure(figsize=(10, 5))
plt.plot(x_vals, y_vals, label="Cannonball Trajectory", color="b")
plt.xlabel("Distance (m)")
plt.ylabel("Height (m)")
plt.title("Projectile Motion with Air Resistance")
plt.legend()
plt.grid()
plt.show()
```
![image](https://github.com/user-attachments/assets/dc866513-34c2-4d51-b6e2-21467a97fbfa)
Above shows the graph for how a 2D object moves with a initial velocity at an angle of 30 degrees.

### Multiple Projectiles
```python
theta0_deg_values = np.arange(15, 90, 15)

plt.figure(figsize=(10, 5))

for theta0_deg in theta0_deg_values:
    x_vals, y_vals, _, _ = calculate(m, r, v0, theta0_deg, dt)
    plt.plot(x_vals, y_vals, label=f"Angle: {theta0_deg} degrees")

plt.xlabel("Distance (m)")
plt.ylabel("Height (m)")
plt.title("Projectile Motion with Air Resistance for Different Angles")
plt.legend()
plt.grid()
plt.show()
```
![image](https://github.com/user-attachments/assets/486828bc-11aa-4e21-b915-619801ab57e7)
The code and image above shows the trajectory the 2D object launched at different starting angles. With this the effect of air resistance can be properly observed as without it typically a launch of 45 would yield the maximum distance in the x direction but in the graph the object launched at 30 degrees actually travels further.

### Trajectory without Air Resistance
```python
# Set B2 to 0 and copy the data from the previous main cell
myB2 = 0

m = 5  # Mass of cannonball (kg)
r = 1  # Radius of cannonball (m)
v0 = 200  # Initial velocity (m/s)
theta0_deg = 30  # Launch angle (degrees)
dt = 0.01  # Time step (seconds)

x_vals, y_vals, vx_vals, vy_vals = calculate(m, r, v0, theta0_deg, dt)

# Print sample results (first 5 values for verification)
print("X positions:", x_vals[:5])
print("Y positions:", y_vals[:5])
print("X velocities:", vx_vals[:5])
print("Y velocities:", vy_vals[:5])

plt.figure(figsize=(10, 5))
plt.plot(x_vals, y_vals, label="Cannonball Trajectory", color="b")
plt.xlabel("Distance (m)")
plt.ylabel("Height (m)")
plt.title("Projectile Motion without Air Resistance")
plt.legend()
plt.grid()
plt.show()
```
![image](https://github.com/user-attachments/assets/bd64b4ea-9ee0-40ef-9464-26b2a821c7ef)
As shown in the plot above, making B2 = 0 completely removes any air resistance from the problem as that was the variable that controlled air resistance and removing air resistance removes the force of drag. Because of the lack of a drag force there is no force in the x direction to cause a the ball to slow.
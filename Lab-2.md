# Goals-
To introduce the basic plotting and visualization functions that we will use throughout the semester.

# Overview-

### Warm-up Functions
```python
# Print Modulo Functions
print(10 % 2)

print(9 % 2)
```
We start the lab by learning and using Modulo functions which output the remainder from a division problem.

```python
# Define Function
def oddeven(n):
  if type(n) != int:
    print('please enter an integer')
  elif n % 2 == 0:
    print('even steven')
  else:
    print("that's odd...")
```
We then use the Modulo in order to create a function that allows someone to input a number and receive information on whether the number is odd or even.

### Reading Data from a File and Plotting it
```python
!wget http://www-personal.umich.edu/~mejn/cp/data/stars.txt
```
The primary way to initially read a file is shown above, using "!wget" followed by a link allows you to import the data from the link into the Google colab notebook.

```python
star_data = np.loadtxt('stars.txt')
# set the first column equal to temp in Kelvin
temp = star_data[:,0]

# set the second column equal to magnitude
mag = star_data[:,1]

# Plot Figure
plt.figure(figsize=(7,6))

# Plot magnitude vs temperature
plt.plot(temp, mag, '*', color='blue', alpha=.2)
plt.title('temp vs mag')

# Set graphical limits
plt.xlim(0, 13000)
plt.ylim(-5, 20)

# Invert x and y axes
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()

# label x and y axes
plt.xlabel('temp')
plt.ylabel('mag')

# Add text to detect the groups of white dwarfs and giants using plt.text()
plt.text(9000, 12, 'white dwarfs')
plt.text(5000, 0, 'giants')
```
![image](https://github.com/user-attachments/assets/e2b3e841-8195-410b-b3db-0891546fce71)

```python
# Read Data
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt

# Define Variables
millikan = np.loadtxt('millikan.txt')
freq = millikan[:,0]
volt = millikan[:,1]
h = 6.62607015*10**-34
e = 1.6*10**-19
workfunc = (h/e)*freq - volt

# Plot the values
plt.plot(freq,volt, color = 'blue')
plt.xlabel('frequency')
plt.ylabel('voltage')
plt.title('millikan data')

#Find line of best fit
c = np.polyfit(freq,volt,1)
xline = np.linspace(min(freq),max(freq),100)
yline = np.polyval(c,xline)
plt.plot(xline,yline, color='red', linestyle='-.')
```
![image](https://github.com/user-attachments/assets/c467930a-ca83-4edd-9b6a-bc83669df545)

The code above shows how we were able to use the data from the given links and make plots using the data.

### Polar Plot
```python
# Create arrary of radial values and angles.
theta = np.linspace(0,2*np.pi,200)
rsin = np.sin(theta)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'},figsize=(6,6))

ax.plot(theta, rsin)

# Ploting cos()
rcos = np.cos(theta)
ax.plot(theta, rcos)

ax.set_rticks([0.25, .5, .75,1]) # Less radial ticks
ax.grid(True)

# Apply a legend to the graph
ax.legend(['sin','cos'])
```
![image](https://github.com/user-attachments/assets/ec34233e-64f1-4ec7-aef9-607eaab61821)

This is one of the plots that we created using polar coordinates showing how a graph of sin and cos looks like when plotted.

### Plotting Images
```python
from google.colab import files
uploaded = files.upload()
```
Using the command above, when running the code one would be able to select a box and choose an image from their computer to be imported into the Google colab.

```python
walt = image.imread("what-did-you-guys-think-of-walts-pro-skating-arc-v0-cnnuerh8n70e1.webp")

plt.imshow(walt)
```
![image](https://github.com/user-attachments/assets/baaa8f29-d015-4edc-831c-94886c274ec4)

Using this I was able to plot this very cool image of Byran Cranston as Walter White from popular tv series Breaking Bad riding a skateboard mid-jump.

### Histogram of Data
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values, color='gray')
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# Solid Vertical line showing Mean
plt.axvline(np.mean(gauss_values), color='cyan')

# Dashed Vertical lines showing Mean +/- Standard Deviation
plt.axvline(np.mean(gauss_values) + np.std(gauss_values), color='blue', linestyle='--')
plt.axvline(np.mean(gauss_values) - np.std(gauss_values), color='red', linestyle='--')
```
![image](https://github.com/user-attachments/assets/1c371a88-7fd7-4ab5-88d8-e4403516cd9d)

The plot above is another one we did which allowed us to show how a gaussian curve forms by plotting a histogram filled with randomly generated values. I then found the mean values and the mean +/- the standard deviation of the values.

### Multipanel Plots
```python
# Multipanel Plot
plt.figure(figsize=(12,6))

# First Panel
plt.subplot(2,2,1)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta, np.sin(theta))
plt.title('sin(theta)')

# Second Panel
plt.subplot(2,2,2)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta, np.cos(theta))
plt.title('cos(theta)')

# Third Panel
plt.subplot(2,2,3)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta, np.tan(theta))
plt.title('tan(theta)')

# Fourth Panel
plt.subplot(2,2,4)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta, np.sin(theta), color='blue')
plt.plot(theta, np.cos(theta), color='red')
plt.plot(theta, np.tan(theta), color='green')
plt.ylim(-5,5)
plt.legend(['sin','cos','tan'])
plt.title('all functions')
```
![image](https://github.com/user-attachments/assets/65c58170-64ca-4f55-903f-063eb86a28ff)

Above shows the code that introduced multipanel Plots using subplots to make multiple plots that appear adjacent to each other.

### 3D Plots
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title('3D Spiral')
```
![image](https://github.com/user-attachments/assets/5136a2b8-7e10-48b3-ae03-7699f1cdf6be)

The final point that was touched upon was how to make 3D Plots, using 3 variables instead of 2. The one above shows variable z as time with x and y depending on it, creating a spiral.
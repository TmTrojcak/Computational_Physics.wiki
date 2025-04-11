# Goals-
The goal of this lab is to analyze the seismic data taken in Mexico City at the time of the earthquake in 1985. We will compute the Fourier transform to determine the dominant frequencies in the surface waves. We will compare these frequencies to the natural frequencies of buildings so that we can understand why the 6-15 story buildings were so badly damaged.

# Overview-

### Part 1: Earthquakes from 1984-1986
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv

# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```
We begin this lab in Part 1, starting off by using !wget and astropy to read and initialize the data.

```python
# your code here
plt.figure(figsize=(10,5))
plt.scatter(equakes['longitude'], equakes['latitude'], c=equakes['mag'])
plt.xlabel('longitude')
plt.ylabel('latitude')
plt.title('Earthquakes from 1984-1986')
plt.colorbar()
```
![image](https://github.com/user-attachments/assets/3f479f49-8336-4f64-9435-61046bf0ef57)
From the plot itself you can barely make-out where the continents are supposed to be and with that, it can be inferred that most earthquakes are positioned along mostly coasts.

```python
# plot histogram of magnitudes
mybins = np.arange(2,9,0.5)
plt.hist(equakes['mag'], bins=mybins)
plt.yscale('log')
plt.xlabel('magnitude')
plt.ylabel('number of earthquakes')
plt.title('Earthquakes from 1984-1986')

# calculate percentage of earthquakes with mag > 8
percentage = (len(equakes[equakes['mag'] > 8])/len(equakes))*100
print(f'Percentage of earthquakes with magnitude > 8: {percentage:.2f}%')
```
![image](https://github.com/user-attachments/assets/c0b2b469-e53c-4f00-9186-a2abd037752e)

The plot above shows a histogram of the amount of earthquakes of specific magnitudes. We can also see using the graph that the amount of earthquakes around magnitude 8 is very small.

### Part 2: Analyze the Seismic Waves
```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv

# your code to read in the file use Table.read
mex = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
```
We start Part 2 by using !wget and astropy to read and initialize the data just like we did in Part 1.

```python
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.figure(figsize=(10,5))

plt.subplot(3,1,1)
plt.plot(mex['time'], mex['accel'])
plt.xlabel('time')
plt.ylabel('acceleration (cm/s**2)')
plt.title('Time Series Data')

plt.subplot(3,1,2)
plt.plot(mex['time'], mex['vel'])
plt.xlabel('time')
plt.ylabel('velocity (cm/s)')

plt.subplot(3,1,3)
plt.plot(mex['time'], mex['displ'])
plt.xlabel('time')
plt.ylabel('displacement (cm)')
```
![image](https://github.com/user-attachments/assets/321f64fb-acfd-42c1-a790-66f85a523da4)

Next we plot the new data for this part into 3 separate plots of acceleration, velocity, and position vs time. By looking at the plot itself we can see a spike in all of their amplitudes starting at about 25 seconds and stopping at about 75 seconds.

```python
# your code to calculate fft here
N = len(mex['time'])
dt = mex['time'][1] - mex['time'][0]
frequencies = np.fft.rfftfreq(N, d=dt)
accel_fft = np.fft.rfft(mex['accel'])
vel_fft = np.fft.rfft(mex['vel'])
displ_fft = np.fft.rfft(mex['displ'])

plt.figure(figsize=(10,5))

plt.subplot(3,1,1)
plt.plot(frequencies, np.abs(accel_fft))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum')

plt.subplot(3,1,2)
plt.plot(frequencies, np.abs(vel_fft))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')

plt.subplot(3,1,3)
plt.plot(frequencies, np.abs(displ_fft))
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
```
![image](https://github.com/user-attachments/assets/e769ad5b-6366-4970-b1b4-465765d0903d)

Above we can visualize the Fourier transform of the previous plot with acceleration on top, velocity in the middle, and position at the bottom.

```python
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize=(10,5))
xmin = 0
xmax = 1

plt.subplot(3,1,1)
plt.plot(frequencies[0:N//2+1], np.abs(accel_fft))
plt.xlim(xmin, xmax)
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
plt.title('Fourier Spectrum')

plt.subplot(3,1,2)
plt.plot(frequencies[0:N//2+1], np.abs(vel_fft))
plt.xlim(xmin, xmax)
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')

plt.subplot(3,1,3)
plt.plot(frequencies[0:N//2+1], np.abs(displ_fft))
plt.xlim(xmin, xmax)
plt.xlabel('frequency (Hz)')
plt.ylabel('amplitude')
```
![image](https://github.com/user-attachments/assets/9465dc07-26b9-4bc5-8162-51a3ea298092)

The code and plot above shows the same graph from before, zoomed-in on the peaks. This helps us see the exact frequency of the quakes which looks to be somewhere from 0.35 hertz to 0.55 hertz.

### Part 3: Recommending Changes in Construction Practices
![image](https://github.com/user-attachments/assets/20385a10-67f4-487e-bc54-dc615935cac7)

As shown in the image above, we can use the frequency from Part 2 and plug them into these equations. By doing this calculation we can see the height that buildings are the most vulnerable to earthquakes. Based on the formula above if another earthquake of a magnitude equal to the data hit Mexico city then buildings around the size of 16-20 stories would resonate the most.

The use of these formulas above along with the knowledge of what frequency resonates through the ground during an earthquake can help to avoid making buildings that are susceptible to collapse.
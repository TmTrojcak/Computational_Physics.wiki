# Goals-
The goal of the lab is to develop some intuition for Fourier transforms.

# Overview-

## Lab 08: Part 1

### Part 1: Summing cosine functions
```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)

# set up the three cosine curves
w = np.array([np.pi,2*np.pi,4*np.pi])
A = np.array([0.5,1,0.75])
phi = np.array([np.pi/2,np.pi,3*np.pi/2])

# create your graph here
def f(t,w,A,phi):
  f = A*np.cos(w*t+phi)
  return f

plt.plot(t,f(t,w[0],A[0],phi[0]),label='cos(0)')

plt.plot(t,f(t,w[1],A[1],phi[1]),label='cos(1)')

plt.plot(t,f(t,w[2],A[2],phi[2]),label='cos(2)')

plt.legend()
plt.xlabel('t')
plt.ylabel('f(t)')
plt.grid()
```
![image](https://github.com/user-attachments/assets/99eeef41-f595-4b7b-9caf-334e9dd274f9)

The first step to understanding Fourier Transformations is to set up the use of it. We can do this by creating multiple different cosine waves and eventually adding them together. We can then use that new combined wave and find the individual frequencies of the initial cosine waves using a Fourier Transformations.

### Part 2: Compute the Fourier Transform of Your Summed Wave
```python
# sum waves
sumwave = f(t,w[0],A[0],phi[0]) + f(t,w[1],A[1],phi[1]) + f(t,w[2],A[2],phi[2])

# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(sumwave)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n = len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()

plt.figure(figsize=(10,5))
plt.plot(freq,power)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()
```
![image](https://github.com/user-attachments/assets/c6acd26c-e77b-49ff-95a7-482c2705db50)

When we add the 3 previously created cosine waves we can make a new sumwave. Using this wave we can apply the built in Fourier Transform function and make a plot of what it looks like. We plot it using the frequency and power of the transformed wave, this is a plot where you can observe the frequencies of the individual cosine waves that make up the sumwave.

```python
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t

plt.figure(figsize=(10,5))
plt.plot(t,Yinv, label='Yinv')
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()

# overplot sumwave vs t using a dashed line

plt.plot(t,sumwave,'--', c='orange', label='sumwave')
plt.legend()
```
![image](https://github.com/user-attachments/assets/b5560ba4-7074-47af-8d43-7b31b531b688)

We can then use the Inverse Fourier Transform function and plot it to come back to the original sumwave.

### Part 3: Analyzing the Periodicity in Sunspots
```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt

# code to read in file
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt('sunspots.txt',unpack=True)

# make your graph here
plt.figure(figsize=(10,5))
plt.plot(month,nspots)
plt.xlabel('month')
plt.ylabel('number of sunspots')
plt.grid()
```
![image](https://github.com/user-attachments/assets/c80ce16d-31c2-492c-b057-bb6ac832274e)

We start up Section 3 of this lab by downloading and setting up the data. We then plot the data in order to visualize it.

```python
# run np.fft.rfft on nspots
nspots_fft = np.fft.rfft(nspots)

# copy code from part 2 to convert the output of np.fft.rfft to power
power_n = np.abs(nspots_fft)

# calculate the corresponding frequencies using np.fft.rfftfreq
freq_n = np.fft.rfftfreq(len(nspots), d = month[1]-month[0])

# calculate the period corresponding to each frequency
period_n = 1/freq_n

# plot the power versus period, rather than versus frequency
plt.figure(figsize=(10,5))
plt.plot(period_n,power_n)
plt.xlabel('period')
plt.ylabel('power')
plt.grid()
```
![image](https://github.com/user-attachments/assets/af0a95c5-6304-4e15-bc99-6707a415c666)

We use our previous code of using Fourier Transformation and plotting the results to plot the Fourier Transform of the new sunspot data.

### Part 4: Build a square wave from cosine functions
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
sumwave = 0 # initialize sumwave
t = np.linspace(0, 4, 100)

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases

for i in range(1, 100, 2):
  # compute a new sine function
  f = a0*np.sin(w0*i*t)
  # plot the sine versus time
  plt.plot(t, f)
  # add the new function to the sum
  sumwave = sumwave + f
# plot the sumwave vs time
plt.plot(t,sumwave, label='sumwave')
plt.xlabel('t')
plt.ylabel('f(t)')
plt.legend()
plt.grid()
```
![image](https://github.com/user-attachments/assets/3506519a-6200-4f38-b098-ecaec94ad824)

We get more familiar with using Fourier Transforms by adding 50 sine waves together and making a sumwave and plotting it as well.

### Part 5: Analyzing Sound of Musical Instruments
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano, trumpet = np.loadtxt('piano.txt'), np.loadtxt('trumpet.txt')

# plot the waveforms
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(piano)
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()

plt.subplot(2,1,2)
plt.plot(trumpet)
plt.xlabel('time')
plt.ylabel('amplitude')
plt.grid()
```
![image](https://github.com/user-attachments/assets/f7e3ffa3-1b57-4ad7-bf75-3311f0529489)

```python
# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)

# set Ppiano to the absolute value of Ypiano
Ppiano = np.abs(Ypiano)

# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)

# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = np.abs(Ytrumpet)

# calculate the time array
t = np.arange(len(piano))/44100

# calculate dt
dt = t[1]-t[0]

# calculate the frequency array
freq = np.fft.rfftfreq(len(piano), d = dt)

# convert the output from rfft to a frequency spectrum
freq_piano = np.fft.rfftfreq(len(piano), d = dt)
freq_trumpet = np.fft.rfftfreq(len(trumpet), d = dt)


# plot power vs frequency for piano
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(freq_piano, Ppiano)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()

# plot power vs frequency for trumpet
plt.subplot(2,1,2)
plt.plot(freq_trumpet, Ptrumpet)
plt.xlabel('frequency')
plt.ylabel('power')
plt.grid()
```
![image](https://github.com/user-attachments/assets/c502e54c-9d8b-47f6-8542-2b3e3b197ead)

We finish off the first part of Lab 8 by plotting the Waveform and the Fourier Transform of trumpet and piano sounds.

## Lab 08: Part 2

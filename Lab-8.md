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

### Part 1: Code Your Own FFT
```python
# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  # you can copy code from the slides
  N = len(y)
  c = np.zeros(N//2+1, dtype=complex)
  for n in range(N//2+1):
    for m in range(N):
      c[n] += y[m] * np.exp(-2j*np.pi*m*n/N)
  return c
```
We begin the second part of this lab by trying to gain a deeper understanding of the Fourier Transform function by trying to create our own function.

```python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i+1}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```
![image](https://github.com/user-attachments/assets/706e6611-5ba5-4eec-b70c-7b33834c6e5e)

We set up the testing of our new function by recreating the sumwave from the first part of this lab.

```python
# pass your y array into your dft function
c = dft(y)

# compare the output from your function with the output from np.fft.rfft
# plot the absolute value of the frequency spectrum for both
# plot your results using points

# np.fft.rfft function results
N = len(t)
dt = (t[1]-t[0])*(N-1)
frequency = np.fft.rfftfreq(N, d = dt)
Y = np.fft.rfft(sumwave)
powerY = np.abs(Y)

# dft function results
C = dft(sumwave)
powerC = np.abs(C)

# Plot results
plt.figure()
plt.plot(frequency, powerY, 'o', label = 'np.fft.rfft')
plt.plot(frequency, powerC, '.', label = 'dft')
plt.legend()
```
![image](https://github.com/user-attachments/assets/a4e3fa49-8a42-4a67-8f14-1c43ae1888a5)

We test our function and plot it using the sumwave alongside the built in function and we can observe how they achieve the same result, matching up to each other exactly.

```python
# time how long it takes the dft function to run
%time a = dft(sumwave)

# time how long it takes the fft fuction to run
%time b = np.fft.rfft(sumwave)
```
Next, we can then test the time it takes for each of these to run to see which is more effective. Even though our function accomplishes the same result we can see how it takes much longer to run at 9.77 ms while the built in function only takes 147 µs.

### Part 2: The Inverse Fourier Transform
```python
# your code here
Y = np.fft.rfft(sumwave)
Yinv = np.fft.irfft(Y)

# your plot here
plt.figure()
plt.plot(t, sumwave, label='original')
plt.plot(t, Yinv, 'ko', label='inverse fourier')
plt.legend()
```
![image](https://github.com/user-attachments/assets/b2edf53a-bd4b-4867-89ef-11db9cdd90ec)

Like in part 1 of this lab we can use the Inverse Fourier Transform to create a replica of the original sumwave.

### Part 3: Filter out noise from an audio signal
```python
# Your code here to construct input signal
t = np.linspace(0,4,100)

def freq1(t, f = 1, A = 1):
  freq1 = A*np.cos(2*np.pi*f*t)
  return freq1

def noise1(t, f = 10, A = 0.1):
  noise1 = A*np.cos(2*np.pi*f*t)
  return noise1

def noise2(t, f = 15, A = 0.15):
  noise2 = A*np.cos(2*np.pi*f*t)
  return noise2

sumwave2 = freq1(t) + noise1(t) + noise2(t)

# plot the input signal
plt.figure(figsize=(10,5))
plt.plot(t, sumwave2)
```
![image](https://github.com/user-attachments/assets/181222d4-0a5a-49b4-8348-7ba2a40ef6a3)

We can use the code above to create a simple wave and add other waves onto it with increased frequency and lowered amplitude to add noise onto that original simple wave.

```python
def filter_noise(y, t, fmax=1):
  # take the fft
  Y = np.fft.fft(y)
  # filter noise - any frequencies above fmax
  N = len(y)
  dt = t[1] - t[0]
  freq = np.fft.fftfreq(N, d=dt)

  Y[np.abs(freq) > fmax] = 0
  # take the ifft of the filtered wave
  yfiltered = np.fft.ifft(Y)

  # return results
  return yfiltered

# Test function
t = np.linspace(0,4,100)
yfiltered = filter_noise(sumwave2, t)

plt.figure(figsize=(10,5))
plt.plot(t, sumwave2, label = 'original signal')
plt.plot(t, yfiltered, label = 'filtered signal')
plt.legend()
plt.xlabel('time (s)')
plt.ylabel('amplitude')
```
![image](https://github.com/user-attachments/assets/8cd6b881-2756-40d1-b3bc-7ab5cd5c79ef)

We can then create a function in order to take a simple wave that has noise within it and filter out that noise to then get the original simple wave again.

### Part 4: Read in wav file and analyze it
```python
from IPython.display import Audio,display

#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

# Example of 1 of the audios
Audio(url=url)

samplerate, signal = wavfile.read('piano-C4.wav')
# here is an example of how to plot the violin data
N = len(signal)
T = 1/samplerate
t = N/samplerate # length of recording
t_array = np.arange(0,t,T)
plt.plot(t_array,signal)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
```
![image](https://github.com/user-attachments/assets/e0ce7655-c574-4de2-83c3-abf1d3e10089)

We then can plot the waveform of the .wav file to be able to visualize the sound within the audio.

```python
samplerate_p, signal_p = wavfile.read('piano-C4.wav')
samplerate_f, signal_f = wavfile.read('flute-C4.wav')
samplerate_t, signal_t = wavfile.read('trumpet-C4.wav')
samplerate_v, signal_v = wavfile.read('violin-C4.wav')

# plot the output from fft (plot power versus frequency) for all 4 instruments

plt.figure(figsize=(10,20))

# Plot Piano
plt.subplot(8,1,1)
Np = len(signal_p)
Tp = 1/samplerate_p
tp = Np/samplerate_p
t_arrayp = np.arange(0,tp,Tp)
plt.plot(t_arrayp,signal_p)
plt.title('Piano')
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

# fft Piano
Yp = np.fft.fft(signal_p)
frequencyp = np.fft.fftfreq(Np, d = Tp)
plt.subplot(8,1,2)
plt.plot(frequencyp[:Np//2+1],np.abs(Yp[:Np//2+1]))
plt.title('Piano_fft')
plt.xlabel("frequency (Hz)")
plt.xlim(-100,5000)
plt.ylabel("power")


# Plot Flute
plt.subplot(8,1,3)
Nf = len(signal_f)
Tf = 1/samplerate_f
tf = Nf/samplerate_f
t_arrayf = np.arange(0,tf,Tf)
plt.plot(t_arrayf,signal_f)
plt.title('Flute')
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

# fft Flute
Yf = np.fft.fft(signal_f)
frequencyf = np.fft.fftfreq(Nf, d = Tf)
plt.subplot(8,1,4)
plt.plot(frequencyf[:Nf//2+1],np.abs(Yf[:Nf//2+1]))
plt.title('Flute_fft')
plt.xlabel("frequency (Hz)")
plt.xlim(-100,5000)
plt.ylabel("power")

# Plot Trumpet
plt.subplot(8,1,5)
Nt = len(signal_t)
Tt = 1/samplerate_t
tt = Nt/samplerate_t
t_arrayt = np.arange(0,tt,Tt)
plt.plot(t_arrayt,signal_t)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

# fft Trumpet
Yt = np.fft.fft(signal_t)
frequencyt = np.fft.fftfreq(Nt, d = Tt)
plt.subplot(8,1,6)
plt.plot(frequencyt[:Nt//2+1],np.abs(Yt[:Nt//2+1]))
plt.title('Trumpet_fft')
plt.xlabel("frequency (Hz)")
plt.xlim(-100,5000)
plt.ylabel("power")

# Plot Violin
plt.subplot(8,1,7)
Nv = len(signal_v)
Tv = 1/samplerate_v
tv = Nv/samplerate_v
t_arrayv = np.arange(0,tv,Tv)
plt.plot(t_arrayv,signal_v)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

# fft Violin
Yv = np.fft.fft(signal_v)
frequencyv = np.fft.fftfreq(Nv, d = Tv)
plt.subplot(8,1,8)
plt.plot(frequencyv[:Nv//2+1],np.abs(Yv[:Nv//2+1]))
plt.title('Violin_fft')
plt.xlabel("frequency (Hz)")
plt.xlim(-100,5000)
plt.ylabel("power")

plt.tight_layout()
```
![image](https://github.com/user-attachments/assets/c9789d8d-fdd1-4295-b674-eae405525558)
![image](https://github.com/user-attachments/assets/0e5b5e80-110d-48d9-ac77-8019608baa8f)

Finally, we use the Fourier Transform code from earlier in the lab on all of the data from the .wav files and we then plotted the Fourier Transforms alongside the waveforms. This allowed us to visualize the individual frequencies of sound that made up the sounds of the instruments.


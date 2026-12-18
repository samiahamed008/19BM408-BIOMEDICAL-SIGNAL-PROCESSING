# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 14 PM" src="https://github.com/user-attachments/assets/79ae1b23-49bf-48ec-a98e-c60d7dd290b2" />


# OUTPUT GRAPH :

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 12 PM" src="https://github.com/user-attachments/assets/4667dbb0-5813-499c-8bf3-136715f59ebf" />

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 13 PM" src="https://github.com/user-attachments/assets/0d1e4771-123a-4121-96a0-8d7b14d072fc" />


# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.




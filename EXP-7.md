# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :

<img width="1600" height="900" alt="WhatsApp Image 2026-12-18 at 8 31 20 PM" src="https://github.com/user-attachments/assets/f9abc021-ff24-49dd-bf21-92810428e006" />

<img width="1600" height="900" alt="WhatsApp Image 2026-12-18 at 8 31 20 PM (1)" src="https://github.com/user-attachments/assets/23fca6bf-7b10-4d0c-b566-167c9d8d50fc" />


# OUTPUT GRAPH :

<img width="1600" height="900" alt="WhatsApp Image 2026-12-18 at 8 31 19 PM (3)" src="https://github.com/user-attachments/assets/009a86f8-1a49-4812-b4ac-0013412f0bc8" />


# RESULT :
The FIR filter was designed using Rectangular window.

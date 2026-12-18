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


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM" src="https://github.com/user-attachments/assets/d36aa263-aa90-4ec6-b02b-65fdb8d6f46a" />


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM (1)" src="https://github.com/user-attachments/assets/4b9014af-936a-44c0-822e-4df3869906ee" />


# OUTPUT GRAPH :


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM (2)" src="https://github.com/user-attachments/assets/ac6164ee-8506-472b-9643-6bb2232e93f2" />



# RESULT :
The FIR filter was designed using Rectangular window.

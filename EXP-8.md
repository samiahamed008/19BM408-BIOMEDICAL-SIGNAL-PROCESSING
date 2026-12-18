# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM" src="https://github.com/user-attachments/assets/91995a28-4674-4af3-972e-8c88ff4b7032" />

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM (1)" src="https://github.com/user-attachments/assets/55cd9c62-79ba-4d4e-b088-500262d66be2" />


# OUTPUT GRAPH :

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 21 PM (2)" src="https://github.com/user-attachments/assets/5a54b2a9-8fdf-4f94-93e6-dfe46f77a3f2" />


# RESULT :
The FIR filter was designed using Hamming window .


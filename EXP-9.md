# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 23 PM (1)" src="https://github.com/user-attachments/assets/59c94b34-c7a8-4add-a569-bdfbe7d94f84" />


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 24 PM" src="https://github.com/user-attachments/assets/b063ff8f-23b1-4923-b20d-3d5f4ef08845" />



# OUTPUT GRAPH :


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 23 PM (2)" src="https://github.com/user-attachments/assets/f6a6292a-4ae3-4a35-921e-01c4e1d0b301" />


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 23 PM (3)" src="https://github.com/user-attachments/assets/64a29e56-e75b-4d09-9b32-c3d19193f5e3" />


# RESULT :
The FIR filter was designed using Hanning window.

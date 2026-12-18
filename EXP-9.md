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

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM" src="https://github.com/user-attachments/assets/88d6f8ef-52c4-45e2-845d-36bc7af40e90" />

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 23 PM" src="https://github.com/user-attachments/assets/2c062b71-dc7a-4e8b-b9a3-96e600d020a6" />

# OUTPUT GRAPH :

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM (1)" src="https://github.com/user-attachments/assets/ab2dc89f-59fd-4808-a1be-d1340a747b8e" />

<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM (2)" src="https://github.com/user-attachments/assets/a6643348-907a-4469-9754-b16e9cf33dfb" />

# RESULT :
The FIR filter was designed using Hanning window.

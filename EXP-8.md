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


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM" src="https://github.com/user-attachments/assets/3cce07b3-950d-4b28-8716-baf55dc17c59" />


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 23 PM" src="https://github.com/user-attachments/assets/88899efc-5f81-40a2-82a3-8c5574644b87" />


# OUTPUT GRAPH :


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM (1)" src="https://github.com/user-attachments/assets/9b267f75-bf6c-463a-9c02-0f1e992e2e18" />


<img width="900" height="1600" alt="WhatsApp Image 2026-12-18 at 8 31 22 PM (2)" src="https://github.com/user-attachments/assets/fe379932-bef3-41ed-898f-6f1e505dde8e" />


# RESULT :
The FIR filter was designed using Hamming window .


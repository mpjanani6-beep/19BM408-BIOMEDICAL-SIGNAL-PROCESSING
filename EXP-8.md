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
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/1944dd04-2d2c-4689-8c1c-7459957b36ec" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/5b99bfc8-1b7f-4b69-aa57-76d0b51e0d9e" />



# OUTPUT GRAPH :
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/910af689-6388-4900-8098-6af3d54cfe62" />



# RESULT :
The FIR filter was designed using Hamming window .


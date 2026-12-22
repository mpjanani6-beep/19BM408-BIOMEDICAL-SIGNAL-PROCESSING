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

<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/125f6f19-8d86-4eb0-a5b3-e8ac3d0d3c92" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/1d89cbde-c5ab-4699-bcb5-a1b7c3a95834" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/c9553516-b181-4c75-a4b4-a50e754b8e8d" />


# OUTPUT GRAPH :
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/57ff6020-5fb2-4f63-9c33-eae47f57520d" />


# RESULT :
The FIR filter was designed using Hanning window.

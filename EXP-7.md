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
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/2aaaac73-471e-416a-bab7-54bfbfe4df85" />
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/f332cd9f-73d9-44ac-b6f9-b34dd8feaa31" />




# OUTPUT GRAPH :
<img width="899" height="1599" alt="image" src="https://github.com/user-attachments/assets/5721c1a2-58c8-41a6-a7f6-7536154ebc5e" />


# RESULT :
The FIR filter was designed using Rectangular window.

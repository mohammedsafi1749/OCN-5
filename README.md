# Exp No: 5 Free-Space Optical Communication (FSO) Implementation

## Aim: 
To implement and analyze a free space optical communication link using a laser/LED transmitter and photodiode/APD receiver.

## Apparatus/Software Required:
Python Colab

## Theory:
	FSO uses light beams to transmit data through free space instead of fiber.
	Performance depends on distance, alignment, and atmospheric attenuation.
	Received power decreases exponentially with distance.

## Formula:
Loss=10⋅〖log⁡〗_10 (P_in/P_out )

## 1 Setup the Transmitter
Info
Prepare the optical source for transmission.
	Use a Laser/LED source
	Mount it on an optical bench
	Ensure stable power supply

## 2 Align the Optical Path
Warning
Proper alignment ensures maximum received signal.
	Place transmitter and receiver in line of sight
	Adjust using lenses/mirrors if needed
	Minimize beam divergence

## 3 Connect the Receiver
Setup the photodiode/APD to detect the optical signal.
	Mount detector opposite to transmitter
	Connect to oscilloscope for signal observation
	Record received power

## 4 Measure Received Power
Collect data at different distances.
Loss = 10 log10(Pin / Pout)
	Vary distance (1 m, 5 m, 10 m, etc.)
	Note received power in µW
	Calculate link loss

## 5 Plot Graphs
Visualize performance of FSO link.
	Plot Received Power vs Distance
	Observe exponential decay trend
	Compare with theoretical model

## 6 Conclude Results
Success
Summarize findings of the experiment.
	Reliable communication up to ~10 m indoors
	Loss increases with distance
	Alignment critical for performance

---
## Python Code

```py

import numpy as np
import matplotlib.pyplot as plt
lambda_nm = 1550
lambda0 = 550
L = 2
V_range = np.linspace(0.1, 20, 100)
R_range = np.linspace(0, 50, 100)
def kruse_q(V):
    if V > 50:
        return 1.6
    elif V > 6:
        return 1.3
    else:
        return 0.585 * (V ** (1/3)) + 0.34
q_values = np.array([kruse_q(v) for v in V_range])
alpha = (3.91 / V_range) * ((lambda_nm / lambda0) ** (-q_values))
tau = 4.343 * alpha * L
A_rain = 1.076 * (R_range ** 0.67)
plt.figure(figsize=(8, 5))
plt.plot(V_range, tau)
plt.xlabel("Visibility (km)")
plt.ylabel("Atmospheric Attenuation (dB)")
plt.title("FSO Attenuation vs Visibility (Kruse Model)")
plt.grid()
plt.show()
plt.figure(figsize=(8, 5))
plt.plot(R_range, A_rain)
plt.xlabel("Rain Rate (mm/hr)")
plt.ylabel("Rain Attenuation (dB/km)")
plt.title("Rain Attenuation in FSO Link")
plt.grid()
plt.show()
lambda_range = np.linspace(800, 1600, 100)
tau_lambda = []
for lam in lambda_range:
    q = kruse_q(2)  # Fixed low visibility (fog)
    alpha_l = (3.91 / 2) * ((lam / lambda0) ** (-q))
    tau_l = 4.343 * alpha_l * L
    tau_lambda.append(tau_l)
plt.figure(figsize=(8, 5))
plt.plot(lambda_range, tau_lambda)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Attenuation (dB)")
plt.title("Attenuation vs Wavelength (Fog Condition)")
plt.grid()
plt.show()
```
---
## OUTPUT
<img width="695" height="470" alt="image" src="https://github.com/user-attachments/assets/730f4e99-0265-4832-bcec-a1ddc41ff446" />

<img width="686" height="470" alt="image" src="https://github.com/user-attachments/assets/dcabf57d-d4f7-4d50-9240-c6732432c003" />

<img width="687" height="470" alt="image" src="https://github.com/user-attachments/assets/79a564c7-4765-4e88-99e1-c1032e42f1dd" />

---  
## Result
The free-space optical communication link was successfully implemented and analyzed using Python simulation. The transmission of optical signals from the laser/LED transmitter to the photodiode/APD receiver was studied, and the effect of free-space propagation loss on received signal strength was observed.

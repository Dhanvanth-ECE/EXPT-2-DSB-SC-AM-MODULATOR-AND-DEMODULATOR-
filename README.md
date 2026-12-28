# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION

<img width="1600" height="830" alt="WhatsApp Image 2026-12-28 at 11 05 35 PM" src="https://github.com/user-attachments/assets/f69fff0e-8955-4ba0-a5e3-e04b6f0f08ef" />

<img width="1333" height="1600" alt="WhatsApp Image 2026-12-28 at 11 06 06 PM" src="https://github.com/user-attachments/assets/9eff8422-7d55-4d22-a186-01e165635585" />


# CALCULATION

<img width="1006" height="1600" alt="WhatsApp Image 2026-12-28 at 11 05 53 PM" src="https://github.com/user-attachments/assets/994d5a34-b1e2-4c0b-badd-d4ff06b2c97b" />


# MODEL GRAPH

<img width="1600" height="900" alt="WhatsApp Image 2026-12-28 at 11 01 06 PM (1)" src="https://github.com/user-attachments/assets/74948c83-8375-4446-8f21-ef6e116f375d" />


# MARK SPLIT UP

<img width="1600" height="834" alt="WhatsApp Image 2026-12-28 at 11 06 20 PM" src="https://github.com/user-attachments/assets/c5d8e7c1-b91d-4098-9ee9-ded871f2defe" />


# RESULT

Thus, the Double side band suppressed carrier DSB-SC signal was successfully generated using Scilab.

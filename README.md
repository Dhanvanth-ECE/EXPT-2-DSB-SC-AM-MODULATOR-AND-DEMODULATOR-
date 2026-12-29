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
<img width="814" height="1600" alt="WhatsApp Image 2026-12-29 at 12 29 15 PM" src="https://github.com/user-attachments/assets/fd92643a-6b15-46b7-ab36-9ec84bc64ce4" />


# CALCULATION
<img width="820" height="1572" alt="WhatsApp Image 2026-12-29 at 12 29 27 PM" src="https://github.com/user-attachments/assets/a7abed2c-aae7-4e9f-a513-351ba5e3543e" />
<img width="1230" height="1600" alt="WhatsApp Image 2026-12-29 at 12 29 43 PM" src="https://github.com/user-attachments/assets/f345df17-a650-4d6a-a965-dad96f011010" />


# MODEL GRAPH

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/89f9272f-9786-4fb0-893e-daa6ef68ae0b" />


# MARK SPLIT UP
<img width="1600" height="894" alt="WhatsApp Image 2026-12-29 at 12 30 05 PM" src="https://github.com/user-attachments/assets/42c177eb-90e2-4752-bd40-9a071861606d" />

# RESULT
<img width="1600" height="485" alt="WhatsApp Image 2026-12-29 at 12 30 14 PM" src="https://github.com/user-attachments/assets/634e3411-85b6-4429-82fc-fcaa9e66e7c1" />


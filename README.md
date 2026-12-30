# SIMULATION-OF-AUTOCORRELATION-AND-PSD-USING-SCILAB-1
AIM:

Write a program for Autocorrelation and PSD of signals in SCILAB and verify Wiener-Khinchin relation.

EQUIPMENTS Needed:

.Computer with i3 Processor

.SCI LAB

THEORY:

The Wiener-Khinchin theorem states that the power spectral density of a wide sense stationary random process is the Fourier transform of the corresponding autocorrelation function.

Algorithm:

1.Load or Define the Signal: Input your time-domain signal.

2.Compute Autocorrelation: Calculate the autocorrelation function of the signal.

3.Compute Power Spectral Density (PSD): Estimate the PSD of the signal, either directly using a method like Welch’s periodogram or by using the Fourier transform of the autocorrelation.

4.Plot Results: Visualize the autocorrelation function and PSD.

PROCEDURE:

Refer Algorithms and write code for the experiment.

Open SCILAB in System

Type your code in New Editor

Save the file

Execute the code

If any Error, correct it in code and execute again

Verify the generated waveform using Tabulation and Model Waveform

PROGRAM:
clc;
clear;
close;

t = 0:0.01:2*%pi;
x = 10*cos(3*t);

subplot(3,2,1);
plot(t,x);
xgrid();
title("Input Cosine Signal");
xlabel("Time");
ylabel("Amplitude");

au = xcorr(x,x);
subplot(3,2,2);
plot(au);
xgrid();
title("Auto-Correlation");
xlabel("Lag");
ylabel("Correlation");

v = fft(au);
subplot(3,2,3);
plot(abs(v));
xgrid();
title("FFT of Auto-Correlation");
xlabel("Frequency");
ylabel("Magnitude");

fw = fft(x);
subplot(3,2,4);
plot(abs(fw));
xgrid();
title("FFT of Input Signal");
xlabel("Frequency");
ylabel("Magnitude");

fw2 = (abs(fw)).^2;
subplot(3,2,5);
plot(fw2);
xgrid();
title("Power Spectral Density");
xlabel("Frequency");
ylabel("Power");


OUTPUT:
<img width="1597" height="1080" alt="WhatsApp Image 2026-12-29 at 8 05 04 PM" src="https://github.com/user-attachments/assets/1a7cfb3d-4932-4ad9-8f54-664b40941f56" />

MARK SPLIT-UP:
<img width="1600" height="321" alt="WhatsApp Image 2026-12-30 at 2 30 42 PM" src="https://github.com/user-attachments/assets/eeb5bd6d-e0ca-467a-905b-28ffdad527c9" />



RESULT:
Thus, autocorrelation and PSD are simulated using scilab software.

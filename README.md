# Digital-Signal-Processing--FIR-LOW-PASS-FILTER-DESIGN
## AIM:
To generate design of low pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Low Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
```
%Name : Altrin Ahas A 
%Register Number : 212223050004 
clc; % clear screen
clear all; % clear workspace
close all; % close all figure windows

wc=input('Enter the value of cut off frequency: ');
N=input('Enter the value of filter: ');

alpha=(N-1)/2;
eps=0.001;

% Low Pass Filter Coefficient

n=0:1:N-1;

hd=sin(wc*(n-alpha+eps))./(pi*(n-alpha+eps));
hd(alpha+1)=wc/pi;

% Blackman Window Sequence

n=0:1:N-1;

wh=0.42-0.5*cos((2*pi*n)/(N-1)) ...
   +0.08*cos((4*pi*n)/(N-1));

hn=hd.*wh;

% Plot the Low Pass Filter with Blackman Window

w=0:0.01:pi;

h=freqz(hn,1,w);

plot(w/pi,abs(h),'blue');
xlabel('Normalized Frequency');
ylabel('Magnitude');
title('Magnitude Spectrum of LPF using Blackman Window');
grid on;
```
## OUTPUT:
<img width="562" height="506" alt="dsp_exp_3" src="https://github.com/user-attachments/assets/10ccf3ea-fb52-41e9-b284-5a6c8f73f22e" />

## RESULT:
Thus, the design of Low Pass FIR digital filter using Blackman Window was performed and the magnitude spectrum was plotted. The output waveform was verified successfully.

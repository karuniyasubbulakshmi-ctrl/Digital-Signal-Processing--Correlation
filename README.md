# Digital-Signal-Processing--Correlation
## AIM:
To generate discrete auto correlation and cross correlation of signals using MATLAB.
## APPARATUS REQUIRED:
MATLAB R2012.
## ALGORITHM:
Step 1: Open matlab. Write the program.

Step 2: Read the input sequence 1 and input sequence 2 sequence.

Step 3: Perform auto correlation and cross correlation for both the sequences. 

Step 4: Plot the output sequence with x-label and y-label with suitable title.

Step 5: Terminate the program.


## PROGRAM: 
clc; % clear screen
clear all; % clear all
close all; % close all figure windows

% INPUT SIGNAL-1
a=input('enter the starting x(n)');
x=input('Enter the x(n) sequence');

n=a:1:length(x)+a-1;

figure(1)
stem(n,x)
xlabel('Time')
ylabel('Amplitude')
title('Input Signal-1')

% INPUT SIGNAL-2
b=input('enter the starting y(n)');
y=input('Enter the y(n) sequence');

m=input('enter the ending y(n)');

n1=b:1:length(y)+b-1;

figure(2)
stem(n1,y)
xlabel('Time')
ylabel('Amplitude')
title('Input signal-2')

% DISCRETE AUTO CORRELATED SIGNAL
out1=xcorr(x,x);

n2=a-m:1:length(out1)+a-m-1;

figure(3)
stem(n2,out1)
xlabel('Time')
ylabel('Amplitude')
title('Discrete auto correlated waveform')

% DISCRETE CROSS CORRELATED SIGNAL
Out2=xcorr(x,y);

n3=a-m:1:length(Out2)+a-m-1;

figure(4)
stem(n3,Out2)
xlabel('Time')
ylabel('Amplitude')
title('Discrete cross correlated waveform')
## OUTPUT:
INPUT SIGNAL-1
<img width="1913" height="1078" alt="Screenshot 2026-12-04 100944" src="https://github.com/user-attachments/assets/34f7ed29-c5ce-4ddb-9864-cbc2589c82f9" />
INPUT SIGNAL-2
<img width="1917" height="1078" alt="Screenshot 2026-12-04 101001" src="https://github.com/user-attachments/assets/8a337971-d6cb-4127-a619-fec2af4e14b8" />
DISCRETE AUTO CORRELATED WAVEFORM 
<img width="1917" height="1078" alt="Screenshot 2026-12-04 101016" src="https://github.com/user-attachments/assets/97a6eb8f-5e07-4bb4-a0a7-f1fcf6844549" />
DISCRETE CROSS CORRELATED WAVEFORM
<img width="1907" height="1077" alt="Screenshot 2026-12-04 101026" src="https://github.com/user-attachments/assets/a1a86393-aeb3-4f7b-9dcd-15f5d8ac79ee" />

## RESULT:
<img width="1599" height="483" alt="image" src="https://github.com/user-attachments/assets/e28ea607-1483-48fc-8bdc-67d1039d8c85" />


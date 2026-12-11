# Digital-Signal-Processing--FIR-HIGH-PASS-FILTER-DESIGN
## AIM:
To generate design of High pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the hIGH Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
clc; % clear screen 

clear all; % clear screen 

close all; % close all figure windows 

wc=input('enter the value of wc=');  

N=input('enter the value of N='); 

alpha=(N-1)/2;  

eps=0.001;  

%High Pass Filter Coefficient 

n=0:1:N-1;   

hd=(sin(pi*(n-alpha+eps))-sin((n-alpha+eps)*wc))./(pi*(n-alpha+eps)) 

%Blackman Window Sequence  

n=0:1:N-1;  

wh=0.42-0.5*cos((2*pi*n)/(N-1))+0.08*cos((4*pi*n)/(N-1)) 

hn=hd.*wh  

% Plot the High Pass Filter with Blackman Window Technique 

w=0:0.01:pi;  

h=freqz(hn,1,w); 

plot(w/pi,abs(h),'blue');

## OUTPUT:
<img width="1582" height="862" alt="image" src="https://github.com/user-attachments/assets/2d944a6a-e0ff-48d2-971c-052316ccb5eb" />


## RESULT:
<img width="1600" height="643" alt="image" src="https://github.com/user-attachments/assets/aa3a748c-fab6-4293-8855-0038361dc983" />


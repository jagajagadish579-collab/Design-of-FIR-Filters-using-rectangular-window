# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF LOW PASS FIR DIGITAL FILTER 

# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM 

clc;
clear;
close;

// Input values
M = input('Enter the Odd Filter Length = ');
Wc = input('Enter the Digital Cut off frequency = ');

// Centre value
alpha = (M - 1)/2;

// Ideal LPF impulse response
for n = 1:M
    if (n == alpha + 1) then
        hd(n) = Wc/%pi;
    else
        hd(n) = sin(Wc*((n-1)-alpha)) / (((n-1)-alpha)*%pi);
    end
end

// Rectangular Window
for n = 1:M
    W(n) = 1;
end

// Windowing process
h = hd .* W;

// Display filter coefficients
disp(h, 'Filter Coefficients are');

// Frequency response
[hzm, fr] = frmag(h, 256);

// Magnitude response
subplot(2,1,1);
plot(2*fr, hzm);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude');
title('Frequency Response of FIR LPF using Rectangular Window');

// Magnitude response in dB
hzm_dB = 20*log10(hzm);

subplot(2,1,2);
plot(2*fr, hzm_dB);
xlabel('Normalized Digital Frequency W');
ylabel('Magnitude in dB');
title('Frequency Response of FIR LPF using Rectangular Window');
# CALCULATION;
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1ab2c715-1fda-40ef-bb1e-f05811af2740" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/1bceca03-c150-40f2-a745-d66b61beffdf" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/f0252450-6c0d-4f7e-a512-25dea269f243" />
<img width="1536" height="1091" alt="image" src="https://github.com/user-attachments/assets/a4d70da8-39a3-4f15-944d-834fc59d5894" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/2eba2f5e-23d6-4e3a-86a0-e56582223981" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/64b7405e-147e-4460-a615-77d5b7124fbc" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/5fd5ed3a-46c2-41fc-8ce0-bfaf8fa2139e" />

# OUTPUT
<img width="752" height="662" alt="image" src="https://github.com/user-attachments/assets/c497d22a-cc08-420b-af26-e9d87785dee8" />

# RESULT
Thus design of low pass FIR digital filter waveforms were plotted and output was verified.



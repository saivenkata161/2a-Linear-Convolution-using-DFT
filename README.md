EXPT 2a: LINEAR CONVOLUTION-USING-DFT
#AIM
To perform and verify linear convolution operation of two given sequences using SCILAB.

#APPARATUS REQUIRED
PC installed with SCILAB

#PROGRAM:
LINEAR CONVOLUTION

clc; clear; x = [1 1 1 1]; h = [1 2 3 4]; m = length(x); n = length(h); a=0:1:m-1; b=0:1:n-1; subplot(3,1,1); plot2d3(a,x); xlabel('Time'); ylabel('Amplitude'); title('Graphical Representation of Input Signal X'); subplot(3,1,2); plot2d3(b,h); xlabel('Time'); ylabel('Amplitude'); title('Graphical Representation of Impulse Signal h'); for i = 1: n+m-1 conv_sum = 0; for j = 1:i if (((i-j+1) <= n)&(j <=m)) conv_sum = conv_sum + x(j)*h(i-j+1); end; y(i) = conv_sum; end; end; disp(y,'Convolution Sum using Direct Formula Method = ') subplot(3,1,3); plot2d3(y) title('Graphical Representation of output Signal y');





### CALCULATIONS:

<img width="811" height="1280" alt="image" src="https://github.com/user-attachments/assets/d077682b-bc39-420f-825c-9d9e4a57e11f" />

<img width="881" height="1280" alt="image" src="https://github.com/user-attachments/assets/d452bb15-b3d4-4f34-8f2c-06d5eac1beb6" />


### SAMPLE OUTPUT:


<img width="676" height="452" alt="image" src="https://github.com/user-attachments/assets/21bbb9a6-ea1e-497c-8907-0e40536ef852" />



RESULT:
Thus, the linear convolution of the two given sequences were performed and its result was verified.




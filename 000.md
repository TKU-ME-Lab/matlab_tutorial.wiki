 clc;clear; 
 for t = 0:0.1:4*pi
     k = [sin(t);cos(t)]
      y = 3*k(1)*t + 5*k(2); 
   plot(t,y,'k.')
   hold on;
 end
![00](https://github.com/TKU-ME-Lab/matlab_tutorial/blob/master/000000/HW2.jpg)
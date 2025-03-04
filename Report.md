# Lab 
***

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary
***



***
## Materials
***

•	A 330Ω resistor

•	An oscilloscope

•	A Computer running Arduino IDE

•	SparkFun Inventor’s kit

&nbsp; o	RedBoard

&nbsp; o	Photoresistor

&nbsp; o	An LED

&nbsp; o	A 10 kΩ potentiometers

&nbsp; o	A momentary button

&nbsp; o	Resistors: 10 kΩ


***
## Assembly Procedures
***
![20250220_145623](https://github.com/user-attachments/assets/80ae837e-4e65-45e1-b14d-66983d44be7f)
![20250220_143442](https://github.com/user-attachments/assets/ef9f782e-d7cd-409d-9127-90daf088d06e)


***
## Test Equipment
***

1.) Fluke 87 V DMM

2.) Power Supply

***
## Test Procedure and Results
***
![20250220_144321](https://github.com/user-attachments/assets/d70e2625-8bf1-456c-92da-ec89b4b787b1)
![20250220_150731](https://github.com/user-attachments/assets/7dcfa8f1-f0b2-4c22-87d7-7920d059c6fd)
![20250220_155418](https://github.com/user-attachments/assets/fd1d3333-3487-45cf-9051-80d2a4599de5)
![20250220_155621](https://github.com/user-attachments/assets/1dd60698-d97c-4953-895b-9403840bc07b)


***
## Discussion
***

__Part 1 Discussion Questions__

Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.

a.     What is the value of your delay now? 12 milliseconds

b.     What field may this “persistence of vision” play a greater role in? Anything with an LED light, especially photography, with frames per second

c.      Discuss this further in your lab report. … 


__Part 2 Discussion Questions__

a.     What is the difference between an analog and a digital signal?
An analog signal is continuous. A digital signal is made up of 1s and 0s, ons and offs.

b.     In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?
An analog clock that has its hands move smoothly around its face

c.      What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?
Changes based on the adjustment of the potentiometer. CCW reduces the serial monitor refresh rate but increases the blinking, and CW increases the refresh rate but decreases it blinking.

__Part 3 Discussion Questions__

a.     Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?
Based on the room brightness, the max value detected was 956 and the minimum value detected when covered with a black pen cap was 1. A photoresistor measures light and the code connects that value to the serial refresh rate.

__Part 4 Discussion Questions__

Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.
The signal has a wider pulse width or thinner based on the turning potentiometer. The LED was brighter as the top pulse width grew wider, and dimmer as the top pulse grew thinner.


***
## Conclusion
***

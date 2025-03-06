# Lab 

By: Zachary Lloyd, Andrew Meade, Z Uruakpa

***
## Summary

In this lab, we worked with the Arduino platform to control an LED using different input methods, including a potentiometer and a photoresistor. The goal was to learn how to program the RedBoard (Arduino UNO) using the Arduino IDE, explore analog-to-digital signal conversion, and understand Pulse Width Modulation (PWM) for controlling LED brightness. The lab was divided into four parts: blinking an LED, controlling the LED blink rate with a potentiometer, using a photoresistor to turn the LED on and off based on light levels, and dimming the LED using PWM.

In Part 1, we uploaded the basic "Blink" example code to the RedBoard and observed the LED blinking at a set delay. We then experimented with reducing the delay to explore the concept of persistence of vision. In Part 2, we replaced the fixed delay with a potentiometer to control the blink rate by reading analog values from the potentiometer and converting them into digital signals. Part 3 introduced a photoresistor to control the LED based on ambient light, simulating a night-light. Finally, in Part 4, we used PWM to dim the LED by mapping the potentiometer's analog input to a PWM output, allowing us to adjust the LED's brightness smoothly. Throughout the lab, we learned how to assemble circuits, write and modify code, and observe the behavior of the LED under different conditions.




***
## Materials

•	A 330Ω resistor

•	An oscilloscope

•	A Computer running Arduino IDE

•       Black pen cap

•	SparkFun Inventor’s kit

&nbsp; o	RedBoard

&nbsp; o	Photoresistor

&nbsp; o	An LED

&nbsp; o	A 10 kΩ potentiometers

&nbsp; o	A momentary button

&nbsp; o	Resistors: 10 kΩ


***
## Assembly Procedures
### Part 1

The circuits and the program was set up in alignment with 

<img src=https://github.com/user-attachments/assets/80ae837e-4e65-45e1-b14d-66983d44be7f width=25%>

*Image 1.* The circuit setup for Part 1, as depicted by Dr. Jarro on the whiteboard.

For part 1, we assembled a circuit with a 330 Ohm resistor and LED in series, connected to our RedBoard as shown. 
### Part 2

<img src=https://github.com/user-attachments/assets/ef9f782e-d7cd-409d-9127-90daf088d06e width=25%>

*Image 2.* The circuit setup for Part 2, as depicted by Dr. Jarro on the whiteboard

We kept our original circuit intact, while adding a potentiometer connected to power, ground and A0 on our RedBoard.

### Part 3

We replaced our potentiometer with a photoresistor in series with a 10k Ohm resistor.

### Part 4

We used the circuit as above, but witched our LED to be connected to a PWM pin on the RedBoard.

## Test Equipment
***

1.) Fluke 87 V DMM

2.) Oscilloscope

3.) Arduino IDE

***
## Test Procedure and Results
### Part 1
The first part of the lab required students to create a blinking LED code. We did this with a simple assembled circuit comprising of an LED and 330Ω resistor connected in series to ground and pin 13 (as shown in the image below)
We used our arduino uno program to run the example code 'Blink' and adjusted the delay in the code to a point where the light was still blinking but appeared to be constantly illuminated because of persistence of vision. After some trial and error, the value that gave the desired results was 12 millisecond delay. Any longer of a delay, and the LED would appear to be blinking visibly as we had gone beyond the rate for persistence of vision.

<img src=https://github.com/user-attachments/assets/d70e2625-8bf1-456c-92da-ec89b4b787b1 width=25%>

*Image 3.* Blinking LED
### Part 2
The second part of the lab used the same circuit schematic as Part 1 but required us to connect a potentiometer to the circuit. Our code was adjusted to accommodate and register the potentiometer to control the LED and our Baud Rate was confirmed to be 9600bps on the serial monitor as required from the lab instructions


<img src=https://github.com/user-attachments/assets/7dcfa8f1-f0b2-4c22-87d7-7920d059c6fd width=25%>

*Image 4.* Potentiometer controlled, LED turned off.

<img src=https://github.com/user-attachments/assets/fd1d3333-3487-45cf-9051-80d2a4599de5 width=25%>

*Image 5.* Potentiometer controlled, LED bright.

Below is our modified code used to operate the LED with the potentiometer:

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);


  // initialize digital pin LED_BUILTIN as an output:
  pinMode(LED_BUILTIN, OUTPUT);
}


// the loop function runs over and over again forever
void loop() {
  // Read the analog input on pin A0
  int sensorValue = analogRead(A0);


  // Print the potentiometer value to the Serial Monitor
  Serial.println(sensorValue);


  // Map the potentiometer value (0-1023) to a delay range (100 ms to 1000 ms)
  int blinkDelay = map(sensorValue, 0, 1023, 100, 1000);


  // Blink the LED with the delay set by the potentiometer
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(blinkDelay);                // wait for the mapped delay time
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(blinkDelay);                // wait for the mapped delay time
}


### Part 3
In part 3, we followed the lab instructions by "using the same program from part 2 and replacing the potentiometer with a photoresistor in series with a 10kΩ resistor."
We then attempted to find the minimum and maximum analog values given by the photoresistor by blocking it with different objects. We found that blocking the photoresistor with a black pen cap gave us our minimum value of 1 and leaving the photoresistor unobstructed gave us a maximum value of 956
Lastly, we adjusted our code using if else statements to turn the LED on only when brightness levels were low as sensed by the photoresistor, to simulate a night light. This was repeated and worked perfectly several times. Below is our modified "Night Light" Code:

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);


  // initialize digital pin LED_BUILTIN as an output:
  pinMode(LED_BUILTIN, OUTPUT);
}


// the loop function runs over and over again forever
void loop() {
  // Read the analog input on pin A0
  int sensorValue = analogRead(A0);


  // Print the potentiometer value to the Serial Monitor
  Serial.println(sensorValue);


  // Map the potentiometer value (0-1023) to a delay range (100 ms to 1000 ms)
  int blinkDelay = map(sensorValue, 0, 1023, 100, 1000);
  // initialize digital pin LED_BUILTIN as an output.


  if (blinkDelay<100)
  {
    digitalWrite(LED_BUILTIN, HIGH);
  }
  else
  {
   digitalWrite(LED_BUILTIN, LOW);
  }
}


### Part 4
Repeating the same circuit from part 2 and changing the LED pin to PWM capable on, our team was able to map voltage values from the potentiometer to values between 0 to 255 using the given function map. This allowed us to use the analog input of adjusting the potentiometer to convert to a digital PWM signal so we could smoothly raise and lower the brightness of the LED.
The team then went ahead to observe its signal using an oscilloscope with different adjusted brightness levels of the LED

<img src=https://github.com/user-attachments/assets/1dd60698-d97c-4953-895b-9403840bc07b width=25%>

*Image 6.* Oscilloscope reading the signal of the potentiometer, demonstrating the steps of PWM.

Below is our modified code for adjusting LED brightness with the potentiometer:

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);




  // initialize digital pin LED_BUILTIN as an output:
  pinMode(PIN6, OUTPUT);
}




// the loop function runs over and over again forever
void loop() {
  // Read the analog input on pin A0
  int sensorValue = analogRead(A0);




  // Print the potentiometer value to the Serial Monitor
  Serial.println(sensorValue);




  // Map the potentiometer value (0-1023) to a delay range (100 ms to 1000 ms)
  int blinkDelay = map(sensorValue, 0, 1023, 0, 255);




analogWrite(PIN6, blinkDelay);
}



***
## Discussion




***
__Part 1 Discussion Questions__

Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.

a.     What is the value of your delay now? 12 milliseconds

b.     What field may this “persistence of vision” play a greater role in? Anything with an LED light display or something that uses a porjector, especially films, with frames per second, as well as computer displays, for example with framerates being considered an important aspect of video game graphics.



***
__Part 2 Discussion Questions__
***

a.     What is the difference between an analog and a digital signal?
An analog signal is continuous. A digital signal is made up of discrete values such as 1s and 0s, ons and offs, etc.

b.     In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?
Examples of analog signals include an analog clock that has its hands move smoothly around its face, a thermometer reading temperature values in a room, film photography capturing lighting and colors on film to be developed, and old telephone lines that carried analog signals with distortions and noise before they were transitioned to digital lines.
Two states that can be conveyed by a digital signal are on or off, 1 or 0, and this can be used to encode information using pulse width modulation, as well as binary code. These signals are much less susceptible to noise interference and degradation.

c.      What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?
We found it changes based on the adjustment of the potentiometer. CCW reduces the serial monitor refresh rate but increases the blinking, and CW increases the refresh rate but decreases it blinking.

***
__Part 3 Discussion Questions__
***

a.     Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?
There was a slight delay, as the photoresistor had a period of ramping up values from low brightness to high brightness when exposed to light, and this combined with processing time for the Arduino IDE gave us a very slight pause that was noticeable but still very fast. The same was true for decreasing brightness. Possibly if we had tweaked the range where it would  respond to the changes in values we could have better figured out how much the photoresistor was causing a delay.

***
__Part 4 Discussion Questions__


***

Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.
The signal has a wider pulse width or thinner based on the turning potentiometer. The LED was brighter as the top pulse width grew wider, and dimmer as the top pulse grew thinner.


***
## Conclusion

This lab helped us understand several key concepts in working with microcontrollers and electronics. First, we learned how to use the Arduino IDE to write and upload code to the RedBoard, as well as how to use the serial monitor to debug and observe analog input values. The lab also clarified the difference between analog and digital signals—analog signals, like those from the potentiometer and photoresistor, have a continuous range of values, while digital signals are discrete (on/off). By converting analog inputs to digital outputs, we were able to control the LED in various ways, such as adjusting its blink rate or brightness.

One of the most interesting parts of the lab was using PWM to dim the LED. By mapping the potentiometer's analog input (0–1023) to a PWM output (0–255), we could control the LED's brightness smoothly. This demonstrated how digital systems can simulate analog behavior. Additionally, working with the photoresistor showed how sensors can interact with the environment, as the LED turned on automatically in low light. Overall, this lab gave us a better understanding of how to use the Arduino platform to build and control circuits, and it highlighted the importance of combining hardware and software to achieve specific outcomes.



***

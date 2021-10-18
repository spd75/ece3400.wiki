# Summary
For lab 2, we worked on a few more niche features for our robot. By the end of the course, our robot will have to find "treasures" throughout the maze, that are simply lights displayed at different frequencies.  The robot will have to be able to detect these frequencies and report the frequency back to the base station, where the it will be displayed on a 7-segment display.

So, for this lab, we worked on:
- Adding functionality for the robot to be able to accurately detect frequencies of light
- Wiring the 7 segment display to display any number we wanted

For the first part of the lab, we added three photo transistors for the robot to be able to detect the light.  For this part of the lab, we needed:
- Three phototransistors
- IR LED
- Three 2kOhm resistors
- Signal Generator
- Oscilloscope

We placed a phototransistor on the front and sides of the robot.  Each phototransistor was connected to an analog pin and resistor.  This is shown in the diagram below.

[[https://github.com/spd75/ece3400/blob/main/IMG_0923.png]]

To test our robot's ability to accurately detect light, we also built a simple LED circuit to emulate the treasure.  We used the signal generator to send a 1kHz signal to the LED to generate the light.  We were then able to verify that the phototransistors were working by accurately displaying its readings to the Arduino serial monitor.

[[https://github.com/spd75/ece3400/blob/main/IMG_0920.png]]

For the second part of the lab, we successfully wired our 7-segment display.  For this part, we needed:
- 7 segment display
- Shifter
- 4 transistors
- 4 4.6kOhm resistors
- 8 330 Ohm resistors

We spent most of our time wiring everything and debugging. Once we got the wiring correct, we ran the code and successfully displayed 0000 and then 2468 on the display.

# More Photos

[[https://github.com/spd75/ece3400/blob/main/IMG_0922.png]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0925.png]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0926.jpeg]]



# Summary

For lab 1, we began working on our robot. Our goal for lab 1 was to make the robot move effectively and be able to detect when it needs to turn.  In other words, we wanted the robot to move forward until it senses a barrier. Once it detects a barrier, it uses its side sensors to determine whether it should move to the right, left, or turn around.  We gathered the materials listed below to construct our robot:
- Arduino Nano Every
- 2 Servo Motors
- 3 Ultrasonic Sensors
- 2 side wheels and a front-bearing wheel
- Breadboard
- Batteries
- Wires

We began by building the base of the robot.  We added the batteries where they belonged and attached the breadboard on top of the robot's base using velcro. We then connected the servo motors and wheels to the sides of the robot and connected its front bearing wheel. After this, we connected the Arduino Nano Every to the breadboard and began connecting the motors to the Arduino using wires.

In the first part, we programmed the Arduino Nano Every to rotate the servo motors, which allowed the robot to move forward. We added code to make it turn 90 degrees to the right, 90 degrees to the left, do a 180 turn, 270 degrees to the left, 270 degrees to the right, and do a 360 degree turn.

In the second part of this lab, we added ultrasonic sensors to the front and sides of the breadboard. Once we were able to complete the wiring for this section, we wrote code and verified the ultrasonic sensors worked using the serial monitor. The serial monitor printed the distances of objects placed in front of the sensor. After we got this working, we began combining what we did in the first part and used the readings from the ultrasonic sensors to direct the robot where to move. Programming this part took a while - our logic was to make the robot move forward until the front ultrasonic sensor reading was below a certain threshold (i.e. 10cm). Once it gets below that threshold, it uses its other sensors and determines whether the left sensor reading or the right sensor reading is significantly greater than the other. If the right sensor reading is significantly larger, it turns to the right, and if the left sensor reading is significantly larger, it turns to the left.  If they are relatively the same, the robot does a 180 degree turn.

We had difficulties programming for the last part because some of our hardware may be defective.  Every few intervals, our front servo monitor reads a very low number, no matter how far it is from a nearby object. To prevent our robot from turning, we employed the following techniques in our code:
- We added a counter for the robot's front sensor to be below a threshold a certain number of times in a row before it turns.
- We added a "stoppage time" for the robot to stop and think when its about to turn. When our robot is about to turn, it gathers about 10-15 readings from all of its sensors to verify it is making the correct decision
- We implemented a "keep moving forward" mode for our "stoppage time" in case the robot falsely thinks it needs to turn.  

After we implemented the code, our robot was able to successfully complete the sample maze provided in lab 1. Overall, I think this lab went great, and I am excited to keep working for lab 2! 

# Photos
[[https://github.com/spd75/ece3400/blob/main/IMG_0907.PNG]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0906.PNG]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0902.PNG]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0903.PNG]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0905.PNG]]


# Video of Working Robot
(File was too large to be embedded) - https://youtu.be/hTH1iRYtUkw

# Serial Monitor Outputs
[[https://github.com/spd75/ece3400/blob/main/IMG_0909.JPG]]

[[https://github.com/spd75/ece3400/blob/main/IMG_0908.JPG]]
# Project Summary

The overall goal of this project was to control the volume of both left and right audio signals going to a set of headphones based on input from a bluetooth chip. For this project, the bluetooth device that I used is the Adafruit Bluefruit LE Sheild, which comes with many helpful libraries and an app to connect with Android and Apple devices. Using this device, I sent controller data from my phone which indicated how the audio data should be manipulated to my Arduino. Then, once the controller data was received, the Arduino then sent data to two digital potentiometers (one for left audio and one for right), which then adjusted the volumes of the input signals, which in this case was just a simple tone from the Arduino. The final product is shown below, and the diagram which increases clarity is below and will be talked about in more details on the specific page.


[[https://github.com/neisertb/ECE387Midterm/blob/master/IMG_3535.JPG]]
[[https://github.com/neisertb/ECE387Midterm/blob/master/Screen%20Shot%202017-03-16%20at%203.40.31%20PM.png]]
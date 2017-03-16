# Where to buy?

I bought my digital potentiometers from [this](https://www.sparkfun.com/products/10613) link on SparkFun. 

# How do they work?

These chips actually require some knowledge on how they work, so I will go over what to connect each pin to. 

[[https://github.com/neisertb/ECE387Midterm/blob/master/Screen%20Shot%202017-03-16%20at%202.53.03%20PM.png]]

Pin 1 is the Control Select pin for the chip. This is needed when a master processor is talking to many slaves using the same SPI bus, so when this pin is set to LOW, it reads the input, but when it is set to HIGH, it ignores any input. The input that the CS pin controls for this chip is the SPI input telling what resistance from levels 0-127 it needs to apply to the signal passing through.

Pin 2 is the Clock which is very necessary in SPI communication, because without the proper timing, the chip won't function as it should. There is a dedicated pin on the Arduino for MOSI (Master Out Slave In) SPI, and it is pin 13.

Pin 3 is the SDI pin which receives the data from the Arduino telling the chip to have a resistance from 0-127 for the signal passing through. Arduino has a dedicated chip for SPI which is pin 11.

Pin 4 is connected to the ground

Pin 5 is connected to the positive voltage (5V)

Pin 6 is connected to the lower voltage reference, which in this case is ground since we are comparing the input signal to ground.

Pin 7 is the output of the chip, which is the signal after being modified by the added resistance.

Pin 8 is the input signal, which in this case is from the Arduino using the tone() function. Using the tones is just for demonstrations, and actual audio signals, like music, can be passed through with no affect on quality, just volume.


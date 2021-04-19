# description of JEncoder

All of the encoder reading classes have a common set of functions for interfacing with them.





## JEncoderAS5048B.h

Communicates with this absolute encoder (over I2C). The encoder provides angle measurements not just relative rotation, but has to be continuously polled and needs additional code to count revolutions (since it doesn't work with interrupts)

### wiring to this encoder


## JEncoderAttachInterruptPWMAbsolute.h
reads PWM signal from absolute encoder

### pwmSettings struct

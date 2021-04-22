## JEncoderAS5048bI2C.h

Communicates with [this](https://ams.com/as0548b) absolute encoder (over I2C). The encoder provides angle measurements not just relative rotation, but has to be continuously polled and needs additional code to count revolutions (since it doesn't work with interrupts)

### Don't forget to call `yourEncoder.run();` as frequently as possible or the encoder won't update!

### wiring to this encoder
For 3.3v microcontrollers:
| microcontroller pin | encoder pin |
| ------------- | ------------- |
| GND  | GND  |
| 3.3v  | 3.3v and 5v pins |
| SDA | SDA |
| SCL | SCL |

for 5v microcontrollers:
| microcontroller pin | encoder pin |
| ------------- | ------------- |
| GND  | GND  |
| 5v | 5v |
| SDA | SDA |
| SCL | SCL |

[this arduino reference page for I2C tells what pins are SDA and SCL on some standard Arduino boards](https://www.arduino.cc/en/reference/wire)

_**Remember to add pull up resistors on I2C lines (~4.7k for 5v, ~2.4k for 3.3v microcontrollers).**_


### address setting

You can get the encoder to have one of 4 different I2C addresses by changing the states of the two pins labeled A1 and A2. The pins get pulled LOW by default so leaving them disconnected default to address 64. To pull a pin high, connect it to the 3.3v pin of the encoder.

The address that an encoder is on can be set when creating a new encoder object.

It is possible to connect more than 4 encoders to one I2C bus. The first 5 bits of the 7 bit address can be reprogrammed. See the datasheet or [this](https://github.com/sosandroid/AMS_AS5048B) other library for the encoder for how to do that.

| A1 state | A2 state | address |
|------|------|------|
| LOW/nc | LOW/nc | 0b1000000 = 64 |
| LOW/nc | HIGH/3.3 | 0b1000001 = 65 |
| HIGH/3.3 | LOW/nc | 0b1000010 = 66 |
| HIGH/3.3 | HIGH/3.3 | 0b1000011 = 67 |

### SoftWire ([software I2C library](https://github.com/stevemarple/SoftWire))

Add `#define J_ENCODER_AS5048_I2C_USE_SOFTWIRE` to the top of your program to use SoftWire

`SoftWire sw(SDA, SCL);`

and pass a reference to the SoftWire object when you call begin() for the encoder like: `enc.begin(&sw);`

don't forget pullup resistors

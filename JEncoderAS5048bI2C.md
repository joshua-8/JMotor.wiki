## JEncoderAS5048bI2C.h

Communicates with [this](https://ams.com/as0548b) absolute encoder (over I2C). The encoder provides angle measurements not just relative rotation, but has to be continuously polled and needs additional code to count revolutions (since it doesn't work with interrupts)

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


### address changing




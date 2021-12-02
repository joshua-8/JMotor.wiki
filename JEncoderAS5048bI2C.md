## JEncoderAS5048bI2C.h

Communicates with [this](https://ams.com/as0548b) absolute encoder (over I2C). The encoder provides angle measurements not just relative rotation, but has to be continuously polled and needs additional code to count revolutions (since it doesn't work with interrupts)

### Don't forget to call `yourEncoder.run();` as frequently as possible or the encoder won't update!

### wiring to this encoder

**Tie A1 and A2 to LOW or HIGH, don't leave floating, see "address setting" below!**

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

_**Also, remember to call `Wire.begin();` in `void setup()` to set up your microcontroller's I2C bus.**_

_Note: on ESP32s, you can set any custom pins to use for I2C communication by specifying them in `Wire.begin(SDA,SCL);`. ESP32s also have a second I2C bus called `Wire1`, to make an encoder use this alternate bus use `encoder.useCustomWire(Wire1);` and make sure to call `Wire1.begin(SDA,SCL);` with whatever pins you want to use._

### address setting

You can get the encoder to have one of 4 different I2C addresses by changing the states of the two pins labeled A1 and A2. The pins get pulled LOW by default so leaving them disconnected default to address 64. To pull a pin high, connect it to the 3.3v pin of the encoder.

The address that an encoder is on can be set when creating a new encoder object.

It is possible to connect more than 4 encoders to one I2C bus. The first 5 bits of the 7 bit address can be reprogrammed. See the datasheet or [this](https://github.com/sosandroid/AMS_AS5048B) other library for the encoder for how to do that.

| A1 state | A2 state | address |
|------|------|------|
| LOW | LOW | 0b1000000 = 64 |
| LOW | HIGH | 0b1000001 = 65 |
| HIGH | LOW | 0b1000010 = 66 |
| HIGH | HIGH | 0b1000011 = 67 |


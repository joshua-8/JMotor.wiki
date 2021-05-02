http://github.com/Dlloydev/ESP32-ESP32S2-AnalogWrite
This library makes analogWrite() work on an esp32. The biggest advantage of using it over ledc directly is that the library handles what pwm channels to use and automatically prevents conflicts.

To use this library and enable the standard "Avr" motor drivers just download the library and include `"analogWrite.h"` at the top of your sketch (**it needs to be included above `JMotor.h`**) 

JMotorDriverAvrServo.h is not currently available but the other Avr drivers should be.

This may be fixed in the future, but currently you also need to add the following line in `void setup()` for every motor driver:
```    myDriver.pwmDriver.PWM_RANGE = (1 << 13);```

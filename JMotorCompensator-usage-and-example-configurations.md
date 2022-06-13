## configurations for motors

for TT motor `JMotorCompStandardConfig(1.9, .553, 3.2, 1.24, 4.6, 1.89, 100)`


## standard motor compensator

If you chose the standard motor compensator (the recommended choice for dc motors), you will need to make a [MotorCompStandardConfig](https://joshua-8.github.io/JMotor/struct_j_motor_comp_standard_config.html) for your motor. 

You can multiply yourVoltageCompensator.getSupplyVoltage() by the value you are passing to yourMotorDriver.set() divided by yourMotorDriver.getMaxRange() to get voltage given to the motor, and you should be reading the velocity from the encoder. 

Adjust the motor driver's setting and find what voltage the motor starts turning when you slowly increase the voltage, what voltage the motor stops turning when you slowly decrease the voltage, and another speed close to max voltage to finish the calibration. 

Adjust start_boost_time until it is just long enough to get the motor to start turning even when you want a speed below motor_start_speed (try 50 milliseconds to start with). 

Move the line creating the configuration above the line creating the MotorCompensator and pass the config to the compensator. Using yourMotorDriver.set(yourMotorCompensator.compensate(targetSpeed)) should be a fairly good open loop motor controller now (though if that's what you want use [this open loop controller](https://joshua-8.github.io/JMotor/class_j_motor_controller_open.html)).

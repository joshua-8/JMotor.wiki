1. Choose and set up a [MotorDriver](https://joshua-8.github.io/JMotor/class_j_motor_driver.html) with pin numbers that match your wiring.

2. Use [MotorDriver.set()](https://joshua-8.github.io/JMotor/class_j_motor_driver.html#a09ec56cc9c528c40e82c532f55fdaf70) and see if the motor responds correctly. You will want to have realtime control of the motor; some of the [examples](https://github.com/joshua-8/JMotor/tree/main/examples) show one way to control the motor from the Serial monitor. If the motor turns backwards, either fix the wiring or change the reverse setting in the constructor.

3. Choose and set up an [Encoder](https://joshua-8.github.io/JMotor/class_j_encoder.html) with pin numbers that match your wiring. Also set the distPerCountFactor to match whatever units you want, and change the reverse setting if needed. Find a way to display the value of getVel().

4. Choose a [VoltageCompensator](https://joshua-8.github.io/JMotor/class_j_voltage_compensator.html) and set it up.

5. Choose a [MotorCompensator](https://joshua-8.github.io/JMotor/class_j_motor_compensator.html) and pass it your VoltageCompensator.

    5a. If you chose the standard motor compensator (the recommended choice for dc motors), you will need to make a [MotorCompStandardConfig](https://joshua-8.github.io/JMotor/struct_j_motor_comp_standard_config.html) for your motor. You can multiply yourVoltageCompensator.getSupplyVoltage() by the value you are passing to yourMotorDriver.set() divided by yourMotorDriver.getMaxRange() to get voltage given to the motor, and you should be reading the velocity from the encoder. Adjust the motor driver's setting and find what voltage the motor starts turning when you slowly increase the voltage, what voltage the motor stops turning when you slowly decrease the voltage, and another speed close to max voltage to finish the calibration. Adjust start_boost_time until it is just long enough to get the motor to start turning even when you want a speed below motor_start_speed (try 50 milliseconds to start with). Move the line creating the configuration above the line creating the MotorCompensator and pass the config to the compensator. Using yourMotorDriver.set(yourMotorCompensator.compensate(targetSpeed)) should be a fairly good open loop motor controller now (though if that's what you want use [this](https://joshua-8.github.io/JMotor/class_j_motor_controller_open.html)).

6. Choose a [ControlLoop](https://joshua-8.github.io/JMotor/class_j_control_loop.html). Start with tuning values of 0.

7. Finally, set up your [MotorControllerClosed](https://joshua-8.github.io/JMotor/class_j_motor_controller_closed.html) motor controller.
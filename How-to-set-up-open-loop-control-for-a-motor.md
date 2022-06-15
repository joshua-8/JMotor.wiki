1. Choose and set up a [MotorDriver](https://joshua-8.github.io/JMotor/class_j_motor_driver.html) with pin numbers that match your wiring.

2. Use [MotorDriver.set()](https://joshua-8.github.io/JMotor/class_j_motor_driver.html#a09ec56cc9c528c40e82c532f55fdaf70) and see if the motor responds correctly. You will want to have realtime control of the motor; some of the [examples](https://github.com/joshua-8/JMotor/tree/main/examples) show one way to control the motor from the Serial monitor. If the motor turns backwards, either fix the wiring or change the reverse setting in the constructor.

4. Choose a [VoltageCompensator](https://joshua-8.github.io/JMotor/class_j_voltage_compensator.html) and set it up (you only need one for your system, not one for each motor).

5. Choose a [MotorCompensator](https://joshua-8.github.io/JMotor/class_j_motor_compensator.html) and pass it your VoltageCompensator.

     [See this page for how to do this](https://github.com/joshua-8/JMotor/wiki/JMotorCompensator-usage-and-example-configurations)

6. Finally, set up your [MotorControllerOpen](https://joshua-8.github.io/JMotor/class_j_motor_controller_open.html) motor controller.
## methods from `JMotorControllerBasic`

### `setVel`

immediately sets velocity to set value, though constrained by limitation of motor

### `setVelTarget`

motor approaches the velocity target at an acceleration set by velLimit, though constrained by limitation of motor

## methods from `JMotorController`

### `setPosTarget`

motor drives towards set position following motion profile with limited acceleration and velocity

### `setPosSetpoint`

motor drives towards set position at maximum acceleration and velocity

### `setPosDelta`

increments position setpoint, no acceleration limiting, like setVel but handles lower and higher velocities better

(if set velocity is above motor capability, the setpoint will still get increased and the motor will catch up when the set value is reduced)

### `setAccelPosDelta`

increments position setpoint, but with acceleration limiting, like setVelTarget, but handles lower and higher velocities better

(if set velocity is above motor capability, the setpoint will still get increased and the motor will catch up when the set value is reduced) 


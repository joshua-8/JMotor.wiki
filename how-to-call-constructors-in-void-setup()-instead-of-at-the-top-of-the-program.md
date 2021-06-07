Usually pins and settings need to be set with the constructors when the objects (drivers, controllers, etc) are created at the top of your program (or in a header file). 

This would be a problem if (for example) you want to use JMotor classes inside another class that has the pins information set in a begin() function instead of the constructor, because JMotor classes need settings in their constructors and you can't just call the constructor inside a function if you want it to be accessible from everywhere in the containing class.

A way to get around this limitation is using pointers.

```
JMotorClass* object = NULL;

JMotorClass* subObject = NULL; //used by object

void begin(pins and settings){
   subObject = new JMotorClass(pins and settings);
   object = new JMotorClass(*subObject, pins and settings);
}

void run(){ //same class as begin()
   object->run(); //note use of -> instead of . since you're using pointers
   subObject->method();
}
```

Here's a more concrete example:

```
JServoController* servo = NULL;
JMotorDriverAvrServo* servoDriver = NULL;

void Turret::begin(byte servoControlPin, boolean reverse){
    servoDriver = new JMotorDriverAvrServo(servoControlPin);
    servo = new JServoController(*servoDriver, reverse);
}

void Turret::run(){
   servo->run();
}
```
# [RobotMap](https://github.com/FRC3571/2016TestBot/blob/master/src/org/usfirst/frc/team3571/robot/RobotMap.java) And [OI](https://github.com/FRC3571/2016TestBot/blob/master/src/org/usfirst/frc/team3571/robot/OI.java)

These classes are used for code organization

***

### RobotMap
This class contains 6 static sub classes. <br/>
Each of which contain the name of what is connected to it and mapped to its port number

```java
public static class PWM {}
public static class Digital {}
public static class Relay {}
public static class Solenoid {}
public static class DriverUSB {}

public static class DEFAULT {}
```

Except for _DriverUSB_ and _DEFAULT_ all of these represent sections on the RoboRIO.

**DriverUSB** <br/>
This contains all controllers connected to the driver station

**DEFAULT** <br/>
This contains default values for the bot

***

### OI
This class contains the declerations of all of the devices that the robot uses
plus any of their functions that need to be called every run
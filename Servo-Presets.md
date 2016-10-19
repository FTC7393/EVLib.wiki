The idea of servo presets is to name the servo positions to get rid of magic numbers. For example, instead of something ```7.341```, you can write ```ArmServoPresets.LEFT```.

Another feature of the servo presets is that you can modify the preset values without changing the app and re-uploading to the phone.

The way these two features are implemented is that each servo has an enum of presets:
```java
    //this stores all the possible values for the arm servo
    public enum ArmServoPresets {
        LEFT,
        MIDDLE,
        RIGHT
    }
```

and each RobotCfg has a list of servos, each of which has a hardware name (such as ```"armServo"```) and a list of presets determined from the enum (such as ```ArmServoPresets.values()```)

The details of this are in the next step: [[Adding Servos to the Configuration]]
# RobotCfg

Before you write an OpMode using the EVLib, you have to make a class that will retrieve the devices (such as motors, servos, and sensors) from the hardwareMap.

Here is an example of this configuration class:

```java
package org.firstinspires.ftc.teamcode.sample;

import com.qualcomm.robotcore.hardware.HardwareMap;

import ftc.evlib.hardware.config.RobotCfg;
import ftc.evlib.hardware.motors.Motor;
import ftc.evlib.hardware.motors.Motors;
import ftc.evlib.hardware.motors.TwoMotors;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 */

public class SampleRobotCfg extends RobotCfg {
    // this will store the motors of the robot
    private final TwoMotors twoMotors;

    public SampleRobotCfg(HardwareMap hardwareMap) {
        super(hardwareMap);

        // create the twoMotors object
        twoMotors = new TwoMotors(
                //get the left and right motors and wrap it with the EVLib Motor interface
                Motors.motorWithoutEncoderForward(hardwareMap.dcMotor.get("leftMotor")),
                Motors.motorWithoutEncoderReversed(hardwareMap.dcMotor.get("rightMotor")),
                //true for speed mode, false for power mode
                false,
                //brake the motors when they are stopped
                Motor.StopBehavior.BRAKE
        );
    }

    // a getter for the motors
    public TwoMotors getTwoMotors() {
        return twoMotors;
    }

    @Override
    public void act() {

    }
}
```
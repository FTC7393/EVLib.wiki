After you have [[set up a RobotCfg|Setting Up Your Robot Config]], you can now write TeleOp and Autonomous OpModes.

The following is a sample TeleOp program that uses the sample RobotCfg.

```java
package org.firstinspires.ftc.teamcode.sample;

import ftc.electronvolts.util.Function;
import ftc.electronvolts.util.Functions;
import ftc.evlib.opmodes.AbstractTeleOp;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 */

public class SampleTeleOp extends AbstractTeleOp<SampleRobotCfg> {
    @Override
    protected Function getJoystickScalingFunction() {
        //use a squared function for the joystick scaling to allow fine control
        return Functions.squared();
//        return Functions.cubed();
//        return Functions.none();
    }

    @Override
    protected SampleRobotCfg createHardwareCfg() {
        //create a SampleRobotCfg
        return new SampleRobotCfg(hardwareMap);
    }

    @Override
    protected void setup() {

    }

    @Override
    protected void setup_loop() {

    }

    @Override
    protected void go() {

    }

    @Override
    protected void act() {
        //set the motor powers to the joystick values
        robotCfg.getTwoMotors().runMotors(
                driver1.left_stick_y.getValue(),
                driver1.right_stick_y.getValue()
        );
    }

    @Override
    protected void end() {

    }
}
```
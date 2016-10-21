AbstractTeleOp extends [[AbstractOp]] and adds code to handle the gamepads. You can use this to make a TeleOp by extending this class. [[Here|Basic TeleOp Program]] is and example. Inside your class you have access to driver1 and driver2, which are instances of the [[GamepadManager]] class. They add edge detection and scaling to the gamepads. See also: [[AbstractAutoOp]]

[ftc/evlib/opmodes/AbstractTeleOp.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/opmodes/AbstractTeleOp.java)
```java
package ftc.evlib.opmodes;

import ftc.electronvolts.util.Function;
import ftc.evlib.driverstation.GamepadManager;
import ftc.evlib.hardware.config.RobotCfg;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/12/16
 * <p>
 * adds gamepad management to the OpMode
 */
public abstract class AbstractTeleOp<Type extends RobotCfg> extends AbstractOp<Type> {
    public GamepadManager driver1;
    public GamepadManager driver2;

    protected abstract Function getJoystickScalingFunction();

    @Override
    public int getMatchTime() {
//        return 60 * 1000;
        return 2 * 60 * 1000;
    }

    @Override
    public void start() {
        gamepad1.setJoystickDeadzone(.1F);
        gamepad2.setJoystickDeadzone(.1F);
        //store the gamepads
        driver1 = new GamepadManager(gamepad1, getJoystickScalingFunction());
        driver2 = new GamepadManager(gamepad2, getJoystickScalingFunction());
        super.start();
    }

    @Override
    public void pre_act() {
        driver1.update();
        driver2.update();
    }

    @Override
    public void post_act() {

    }
}
```
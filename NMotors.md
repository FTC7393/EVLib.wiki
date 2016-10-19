Before you read this, it is helpful to read about the [[Motor and MotorEnc]] interfaces and also how to [[create motors|Creating Motors]].

The following class groups any number of motors and can run them all at once with a list of powers.

[ftc/evlib/hardware/motors/NMotors.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/motors/NMotors.java)
```java
package ftc.evlib.hardware.motors;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import ftc.electronvolts.util.Utility;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/12/16
 * <p/>
 * The general case for a collection of N motors.
 * Knows how to run the motors given a list of Doubles.
 * Can normalize the powers/speeds before running if requested.
 */
public class NMotors {
    private final List<Motor> motors;
    private final boolean useSpeedMode;

    /**
     * @param motors       the list of motors
     * @param useSpeedMode true if encoder-regulated speed mode is desired
     * @param stopBehavior what to do when the power/speed is 0
     */
    public NMotors(List<Motor> motors, boolean useSpeedMode, Motor.StopBehavior stopBehavior) {
        //if using speed mode, the motors need to have encoders
        if (useSpeedMode) {
            for (int i = 0; i < motors.size(); i++) {
                if (!(motors.get(i) instanceof MotorEnc)) {
                    throw new IllegalArgumentException("Argument 'motors' must be of type List<MotorEnc> if speed mode is to be used.");
                }
            }
        }
        this.motors = motors;
        this.useSpeedMode = useSpeedMode;
        setStopBehavior(stopBehavior);
    }

    /**
     * Allows different stop behaviors for different operations
     *
     * @param stopBehavior what to do when the power/speed is 0
     */
    public void setStopBehavior(Motor.StopBehavior stopBehavior) {
        //loop through and set the stop behavior of each motor
        for (Motor motor : motors) {
            motor.setStopBehavior(stopBehavior);
        }
    }

    /**
     * scale all the motor powers if any one power is above the maximum of 1
     *
     * @param values the powers/speeds to be scaled and then run
     */
    public void runMotorsNormalized(List<Double> values) {
        if (values.size() != motors.size()) {
            throw new IllegalArgumentException("Argument 'values' must have the same length as the number of motors.");
        }

        //if the inputs are too high, scale them
        double highest = 0;

        //find the magnitude of the number with the highest magnitude
        for (double n : values) {
            if (Math.abs(n) > highest) {
                highest = Math.abs(n);
            }
        }

        if (highest < 1) { //only normalize if the values are too high
            highest = 1;
        }

        //rescale the powers by the highest value
        List<Double> valuesScaled = new ArrayList<>();
        for (double power : values) {
            valuesScaled.add(power / highest);
        }

        runMotors(valuesScaled);
    }

    /**
     * run the motors with raw power/speed
     *
     * @param values the raw values to send to the motors
     */
    public void runMotors(List<Double> values) {
        if (values.size() != motors.size()) {
            throw new IllegalArgumentException("Argument 'values' must have the same length as the number of motors.");
        }

        //set the motor powers/speeds of each motor
        for (int i = 0; i < motors.size(); i++) {
            if (useSpeedMode) {
                ((MotorEnc) motors.get(i)).setSpeed(Utility.motorLimit(values.get(i)));
            } else {
                motors.get(i).setPower(Utility.motorLimit(values.get(i)));
            }
        }
    }

    public void stopMotors() {
        //create a list of the same length as motors filled with zeroes
        runMotors(new ArrayList<>(Collections.nCopies(motors.size(), 0.0)));
    }

}
```

This is somewhat useful, but whenever you need to set the powers, you have to build a list.

This problem is solved with the TwoMotors class. It extends NMotors and only allows two values to be passed in.

[ftc/evlib/hardware/motors/TwoMotors.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/motors/TwoMotors.java)
```java
package ftc.evlib.hardware.motors;

import com.google.common.collect.ImmutableList;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/12/16
 * <p>
 * An subclass of NMotorRobot that provides convenience methods for passing in 2 values.
 */
public class TwoMotors extends NMotors {
    public TwoMotors(Motor leftMotor, Motor rightMotor, boolean useSpeedMode, Motor.StopBehavior stopBehavior) {
        super(ImmutableList.of(leftMotor, rightMotor), useSpeedMode, stopBehavior);
    }

    public void runMotorsNormalized(double leftValue, double rightValue) {
        runMotorsNormalized(ImmutableList.of(leftValue, rightValue));
    }

    public void runMotors(double leftValue, double rightValue) {
        runMotors(ImmutableList.of(leftValue, rightValue));
    }
}
```
There are also similar classes for every other number of motors up to 6. (for example: [FourMotors](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/motors/FourMotors.java)). If you need more than 6 motors, you can extend the class yourself. (You never know when you might need 800 motors for some reason.)
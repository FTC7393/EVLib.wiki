In EVLib there are 2 types of motors. Motor, which has no encoder, and MotorEnc, which has an encoder. A MotorEnc extends Motor, which means that you can use a motor with an encoder as a motor without an encoder. To create instances of these, see the [[Creating Motors]] page.

The interface for Motor has only a few methods, and the only way to control it is by setting the power.

```java
package ftc.evlib.hardware.motors;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/11/16
 * <p>
 * Wrapper class for the DcMotor.
 * This represents the functions a motor without an encoder can do.
 */
public interface Motor {
    /**
     * Control the motor's raw voltage
     *
     * @param power value to set the power to
     */
    void setPower(double power);

    /**
     * Tells the mode the motor is in which is determined by the last command to the motor.
     *
     * @return the current mode
     */
    MotorMode getMode();

    /**
     * Tell the motor to brake or float when it stops
     *
     * @param stopBehavior what to do when the motor is stopped
     */
    void setStopBehavior(StopBehavior stopBehavior);

    enum MotorMode {
        POWER,
        SPEED,
        POSITION
    }

    enum StopBehavior {
        BRAKE,
        FLOAT
    }
}
```


The MotorEnc interface has all the methods from Motor, plus the ones for the encoder-related functions.

```java
package ftc.evlib.hardware.motors;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/12/16
 * <p>
 * Wrapper class for DcMotor if the motor has an encoder
 * This interface has all the non-encoder methods from the Motor interface plus the ones shown here.
 * It can be passed in where a non-encoder Motor interface is needed.
 */
public interface MotorEnc extends Motor {
    /**
     * A PID on the motor controller uses the encoder to regulate the speed of the motor.
     *
     * @param speed value to set the speed to
     */
    void setSpeed(double speed);

    /**
     * A PID on the motor controller uses the encoder to turn the motor to any encoder position.
     *
     * @param encoderPosition position in encoder ticks to rotate to
     */
    void setPosition(int encoderPosition);

    /**
     * Set the encoder zero point to the current encoder value
     */
    void resetEncoder();

    /**
     * Get the encoder position relative to the zero value
     *
     * @return the encoder position
     */
    int getEncoderPosition();

}
```
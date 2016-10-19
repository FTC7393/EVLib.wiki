Using the [[MecanumMotors|Mecanum Wheels]] class that converts velocity in the X, Y, and R directions, we need a way to add control algorithms, such as gyro stabilization or line following.

The gyro algorithm would look like:
```
Loop:
  get current heading from gyro
  calculate heading error from desired heading
  adjust ROTATION based on heading error
```

And the line following would look like:
(The x axis is the forward/backward movement of the robot)
```
Loop:
  get values from line sensors
  calculate position on the line (LEFT, MIDDLE, or RIGHT)
  if LEFT: y = positive
  if middle: y = 0
  if RIGHT: y = negative
  x is defined by the input
  set the TRANSLATION to (x, y)
```

As you can see, the gyro stabilization controls the rotation, and the line following controls the translation.

Now the challenge is to make a class that can accept different types of translation/rotation controllers.

First, we create interfaces TranslationControl and RotationControl to define what they have output:

[ftc/evlib/hardware/control/TranslationControl.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/control/TranslationControl.java)
```java
package ftc.evlib.hardware.control;

import ftc.electronvolts.util.Vector2D;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/19/16
 * <p>
 * Controls the translation of a mecanum robot
 */
public interface TranslationControl {
    /**
     * update the velocity x and velocity y values
     *
     * @return true if there were no problems
     */
    boolean act();

    Vector2D getTranslation();
}
```

As you can see, the translation control returns a Vector2D (x and y).

RotationControl is more complicated, because it not only has to find the angular velocity, but also apply a correction of a certain angle to the translation.

[ftc/evlib/hardware/control/RotationControl.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/control/RotationControl.java)
```java
package ftc.evlib.hardware.control;

import ftc.electronvolts.util.Angle;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/19/16
 * <p>
 * Controls the rotation of a mecanum robot
 */
public interface RotationControl {
    double DEFAULT_MAX_ANGULAR_SPEED = 0.5;

    /**
     * update the rotational velocity
     *
     * @return true if there were no problems
     */
    boolean act();

    /**
     * @return the rotational velocity
     */
    double getVelocityR();

    /**
     * accounts for the robot's rotation being off when translating
     *
     * @return correction to the translation direction
     */
    Angle getPolarDirectionCorrection();
}
```

There are factory classes for the TranslationControl and RotationControl:
[ftc/evlib/hardware/control/TranslationControls.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/control/TranslationControls.java)
[ftc/evlib/hardware/control/RotationControls.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/control/RotationControls.java)

They create the controllers such as the gyro stabilization, line following, and also controllers that return constant values for dead reckoning.

Now we need to take the value from the TranslationControl and RotationControl and pass them to the MecanumMotors. This is done by MecanumControl:

[ftc/evlib/hardware/control/MecanumControl.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/control/MecanumControl.java)

```java
package ftc.evlib.hardware.control;

import ftc.electronvolts.util.Vector2D;
import ftc.electronvolts.util.Velocity;
import ftc.evlib.hardware.motors.MecanumMotors;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/19/16
 * <p>
 * Manages what algorithms control the rotation and translation of the mecanum wheels
 */
public class MecanumControl {
    private final MecanumMotors mecanumMotors;
    private RotationControl rotationControl;
    private TranslationControl translationControl;
    private final Velocity maxRobotSpeed;

    public MecanumControl(MecanumMotors mecanumMotors, Velocity maxRobotSpeed) {
        this(mecanumMotors, maxRobotSpeed, RotationControls.zero(), TranslationControls.zero());
    }

    public MecanumControl(MecanumMotors mecanumMotors, Velocity maxRobotSpeed, RotationControl rotationControl, TranslationControl translationControl) {
        this.maxRobotSpeed = maxRobotSpeed.abs();
        this.rotationControl = rotationControl;
        this.mecanumMotors = mecanumMotors;
        this.translationControl = translationControl;
    }

    public Velocity getMaxRobotSpeed() {
        return maxRobotSpeed;
    }

    public void setRotationControl(RotationControl rotationControl) {
        this.rotationControl = rotationControl;
    }

    public void setTranslationControl(TranslationControl translationControl) {
        this.translationControl = translationControl;
    }

    public void stopMotors() {
        translationControl = TranslationControls.zero();
        rotationControl = RotationControls.zero();
        mecanumMotors.stopMotors();
    }

    public void setDriveMode(MecanumMotors.MecanumDriveMode mode) {
        mecanumMotors.setDriveMode(mode);
    }

    private boolean translationWorked, rotationWorked;

    /**
     * updates the motor powers based on the output of the translationControl and rotationControl
     */
    public void act() {
        translationWorked = translationControl.act();
        rotationWorked = rotationControl.act();

        Vector2D translation = translationControl.getTranslation();

        double velocity = translation.getLength();
        double direction = translation.getDirection().radians() +
                rotationControl.getPolarDirectionCorrection().radians();

        double velocityX = velocity * Math.cos(direction);
        double velocityY = velocity * Math.sin(direction);

        double velocityR = rotationControl.getVelocityR();

        mecanumMotors.setVelocityXYR(
                velocityX,
                velocityY,
                velocityR
        );

        mecanumMotors.mecanumDrive();
    }

    public boolean translationWorked() {
        return translationWorked;
    }

    public boolean rotationWorked() {
        return rotationWorked;
    }
}
```
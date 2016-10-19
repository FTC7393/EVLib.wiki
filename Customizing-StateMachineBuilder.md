Currently in the autonomous we have the following:

```java
        //define the DRIVE state to drive for 2 feet and move to the STOP state
        b.add(EVStates.drive(S.DRIVE, Distance.fromFeet(2), S.STOP, SampleRobotCfg.MAX_SPEED, robotCfg.getTwoMotors(), 0.5));
```

It would be nice if we didn't have to specify the robot's max speed and the motors to use for each drive state.
The solution for that is to make a class that extends StateMachineBuilder. This custom builder will store the parameters that appear commonly in the drive state and add a convenience method with fewer arguments.

```java
package org.firstinspires.ftc.teamcode.sample.v2;

import ftc.electronvolts.statemachine.StateMachineBuilder;
import ftc.electronvolts.statemachine.StateName;
import ftc.electronvolts.util.Distance;
import ftc.evlib.statemachine.EVStates;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 *
 * A sample extension of the StateMachineBuilder.
 * This subclass adds one convenience method for any opmodes that use the SampleRobotConfig.
 */

public class SampleStateMachineBuilder extends StateMachineBuilder {
    private final SampleRobotCfg sampleRobotCfg;

    public SampleStateMachineBuilder(StateName firstStateName, SampleRobotCfg sampleRobotCfg) {
        super(firstStateName);
        this.sampleRobotCfg = sampleRobotCfg;
    }

    //convenience method for adding a drive state
    public void addDrive(StateName stateName, Distance distance, StateName nextStateName, double velocity) {
        //add the drive state with the motors and speed from sampleRobotCfg
        add(EVStates.drive(stateName, distance, nextStateName, SampleRobotCfg.MAX_SPEED, sampleRobotCfg.getTwoMotors(), velocity));
    }


}
```

Then we can change the drive state line to:

```java
        //the new code (more readable and less tedious to type):
        b.addDrive(S.DRIVE, Distance.fromFeet(2), S.STOP, 0.5);
```

I might not seem like a big improvement, but it makes a huge difference when you have 20 drive states and you are trying to debug.
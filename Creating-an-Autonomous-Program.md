Before you can make an autonomous program, add the following field to your RobotCfg:

```java
    //the speed of the robot at 100% power
    public static final Velocity MAX_SPEED = new Velocity(Distance.fromInches(50), Time.fromSeconds(5));
```

This represents your robot's speed at 100% power. You can calculate it or determine it by measuring the distance your robot drives in a certain amount of time. The Distance and Time classes support a variety of units (you could _technically_ express you robot's speed in nautical miles per week).

The following is an Autonomous program that drives forward for 3 feet (using the speed defined in the robot config):

```java
package org.firstinspires.ftc.teamcode.sample;

import ftc.electronvolts.statemachine.StateMachine;
import ftc.electronvolts.statemachine.StateMachineBuilder;
import ftc.electronvolts.statemachine.StateName;
import ftc.electronvolts.util.Distance;
import ftc.evlib.opmodes.AbstractAutoOp;
import ftc.evlib.statemachine.EVStates;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 */

public class SampleAuto extends AbstractAutoOp<SampleRobotCfg> {
    private enum S implements StateName {
        DRIVE,
        STOP
    }

    @Override
    public StateMachine buildStates() {
        StateMachineBuilder b = new StateMachineBuilder(S.DRIVE);
        b.add(EVStates.drive(S.DRIVE, Distance.fromFeet(2), S.STOP, SampleRobotCfg.MAX_SPEED, robotCfg.getTwoMotors(), 0.5));
        b.addStop(S.STOP);
        return b.build();
    }

    @Override
    protected SampleRobotCfg createHardwareCfg() {
        return new SampleRobotCfg(hardwareMap);
    }

    @Override
    protected void setup_loop() {

    }

    @Override
    protected void go() {

    }

    @Override
    protected void act() {

    }

    @Override
    protected void end() {

    }
}
```
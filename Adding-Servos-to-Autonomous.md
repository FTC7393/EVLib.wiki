Adding servos to the autonomous is a bit more tricky than adding them to TeleOp.
First we have to add convenience methods in the SampleStateMachineBuilder

[/sample/v3/SampleStateMachineBuilder.java](https://github.com/FTC7393/EVLib/blob/master/sample/v3/SampleStateMachineBuilder.java)
```java
package org.firstinspires.ftc.teamcode.sample.v3;

import ftc.electronvolts.statemachine.StateMachineBuilder;
import ftc.electronvolts.statemachine.StateName;
import ftc.electronvolts.util.Distance;
import ftc.evlib.hardware.servos.ServoCommand;
import ftc.evlib.hardware.servos.ServoControl;
import ftc.evlib.hardware.servos.ServoName;
import ftc.evlib.statemachine.EVStates;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 *
 * A sample extension of the StateMachineBuilder.
 * This subclass adds convenience methods for any opmodes that use the SampleRobotConfig.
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

    //add a servo init state that sets all the servos to their starting positions
    public void addServoInit(StateName stateName, StateName nextStateName) {
        add(EVStates.servoInit(stateName, sampleRobotCfg.getServos(), nextStateName));
    }

    //use a ServoCommand
    public void addServo(StateName stateName, ServoCommand servoCommand, boolean waitForDone, StateName nextStateName) {
        add(EVStates.servoTurn(stateName, servoCommand, waitForDone, nextStateName));
    }

    //turn a servo to a preset
    public void addServo(StateName stateName, ServoName servoName, Enum servoPreset, double speed, boolean waitForDone, StateName nextStateName) {
        //get the servo
        ServoControl servoControl = sampleRobotCfg.getServo(servoName);
        //create the command
        ServoCommand servoCommand = new ServoCommand(servoPreset, servoControl, speed);
        //add the state that will run the command
        add(EVStates.servoTurn(stateName, servoCommand, waitForDone, nextStateName));
    }

    //turn a servo to a preset at max speed
    public void addServo(StateName stateName, ServoName servoName, Enum servoPreset, boolean waitForDone, StateName nextStateName) {
        //get the servo
        ServoControl servoControl = sampleRobotCfg.getServo(servoName);
        //create the command
        ServoCommand servoCommand = new ServoCommand(servoPreset, servoControl);
        //add the state that will run the command
        add(EVStates.servoTurn(stateName, servoCommand, waitForDone, nextStateName));
    }


}
```



Then comes the easy part -- adding the servo init and turn states to the autonomous:

[/sample/v3/SampleAuto.java](https://github.com/FTC7393/EVLib/blob/master/sample/v3/SampleAuto.java)
```java
package org.firstinspires.ftc.teamcode.sample.v3;

import com.qualcomm.robotcore.eventloop.opmode.Autonomous;

import ftc.electronvolts.statemachine.StateMachine;
import ftc.electronvolts.statemachine.StateName;
import ftc.electronvolts.util.Distance;
import ftc.evlib.opmodes.AbstractAutoOp;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/18/16
 *
 * A sample autonomous that:
 * 1. Initializes the servos
 * 2. Drives forward 2 feet
 * 3. Turns a servo arm
 */

@Autonomous(name="SampleAuto V3")
public class SampleAuto extends AbstractAutoOp<SampleRobotCfg> {

    //define all the possible states for the state machine
    private enum S implements StateName {
        SERVO_INIT,
        DRIVE,
        SERVO_ARM,
        STOP
    }

    @Override
    public StateMachine buildStates() {
        //create a new builder for the states, starting with the SERVO_INIT state
        //we are using the custom builder and passing it the robotCfg
        SampleStateMachineBuilder b = new SampleStateMachineBuilder(S.SERVO_INIT, robotCfg);

        //add the servo initialization state
        b.addServoInit(S.SERVO_INIT, S.DRIVE);

        //define the DRIVE state to drive for 2 feet and move to the STOP state
        b.addDrive(S.DRIVE, Distance.fromFeet(2), S.SERVO_ARM, 0.5);

        //add the servo turn state
        b.addServo(S.SERVO_ARM, SampleRobotCfg.SampleServoName.ARM_SERVO, SampleRobotCfg.ArmServoPresets.RIGHT, true, S.STOP);

        //define the STOP state to be empty (and never exit) so the state machine will stop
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

This concludes the tutorial for now. Check back later for more updates and sample code.
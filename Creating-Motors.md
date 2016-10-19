Before you read this, it is helpful to read about the [[Motor and MotorEnc]] interfaces.

To get a DcMotor from the hardwareMap and wrap it with the Motor interface, you can do the following:

```java
DcMotor leftDcMotor = hardwareMap.dcMotor.get("leftMotor")
Motor leftMotor = Motors.motorWithoutEncoderForward(leftDcMotor);
```

or you can combine them into 1 line:

```java
Motor leftMotor = Motors.motorWithoutEncoderForward(
        hardwareMap.dcMotor.get("leftMotor")
);
```

You can also create a Motor from a Continuous servo:
```java
Motor arm = Motors.continuousServoForward(
        hardwareMap.crservo.get("servoArm")
);
```

To combine two motors:
```java
Motor combined = Motors.combinedWithoutEncoder(leftMotor, arm);
```

To combine more than 2 motors:
```java
Motor combined = Motors.combinedWithoutEncoder(
        ImmutableList.of(motor1, motor2, motor3, ...)
);
```

Here are all the methods for creating motors:

[ftc/evlib/hardware/motors/Motors.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/hardware/motors/Motors.java)
```java
public static Motor motor(boolean hasEncoder, DcMotor dcMotor, boolean reversed);

public static Motor motorWithoutEncoder(final DcMotor dcMotor, boolean reversed);
public static Motor motorWithoutEncoderForward(final DcMotor dcMotor);
public static Motor motorWithoutEncoderReversed(final DcMotor dcMotor);

public static MotorEnc motorWithEncoder(final DcMotor dcMotor, boolean reversed);
public static MotorEnc motorWithEncoderForward(final DcMotor dcMotor);
public static MotorEnc motorWithEncoderReversed(final DcMotor dcMotor);

public static Motor continuousServo(final CRServo crServo, boolean reversed);
public static Motor continuousServoForward(CRServo crServo);
public static Motor continuousServoReversed(CRServo crServo);

public static Motor combined(boolean hasEncoder, Motor motor1, Motor motor2);
public static Motor combined(boolean hasEncoder, List<Motor> motors);

public static Motor combinedWithoutEncoder(Motor motor1, Motor motor2);
public static Motor combinedWithoutEncoder(final List<Motor> motors);

public static MotorEnc combinedWithEncoder(MotorEnc motorEnc1, MotorEnc motorEnc2);
public static MotorEnc combinedWithEncoder(final List<MotorEnc> motorEncs);

public static Motor dummyMotor();
public static MotorEnc dummyMotorEnc();

public static MotorEnc simulatedNeveRest20();
public static MotorEnc simulatedNeveRest40();
public static MotorEnc simulatedNeveRest60();
public static MotorEnc simulatedNeveRest(double gearRatio);

public static MotorEnc simulatedMotor(final double revolutionsPerMinute, final double encoderTicksPerRevolution);
```
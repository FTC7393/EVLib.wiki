In order for all the classes to have easy access to the telemetry object, we decided to make it global.

To use it, you can add a static import:
```java
import static ftc.evlib.driverstation.Telem.telemetry;
```

Then access it later in the class:
```java
telemtry.addData("Test", 3);
```

[ftc/evlib/driverstation/Telem.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/driverstation/Telem.java)
```java
package ftc.evlib.driverstation;

import org.firstinspires.ftc.robotcore.external.Telemetry;

import ftc.evlib.Fake;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 9/12/16
 *
 * This class gives everything access to the telemetry
 * Put this in your opmode:
 *
 * Telem.telemetry = telemetry;
 *
 * To set the telemetry variable for anything to use.
 *
 * @see Telemetry
 */
public class Telem {
    //this will fail silently and move on if you write to it before it is set by the opmode
    public static Telemetry telemetry = Fake.telemetry();

    //this will cause errors if you write to it before it is set by the opmode
//    public static Telemetry telemetry = null;
}
```
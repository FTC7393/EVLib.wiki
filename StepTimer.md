StepTimer keeps track of how long it takes for something to execute. For example:

```java
StepTimer stepTimer = new StepTimer("MATH");
stepTimer.start();
double result = doComplexMathCalculation(1, 2, 3); //replace this with your actual code.
stepTimer.log("Complex math calculation");
```

The output in the Android monitor would be:

```
01-02 03:04:05.678      901-234/? I/MATH: TIME: Complex math calculation: 567 ms
```

Here is an example from the [[image processing code|OpenCV Image Processing]]:

```java
stepTimer.start();
//save the raw camera image for logging
ImageUtil.saveImage(TAG, rgbaFrame, Imgproc.COLOR_RGBA2BGR, "00_camera", startTime);
stepTimer.log("save 00");
```

[ftc/evlib/util/StepTimer.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/util/StepTimer.java)

```java
package ftc.evlib.util;

import android.util.Log;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 8/26/16
 */
public class StepTimer {
    private final String tag;
    private long timer;

    public StepTimer(String tag) {
        this.tag = tag;
        start();
    }

    public void start() {
        timer = System.nanoTime();
    }

    //timing method
    public void log(String message) {
        Log.i(tag, "TIME: " + message + ": " + String.valueOf(get()) + " ms");
    }

    public double get() {
        return (System.nanoTime() - timer) / 1000000.0;
    }
}
```
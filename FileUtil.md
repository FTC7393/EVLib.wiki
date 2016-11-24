The FileUtil class is currently a placeholder. It returns new File objects located in the root directory of the phone. We plan to replace it with a more complex system to manage separate directories for separate [[Robot Configurations|Robot Configuration]].

[ftc/evlib/util/FileUtil.java](https://github.com/FTC7393/EVLib/blob/master/EVLib/src/main/java/ftc/evlib/util/FileUtil.java)

```java
package ftc.evlib.util;

import android.os.Environment;

import java.io.File;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/2/16
 *
 * Utilities to get directories on the phone storage
 */

public class FileUtil {
    /**
     * Get a reference to a file in the root directory
     *
     * @param filename the name of the file
     * @return the File
     */
    public static File getFile(String filename) {
        return new File(getDir(), filename);
    }

    /**
     * @return a reference to the root phone directory
     */
    public static File getDir() {
        return Environment.getExternalStorageDirectory();
    }
}
```
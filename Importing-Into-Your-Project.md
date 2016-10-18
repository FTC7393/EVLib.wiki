Importing the library into the ftc-app is extremely simple! 

1) Download the latest release `EVLib-release.aar`. You can also click [here](https://github.com/FTC7393/EVLib/raw/master/EVLib-release.aar).

2) Copy the downloaded library to the `(your project root)/libs/` directory.

3) Now you need to tell gradle that EVLib is a dependency. In android studio, edit the `TeamCode/build.gradle` file and add the following lines:
```
dependencies {
    compile(name: 'EVLib-release', ext: 'aar')
}
```

You are done! [[This page|Setting Up Your Robot Config]] is a sample to get you started on using the library.
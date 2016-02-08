This app is an Android Studio project, which can be downloaded from https://developer.android.com/sdk/index.html.
Within android studio, you can clone the repository of this app by
```
File -> New -> Project from Version Control -> Git
```
The Git Repository URL for this project is: ```https://github.com/pfent/GesturesID.git```

The project has three different modules: "app", "sensorprocessing" and "wear", which are used for the Android, the platform independent respectively the Android Wear code.

Parameters for the algorithms are currently defined directly in the "Evaluation" Activities and in the `PhoneKeystrokeFeatureExtractor`. For example, the parameters for the peak detection algorithm are defined in the `PhoneKeystrokeFeatureExtractor` class. A `new PeakDetector(67, 2f)` instantiates a new peak detection object with window size 67 and stringency 2.

To run the app on the device, you first have to select the flavor of the app: "app" (i.e. Android) or "wear" (i.e. Android Wear), before you can run the app on a device or emulator by clicking the green play triangle in the top toolbar of Android Studio.
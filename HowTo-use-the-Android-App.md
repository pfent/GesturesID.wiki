To use the Android GesturesID app, you have to install the "GesturesID_Android.apk" file from the [releases page](https://github.com/pfent/GesturesID/releases) on your device.

Afterwards, you can start to create measurements with the "GesturesID" Activity, that can be launched via the app launcher (currently with a green Android default icon). In this Activity, you will first be prompted to enter a name to individualize the measurements. Then you can switch to the next screen via the pink FloatingActionButton at the bottom of the screen.

On the next ten screens, you can enter a sequence of characters, of which the acceleration forces of the device are measured. The first nine measurements serve as "training" data and the last one as a reference, which we use as "test" data.

The last screen gives you information about this project and you can start over to enter new training and test data for the next user.

To test the currently configured parameters, you can start the "Evaluate Gestures" Activity (currently also with a default icon). In this Activity, we first train our algorithm with the nine "training" measurements of each user. Then we use our trained algorithm to classify the "test" measurements to users.

Currently, the GUI only shows the time used to process the measurements, but the actual results the algorithm produced is logged. This log can be seen via the `adb logcat` command.

A typically produced log looks as follows:
```
02-08 20:19:56.335 19783 19823 D debug   : userID: 1, determined category: 1
02-08 20:19:56.361 19783 19823 D debug   : userID: 2, determined category: 2
02-08 20:19:56.392 19783 19823 D debug   : userID: 3, determined category: 3
02-08 20:19:56.418 19783 19823 D debug   : userID: 4, determined category: 4
02-08 20:19:56.495 19783 19823 D debug   : userID: 5, determined category: 1
```
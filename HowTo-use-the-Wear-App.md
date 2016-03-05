To use the Android GesturesID app, you have to install the "GesturesID_Wear.apk" file from the [releases page](https://github.com/pfent/GesturesID/releases) on your device.

The app is similary structured to the Android version, with a "GesturesID" and a "EvaluationActivity". 

The GesturesID Activity can be used to create new measurements. A press on the green "Start measurement" button starts a measurement and a press on the red "Stop measurement" button finishes it. Please note, that these measurements are not individualized immediately, so using the EvaluationActivity right after the recordings produces no meaningful results.

The current test setup is to let users type in a character sequence, e.g. "correcthorsebatterystaple", on a physical keyboard while measuring the acceleration. After each input we stop the measurement and start a new one. This process should be repeated several times for each user, e.g. ten times.

Please make sure, that after one user has finished all measurements, the app is restarted (e.g. by swiping the app away and restarting it or rebooting the watch). This then generates a new `userID`, that helps identifying which measurements belong to which user.

At the moment, the individualization of the measurements has to be done manually. To do this, we have to transfer the database with the recordings to a PC:
```
adb -d pull /sdcard/Android/data/fent.de.tum.in.gesturesid/files/Download/SensorMeasurements.db
```
Afterwards, we can edit the database either directly via `sqlite3` or via the [SQLite database browser](http://sqlitebrowser.org/). Therefore, we create new users in the `users` table, according to the users that entered the character sequence. The `measurements` table also has to be altered, accoring to with measurements each user entered.
E.g. user 1 entered measurements 1 to 10, we alter the table, so that measurementID 1 to 10 are associated with userID 1;
user 2 entered measurements 11 to 20, so we change the userID to 2 for these measurement etc.

The saved, individualized database then can be transferred to the app again. The recommended procedure would be to set up an emulator, since app data can't be manipulated with `adb` on a regular device. So for the next step, we first start an Android Wear emulator and install the GesturesID_Wear.apk on it:
```
adb -e install AndroidProjects/GesturesID/app/GesturesID_Wear.apk
```
We then can transfer the modified database to the emulator:
```
adb -e push SensorMeasurements.db /data/data/fent.de.tum.in.gesturesid/databases/SensorMeasurements.db
```

On the emulator, we can now start the "Evaluation Activity", which logs the results the same as the Android app. ```adb -e logcat``` should give an output similar to the following:
```
(…)
D/debug   ( 1756): Started crunching measurementID 56
D/debug   ( 1756): Started crunching measurementID 57
D/debug   ( 1756): Started crunching measurementID 58
D/debug   ( 1756): userID: 1, determined category: 2
D/debug   ( 1756): userID: 2, determined category: 2
D/debug   ( 1756): Finished background task
```
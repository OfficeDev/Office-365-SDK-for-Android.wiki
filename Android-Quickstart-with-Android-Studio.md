The simplest path to getting started from scratch is to utilize [this repo](https://github.com/MSOpenTech/O365-Android). Here are the steps if you’re starting from scratch:

1. Install latest version of JDK 7 from Oracle. (Don’t use JDK 8 for Android work, it’s not compatible.)
2. Set JAVA_HOME environment variable to to root folder of JDK (e.g. “C:\Program Files\Java\jdk1.7.0_67”).
3. Add “%JAVA_HOME%\bin” to PATH env var.
4. Install Android Studio, open it and update to latest version (0.8.9).
5. Install git for Windows.
6. Clone the Android SDK repo with git – `git clone https://github.com/MSOpenTech/O365-Android`
<div>You may want to checkout the dev branch - `git checkout dev`</div>
7. Open Android Studio and click “Import Project”. Navigate to the cloned repo and choose samples/simple-exchange-sample.

You should now have an Android Studio project open with required libs for the SDK in the app/libs folder and source code in the app/src folder. You can build and run the app using standard AS tools.
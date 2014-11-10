The simplest path to getting started from scratch is to utilize [this repo](https://github.com/officedev/Office-365-SDK-for-Android). Here are the steps if you’re starting from scratch:

1. Install latest version of JDK 7 from Oracle ([link](http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase7-521261.html#jdk-7u67-oth-JPR)). (Don’t use JDK 8 for Android work, it’s not compatible.) Windows x64 version recommended.
2. Under System Properties / Environment Variables, set JAVA_HOME environment variable to to root folder of JDK (e.g. “C:\Program Files\Java\jdk1.7.0_67”) and add “%JAVA_HOME%\bin” to PATH env var.
3. Install Android Studio ([link](http://developer.android.com/sdk/installing/studio.html)). After installation is complete, run Android Studio and go to Configure / Settings/ Updates to check for updates, and update to the latest version (0.8.14). If you have a project open, go to Help / Check for Updates instead.
5. Install git for Windows ([link](http://www.git-scm.com/downloads)).
6. Run Git Bash, and at the command line clone the Android SDK repo with this command: `git clone https://github.com/OfficeDev/Office-365-SDK-for-Android`
<div>You may want to checkout the dev branch. CD to the folder where you've cloned the repo (Office-365-SDK-for-Android is the default) and execute this Git Bash command: `git checkout dev`</div>
7. Open Android Studio and click “Import Project”. Navigate to the cloned repo and select the `samples/simple-exchange-sample` folder.

You should now have an Android Studio project open with required libs for the SDK in the app/libs folder and source code in the app/src folder. You can build and run the app using standard AS tools.
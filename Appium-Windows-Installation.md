## Node Installation
* Download `node.js` **installer** from [here](https://nodejs.org/en/download/) - **Recommended above 16.14.0 version**
* Accept terms and conditions and proceed forward for installation.
* On Custom Setup window, Select `Add to PATH` option and proceed `Next`.
* Click Install option to proceed with installation.
* Once Installation is finished, open the command prompt and run `node -v` to check whether the node version is returned. e.g 
`$ node -v` <br/> 
`$ v16.x.x`

**Node **16.14.0** or higher and **npm 8** or higher are required for appium 2.x.**

## Python Installation
* Download **Python Installer** (i.e) `Windows x86-64 executable installer` from [here](https://www.python.org/downloads/windows/)
* On the Python Installation window, check the `Add Python 3.6 to PATH` option in the footer.
* On the same window, select the `Install Now` option. (Note: Make a note of the path where it is getting installed. e.g it will be something like this `C:\Users\YourUser\AppData\Local\Programs\Python\Python36`)
* Wait for the installation to complete.
* Once Installation is finished, open command prompt and run `python -V` to check whether it python version installed is returned. e.g <br/> 
`$ python -V`<br/> 
`$ Python 3.6.4`

## Java 8 JDK Installation
* Download Java 8 JDK from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* Accept the license agreement and download `JDK-8u151-windows-x64.exe` from the above link.
* Install downloaded Java 8 JDK.
* ### **Configure environment variables:**
* System Properties -> Environment Variables -> System Variables -> New -> `JAVA_HOME` and Value as `C:Program Files\Java\jdk1.8.0_151` (path where JDK is installed)
* System Properties -> Environment Variables -> System Variables -> Select `Path` and Edit -> Add `%JAVA_HOME%\bin`
* Once Environment variables are configured, open command prompt and run `java -v` and `echo $JAVA_HOME` to check whether java version installed is returned. e.g <br/> 
`$ java -version`<br/> 
`$ java version "1.8.0_101"<br/> 
Java(TM) SE Runtime Environment (build 1.8.0_101-b13)<br/> 
Java HotSpot(TM) 64-Bit Server VM (build 25.101-b13, mixed mode)`

## Appium Installation
* Open Powershell as admin and run `npm install -g windows-build-tools` (takes a while to complete)
* Open command prompt or terminal and type `npm install -g appium@next` to install appium server 2.0 globally. Refer [here](https://applitools.com/blog/appium-2-0-beta/) for more details.
* Wait for the installation to be completed successfully
* Check whether Appium is installed properly from command prompt through `appium --version` command.

## Android Studio & SDK Installation 
* Download Android Studio for Windows from [here](https://developer.android.com/studio/index.html)
* Proceed Next and install android studio
* Open Android studio and create a new project like below,
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_1.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_2.png)
* Select Marshmallow from dropdown below
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_3.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_4.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_5.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_6.png)

* Once the Project window is auto launched, click on `Install missing platform and sync Project` options from the message as shown below:

![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_7.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_8.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_9.png)

* Wait until Gradle sync to be successful.
* Download and Install HAXM for windows from [here](https://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager-end-user-license-agreement) 
* Then Switch to Android Studio again and then Select `AVD Manager` icon in toolbar as shown in below image:

![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_10.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_11.png)

* Select `Nexus 6` option and proceed next as shown below:

![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_12.png)

* Select `Nougat (Download)` or any latests package and click the `Download` option next to Nougat as shown below:

![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_13.png)

* Wait until Nougat(Selected package) is downloaded and click `Next`
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_14.png)

![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_15.png)

* Start Android Emulator as shown below:
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_16.png)
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_17.png)

### Configure Android Environment Variables:
**(DON'T DELETE ANY EXISTING PATHS WHILE SETTING BELOW)**
* Copy the SDK path from Android Studio as shown below: File -> Project Structure
![screenshot](https://github.com/saikrishna321/VodQa_MobileAutomationWorkShop/blob/master/screenshots/windows_18.png)
* Goto Configure environment variables: System Properties -> Environment Variables -> System Variables -> New -> `ANDROID_HOME` and Value as `C:Users\YourUser\AppData\Local\Android\SDK (path where SDK is installed)`
* Add the Android SDK paths into your existing `PATH` variable value as `%ANDROID_HOME%\tools;%ANDROID_HOME%\platform-tools;%ANDROID_HOME%\build-tools`

## Health Check:
* Install Appium Doctor through the terminal like `npm install -g appium-doctor`
* Once installation is successful, run `appium-doctor --android` to check the health of the android appium setup. If everything is **GREEN** then we are good to start.

## Install Appium Inspector:
* Download and Install Appium Inspector from [here](https://github.com/appium/appium-inspector/releases)

## Recommended IDE
* Please install Community Edition of `Intellij IDEA` from [here](https://www.jetbrains.com/idea/download/#section=windows)

## Maven
* Please install maven and set to path - https://mkyong.com/maven/how-to-install-maven-in-windows/
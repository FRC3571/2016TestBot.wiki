# Java IDE Preparations

### How to get the Requirements:
1. Download and install the JDK
 - **Windows/MacOS:** Go to **http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html**
     Download the correct jdk for your system and install it
 - **Linux:** Open a terminal and type in `sudo apt-get install default-jdk`
2. Once installed go to **https://www.eclipse.org/downloads/eclipse-packages/**
3. Download **Eclipse IDE for Java Developers**
4. Unzip the downloaded file
5. (This program does not install on your machine,
    * Place the entire unzipped folder where it is least likely to be deleted)
6. Run the file **Eclipse.exe**
    * **Eclipse.app** on MacOS
    * If you have completed step 1 and you are getting a JDK or JRE not found error, restart your computer than run __Eclipse.exe__ again
7. Go to **Help → Install New Software**
8.  Click on **add** and enter:
    * Name: **FRC**
    * Location: **http://first.wpi.edu/FRC/roborio/release/eclipse/**
9. Under **WPILib Robot Development** select **Robot Java Development**
10. Click on **Next** → **Next** → **Accept** → **Finish** and allow it to install
    * If you get a security warning, just click OK<br/>
_**Linux** and **MacOS** skip to Step **16**_
11. Go to **Window** → **Preferences**
12. In preferences expand **Java** and click on **Installed JREs**
13. Click **Add** → **Standard VM** → **Next**
14. Click **Directory...** and find the directory of the JDK you just installed.
    * **Example:** In Windows I would go to **C:\Program Files\Java** and select **jdk1.8.0_111** 
    * **Warning** select your **JDK** folder not the JRE
15. Then **select** the **jdk** you just added and click OK.
16. Finally to generate the FRC Java library, create a **new frc project**
 1. Go to **File** → **New** → **Project**
 2. Go to **WPILib Robot Java Development** and click on **Robot Java Project**
 3. Enter in a random project name and click **Finish**
    * The name just has to not be empty

# Java IDE Preparations

## How to get Eclipse and Java
### Windows ([Using Chocolatey](https://chocolatey.org/))
1. Open **Command Prompt as Admin**
2. If you Do not have Chocolatey then install it by **pasting the following script** into the Prompt
    * `@powershell -NoProfile -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`
3. **Type** the following into the Prompt 
    * `choco install eclipse`

### Linux (Using apt)
1. Open a terminal and type in 
    * `sudo apt-get install default-jdk`
2. Follow from step 2 of the Windows Manual install

### Windows/MacOS (Manually)
1. Download and install the **JDK**
    - **Windows/MacOS:** Go to **http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html**
     <br/>Download the correct jdk for your system and install it
2. Once installed go to **https://www.eclipse.org/downloads/eclipse-packages/**
3. Download **Eclipse IDE for Java Developers**
4. Unzip the downloaded file
    * This program does not install on your machine
    * Place the entire unzipped folder where it is least likely to be deleted

***

## How to setup Eclipse:
1. Run the file **Eclipse.exe**
    * **Eclipse.app** on MacOS
    * If you have installed the JDK and you are getting a JDK or JRE not found error, then restart your computer and run __Eclipse.exe__ again
2. Go to **Help → Install New Software**
3.  Click on **add** and enter:
    * Name: **FRC**
    * Location: **http://first.wpi.edu/FRC/roborio/release/eclipse/**
4. Under **WPILib Robot Development** select **Robot Java Development**
5. Click on **Next** → **Next** → **Accept** → **Finish** and allow it to install
    * If you get a security warning, just click OK
<br/><br/>_**Linux** and **MacOS** skip to Step **11**_<br/><br/>
6. Go to **Window** → **Preferences**
7. In preferences expand **Java** and click on **Installed JREs**
8. Click **Add** → **Standard VM** → **Next**
9. Click **Directory...** and find the directory of the JDK you just installed.
    * By Default the JDK is located in **C:\Program Files\Java** 
    * The directory name looks like this **jdk1.8.0_111** 
    * **Warning** select your **JDK** folder not the JRE
10. Then **select** the **jdk** you just added and click OK.
11. Finally to generate the FRC Java library, create a **new frc project**
    1. Go to **File** → **New** → **Project**
    2. Go to **WPILib Robot Java Development** and click on **Robot Java Project**
    3. Enter in a random project name and click **Finish**
        * The name just has to not be empty

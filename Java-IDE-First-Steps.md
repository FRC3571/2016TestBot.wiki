# Java IDE Preparations

### How to get the Requirements:
1. Download and install the JDK
 - **Windows:** Go to **http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html**
     Download the correct jdk for your system
 - **Linux:** Open a terminal and type in `sudo apt-get install default-jdk default-jre`
2. Once installed go to **https://www.eclipse.org/downloads/eclipse-packages/**
3. Download **Eclipse IDE for C/C++ Developers**
4. Unzip the downloaded file
5. (This program does not install on your machine,
<br/> please place the entire unzipped folder where it is least likely to be deleted)
6. Run the file **Eclipse.exe**
7. Go to **Help → Install New Software**
8. In the dropdown menu next to **"Work with"** sellect the codename of the Eclipse you are using
<br/>Currently it is **Neon**
9. Under **Programming Languages** select **Eclipse Java Development Tools**
10. Click on **Next** → **Next** → **Accept** → **Finish**
11. Once Eclipse Restarts go back to **Install New Software**
12.  Click on **add** and enter:
 <br/>Name: **FRC**
 <br/>Location: **http://first.wpi.edu/FRC/roborio/release/eclipse/**
13. Under **WPILib Robot Development** sellect **Robot Java Development**
14. Click on **Next** → **Next** → **Accept** → **Finish** and allow it to install
 <br/>If you get a security warning, just click OK
 <br/>__**Linux** skip to Step 20__
15. Go to **Window** → **Preferences**
16. In preferences expand **Java** and click on <b>Installed JREs**
17. Click **Add** → **Standard VM** → **Next**
18. Click **Directory...** and find the directory of the JDK you just installed.<br/>
    **Ex:** In Windows I would go to **C:\Program Files\Java** and sellect **jdk1.8.0_101** 
 <br/>**Warning** sellect your **JDK** folder not the JRE
19. Then **select** the **jdk** you just added and click OK.
20. Finaly to generate the FRC Java library, create a **new frc project**
 1. Go to **File** → **New** → **Project**
 2. Go to **WPILib Robot Java Development** and click on **Robot Java Project**
 3. Enter in a random project name and click **Finish**
<br/>The name just has to not be empty
# Java IDE Preparations

### How to get the Requirements:
1. Go to **http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html**
2. Download the correct jdk for your system
3. Once installed go to **https://www.eclipse.org/downloads/eclipse-packages/**
4. Download **Eclipse IDE for C/C++ Developers**
5. Unzip the downloaded file
6. (This program does not install on your machine,
<br/> please place the entire unzipped folder where it is least likely to be deleted)
7. Run the file **Eclipse.exe**
8. Go to **Help → Install New Software**
9. In the dropdown menu next to **"Work with"** sellect the codename of the Eclipse you are using
<br/>Currently it is **Mars**
10. Under **Programming Languages** select **Eclipse Java Development Tools**
11. Click on **Next** → **Next** → **Accept** → **Finish**
12. Once Eclipse Restarts go back to **Install New Software**
13.  Click on **add** and enter:
 <br/>Name: **FRC**
 <br/>Location: **http://first.wpi.edu/FRC/roborio/release/eclipse/**
14. Under **WPILib Robot Development** sellect **Robot Java Development**
15. Click on **Next** → **Next** → **Accept** → **Finish** and allow it to install
 <br/>If you get a security warning, just click OK
16. Go to **Window** → **Preferences**
17. In preferences expand **Java** and click on <b>Installed JREs**
18. Click **Add** → **Standard VM** → **Next**
19. Click **Directory...** and find the directory of the JDK you just installed<br/>
    **Ex:** In Windows I would go to **C:\Program Files\Java** and sellect **jdk1.8.0_101** 
 <br/>**Warning** sellect your **JDK** folder not the JRE
20. Then **select** the **jdk** you just added and click OK
21. Finaly to generate the FRC Java library, create a **new frc project**
 1. Go to **File** → **New** → **Project**
 2. Go to **WPILib Robot Java Development** and click on **Robot Java Project**
 3. Enter in a random project name and click **Finish**
<br/>The name just has to not be empty
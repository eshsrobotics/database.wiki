### Hardware/Software
 - Computer
 - [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 - [Eclipse](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon3)
 - [Git](https://git-scm.com/downloads)
 - [FRC Eclipse Plugin/WPILib](http://first.wpi.edu/FRC/roborio/release/EclipsePluginsV2017.3.1.zip)
 - [FRC Java Programming Guide](https://s3.amazonaws.com/screensteps_live/exported/Wpilib/2078/40826/FRC_Java_Programming.pdf?1506886780)

### Installation
#### Universal instructions
 1. First, the download install the [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), You must accept the license agreement to continue to download.
 2. Then download & install [Git](https://git-scm.com/downloads).
 3. If your device will be running any code in C++, click [here](http://first.wpi.edu/FRC/roborio/toolchains/) and select the most recent version of the C++ Toolchains for your device.
 4. Go to [Eclipse](https://www.eclipse.org/downloads/eclipse-packages/)
 5. Download the Eclipse installer and then go to the right top application to update the installer. When the installer restarts then click on Eclipse IDE for Java Developers and install it.
 6. Start Eclipse, and allow it to use the default workspace.
 7. In Eclipse, select Window, then Preferences in the menu bar. If C/C++ is on the left side somewhere, skip to the next step. If not, close the Preferences window, select Help, then Install New Software. Click the dropdown and select "Neon" in the "Work With:" Section. Scroll down to Programming Languages and expand the section. Click the checkbox next to "C/C++ Development Tools". Click Next, and restart eclipse.
 8. Return to the Preferences menu. Choose Java Preferences, then Installed JREs. Make sure that the installed JDK is shown. If it isn't, click "Add", then select "Standard VM". Click "Next" and then "Directory". Find the JDK folder and click "OK" then "Finish".
 9. Restart Eclipse and Select "Help", then "Install new software". Press the "Add" button. In the Name box, type, "FRC Plugins". In location paste the following link: http://first.wpi.edu/FRC/roborio/release/eclipse/
 10. Click Next and select all folders. When it is done, close Eclipse.
 11. Install the CANTalon build libraries.
    - Download [CTRE library for Non-Windows](http://www.ctr-electronics.com//downloads/lib/CTRE_Phoenix_FRCLibs_NON-WINDOWS_v5.1.3.1.zip) or Download [CTRE library for Windows](http://www.ctr-electronics.com/downloads/installers/CTRE%20Phoenix%20Framework%20v5.1.3.1.zip)
    - If you downloaded the Non-windows version follow the steps in the Readme file. If you downloaded the Windows version then run the .exe file and you will be set.
    - When it is done you can create a new file in Eclipse and test to see if CTRE library is there by typing in "CTRE." and hit control space.
#### Additional Driver Station Instructions
These instructions require a Windows machine with Internet Explorer 11.
 1. Download the FRC driver station software.
 2. Install Microsoft Silverlight.
 3. Download the CTRE Lifeboat Imager.  We will use this to install a web application on the RoboRIO.
 4. Assign the ports using the [web interface](http://172.22.11.2).
 5. Redeploy the code using the driver station.

### Version control
Robotics programmers for the ESHS FRC team are expected to check their code into version control on a regular basis.  (The alternative, storing code on easily-misplaced USB sticks, has been tried in the past, and is completely untenable.)  At the time of writing, we are using Git for source control.

Please note that Git and GitHub are *not* the same thing, any more than "streaming video" and "YouTube" are the same thing.  GitHub's just the hosting provider we happen to be using right now.  Git is the source control system we'd use whether GitHub was accessible to us or not.

This wiki page you're reading right now is part of the database [database](https://github.com/eshsrobotics/database) Git repository.  We tend to use a separate wiki repository for each year's robot:
* [2016](https://github.com/eshsrobotics/2016bot)
* [2017](https://github.com/eshsrobotics/2017bot)
* [2018](https://github.com/eshsrobotics/2018bot)

If the repository does not yet exist and we need to check code in, please create it.

### Deploying

172.22.11.2
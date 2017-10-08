### Hardware/Software
 - Computer
 - [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 - [Eclipse](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon3)
 - [Git](https://git-scm.com/downloads)
 - [FRC Eclipse Plugin/WPILib](http://first.wpi.edu/FRC/roborio/release/EclipsePluginsV2017.3.1.zip)
 - [FRC Java Programming Guide](https://s3.amazonaws.com/screensteps_live/exported/Wpilib/2078/40826/FRC_Java_Programming.pdf?1506886780)

### Installation
 - First, the download install the [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), You must accept the license agreement to continue to download.
 - Then download & install [Git](https://git-scm.com/downloads).
 - If your device will be running any code in C++, click [here](http://first.wpi.edu/FRC/roborio/toolchains/) and select the most recent version of the C++ Toolchains for your device.
 - Download & install [Eclipse](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon3)
 - This download will create a zip file. Extract the file, the move the eclipse folder to a new file titled, "Eclipse".
 - Start Eclipse, and allow it to use the default workspace.
 - In Eclipse, select Window, then Preferences in the menu bar. If C/C++ is on the left side somewhere, skip to the next step. If not, close the Preferences window, select Help, then Install New Software. Click the dropdown and select "Neon" in the "Work With:" Section. Scroll down to Programming Languages and expand the section. Click the checkbox next to "C/C++ Development Tools". Click Next, and restart eclipse.
 - Return to the Preferences menu. Choose Java Preferences, then Installed JREs. Make sure that the installed JDK is shown. If it isn't, click "Add", then select "Standard VM". Click "Next" and then "Directory". Find the JDK folder and click "OK" then "Finish".
 - Restart Eclipse and Select "Help", then "Install new software". Press the "Add" button. In the Name box, type, "FRC Plugins". In location paste the following link: http://first.wpi.edu/FRC/roborio/release/eclipse/
 - Click Next and select all folders. 

### Version control
Robotics programmers for the ESHS FRC team are expected to check their code into version control on a regular basis.  (The alternative, storing code on easily-misplaced USB sticks, has been tried in the past, and is completely untenable.)  At the time of writing, we are using Git for source control.

Please note that Git and GitHub are *not* the same thing, any more than "streaming video" and "YouTube" are the same thing.  GitHub's just the hosting provider we happen to be using right now.  Git is the source control system we'd use whether GitHub was accessible to us or not.

This wiki page you're reading right now is part of the database [database](https://github.com/eshsrobotics/database) Git repository.  We tend to use a separate wiki repository for each year's robot:
* [2016](https://github.com/eshsrobotics/2016bot)
* [2017](https://github.com/eshsrobotics/2017bot)

If the repository does not yet exist and we need to check code in, please create it.
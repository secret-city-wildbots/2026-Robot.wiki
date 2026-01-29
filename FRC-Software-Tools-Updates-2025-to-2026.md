# **IMPORTANT**

This Wiki is for the start of kickoff season... All programs in this document will likely not have a 2026 version until the start of the 2026 season. 

# Overview

Below are the instructions for updating the FRC Software used for the _**2026 REBUILT Season**_. There will be sections describing what you will need to do depending on the following:

* Installing on a new system (nothing installed before)
* Updating an existing system (previous versions of tools are already installed)

## Installing FRC Game Tools 2026

### New System (Never installed before)

If you are installing these tools on a system where it has never been installed before you can following the instructions below.

1. [Download Game Tools](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#download-game-tools)
1. [Installation](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#installation)

### Existing System (Older version of software already installed)

If you are installing these tools on a system where older versions are installed you can following the instructions below.

1. [Uninstall Older Versions](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#uninstall-old-versions-recommended)
1. [Download Game Tools](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#download-game-tools)
1. [Installation](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html#installation)

## Installing WPILib 2026

Update information can be found [here](https://docs.wpilib.org/en/stable/docs/yearly-overview/yearly-changelog.html).

### New or Existing System

Multiple versions of WPILib can be installed on the same system. The installer will install the following tools:

* _**SmartDashboard**_ (quick use for testing)
* Shuffleboard
* RobotBuilder
* PathWeaver
* OutlineViewer
* Glass
* _**SysId**_ (PID Initial Tunning)
* _**roboRIOTeamNumberSetter**_ (RoboRIO Team Number Setter)
* _**DataLogTool**_ (Used with SysId)
* _**wpical**_ (Calibrating for April Tags)
* _**AdvantageScope**_ (quick use for graphing / testing swerve / testing controls)
* Elastic

Additional Components Installed along with the tools listed above. You can see the full list [here](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html#what-is-installed).

1. (Optional) [Uninstall Older WPILib Versions](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html#uninstalling)
1. [Download 2026 WPILib Installer](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html#downloading)
1. [Run Installer](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html#running-the-installer)

After installation you can convert/import your 2025 projects into the 2026 version. Note that doing this import will require some code / libraries to be updated and re-installed. 

3rd party libraries are added differently in 2026. You can read the updated docs [here](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#rd-party-libraries).

## Installing Path Planner

### New or Existing System

You can install new or updated versions of Path Planner following the docs [here](https://pathplanner.dev/home.html).

Note: This tool can be used to estimate time of travel.

##### TEST PATH: ~2.35 seconds of travel time
![2025_1st_gif](https://github.com/user-attachments/assets/66c85ac5-4362-49bd-84c6-686f6d855953)

## Installing Phoenix Tuner / REV Client 2026

### Phoenix Tuner

### New or Existing System

You can install new or updated versions of Phoenix Tuner following the docs [here](https://v6.docs.ctr-electronics.com/en/stable/docs/tuner/). And here's direct link to their [Microsoft Store](https://apps.microsoft.com/detail/9nvv4pwdw27z?hl=en-US&gl=US) page.

Note: This software can be used to update, configure, analyze, and control your Phoenix devices.

***

### REV Client

### New Systems (Never installed before)

To install REV Hardware Client (RHC) you can visit their [docs](https://docs.revrobotics.com/rev-hardware-client) in order to install the software. 

### Existing System (Older version of software already installed)

Follow the instructions below in order to get the latest version of RHC.

1. Open your REV Hardware Client software by pressing the Windows Key and typing in "REV Hardware Client".
2. After you open it, find the About tab at the top and open it.
3. Click "Check for Updates" and if you are able to download the newest version press "Download Update".

## Installing Git / TortoiseGit / Sourcetree 

### Git

### New Systems (Never installed before)

To install Git you can download [here](https://git-scm.com/downloads/win) in order to get a direct installation of x64 you can click [here](https://github.com/git-for-windows/git/releases/download/v2.48.1.windows.1/Git-2.48.1-64-bit.exe)

### Existing Systems (Older version of Git, and you need to update)

In order to update Git you want to first open Git Bash, and paste in the command `git clone https://github.com/git/git` and that will update your Git to the latest version

***

### TortoiseGit (optional)

### New Systems (Never installed before) & Existing Systems

To install TortoiseGit you can easily find their download page [here](https://tortoisegit.org/download/) and the direct x64 download [here](https://tortoisegit.org/download/) it is .msi but it will run the same as an .exe

### Existing Systems (Older version of TortoiseGit, and you need to update)

To update Tortoise get you want to press **Win+R** (hold windows key and R) and enter "TortoiseGitProc.exe" into the dialogue box. When this opens at the bottom left you can check for updates and update to the newest version from there. Or, you can just install TortoiseGit again through the links above and it will automatically  delete your previous installation of TortoiseGit.

***

### Sourcetree

### New Systems & Existing

To install Sourcetree you can follow this link [here](https://www.sourcetreeapp.com/download-archives), scroll down to "Windows" and install the latest version. 

If you already have it, to update there will be a little flag at the top right to update to the latest version.

***

### Limelight Hardware Manager 

# New Systems & Existing

To install Limelight Hardware Manager you can go [here](https://docs.limelightvision.io/docs/resources/downloads) and it should be the top link.

If you already have it, you can check the app for an update or go to the link and see if your version matches the newest one.
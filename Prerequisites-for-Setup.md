## These instructions are written for Windows machines connecting to the LooperLands repository.
Macs work too but the difference is you don't need WSL, or Ubuntu because Mac is already a Unix system.
Note that Macs may need to increase their memory in Docker Desktop: https://docs.docker.com/desktop/settings/mac/#advanced

### Please ensure that all Windows updates have been performed prior to starting to prevent any strange issues from occurring. 

**Important Note:** These instructions were written using Windows Pro operating systems. Attempts to make Windows Home edition resulted in numerous errors due to missing requirements. It may be possible to install all of the requirements individually but not without further testing.

**The steps must be completed in order presented, otherwise you may run into dependency issues resulting in various errors. You can stop and pick back up where you left off easily once you get through a section. You may need to re-open programs though.**

* Windows Pro Edition
     * Windows 10 Version 2004 (Build 19041) and higher
     * OR Windows 11
* GitHub
     * The repository (repo) that stores the source code and tracks all changes.
* Windows Subsystem for Linux (WSL)
     * WSL emulates Linux within Windows to allow for testing and development without requiring a dedicated Linux machine.
* Visual Studio (VS) Code
     * WSL Extension for VS Code
     * Docker Extension for VS Code
* Docker Desktop
     * Assists with running the "containerized code" necessary for development of LooperLands.
* Ubuntu Linux
     * Installed and configured through WSL.
     * Linux is an open-source operating system. Android is a modified version of Linux OS.
     * A few programs will be setup and configured within Ubuntu, including Python2, Node.js, and the cloning of the GitHub repo onto your local machine.
* Create and Configure SSH Keys between Ubuntu and GitHub
* Clone the GitHub Repo

### [Continue to the Windows Setup and Configuration](https://github.com/balkshamster/looperlands/wiki/Windows-Setup-and-Configuration)
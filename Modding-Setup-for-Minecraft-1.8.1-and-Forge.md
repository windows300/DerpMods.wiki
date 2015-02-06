#Basic Setup for Minecraft 1.8.1 Modders#
**Note:** *If your not one of the 18.4 Million people who have bought Minecraft please do. We do not support piracy in this repository so [please buy](https://minecraft.net) it if you want to mod.*
##How to setup##
###Windows 7/8###
1. Install Java Development Kit from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (if you do not know about what to download, if your computer was made within last 4 years you probably have a 64 bit machine).  
2. Download the **Eclipse for Java developers** IDE from [here](https://www.eclipse.org/downloads/). You can use another IDE if you want but you will not find support regarding IDE differences from here if you do.  
3. Download the latest Forge for **Minecraft 1.8.1**. Forge downloads can be found [here](http://files.minecraftforge.net).
4. Extract the zip you got from Forge into a folder. Move your cursor to an empty spot in the file window. Hold **Shift** while you **Right Click** on the mouse. Select *Open Command Window Here*. Insert this command into the window: **gradlew setupDecompWorkspace eclipse** . It will run for a while depending on your Internet speed.
5. Go get a snack while you wait for step 4. You know coffee is good for programmers!
6. *Optional:* If you want to clone this or work on another GitHub repository install [GitHub for Windows](https://windows.github.com/). In the Github app you make a new Repo or select an existing one. When it asks for a folder navigate and select the folder where you installed forge (let's call it the Root Directory). In **Eclipse** you will see a folder named the project you made in the workspace window. Right click the folder and select under *Build Path* (the folder where you put the forge files), *Use folder as Src*.
7. Open up *Eclipse*. When it asks you for *Workspace* folder navigate to the *Root Directory* and select the folder called *eclipse*. **Note:** *I usually don't make this the default Workspace to open because I work on other projects and I can set the Workspace before it starts. If all your doing is modding with eclipse than go ahead set it as default Workspace.*
8. Your all setup now for modding.  

###Linux Instructions###

**Note:** *These instructions have been tested on the most recent versions of Ubuntu. It may or may not work on other Linux distro's depending on your OS base. On this repository we are only going to support Ubuntu.*  
1. Uninstall the OpenJDK if you have it installed (**YOU MUST DO THIS**).  
2. Install the official Oracle Java and JDK from [here](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) (they both get installed at the same time, beat that windows).  
3. Download Eclipse **for Java Developer** from [their website](https://www.eclipse.org/downloads/). Not sure what to download? If you have a computer within the last 4 or 5 years you probably have 64 bit so download the "Linux 64" version.  
4. Download the latest forge for 1.8.1 from <http://files.minecraftforge.net>. This is the ONLY official place for Forge. Extract it to a empty folder in somewhere. Open up a terminal window and navigate to the new folder. type **./gradlew setupDecompWorkspace eclipse** , it will run for a while depending on your Internet connection. 
5. If you want git install it via command line:  **sudo apt-get install git** should do it. Look online on how to use Git by command interface.
6. Unzip Eclipse somewhere and Open it. When it asks for a Workspace directory navigate to the place where you installed Forge. Then select the folder called eclipse.
7. Your all set up now!  

###Macs###  

We do not have a mac. Sorry we cannot help you. If you would like to donate one to the developers then contact Windows300.

##What to do next?##  
Come back soon to see our modding instructions.
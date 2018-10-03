This page explains how to install DesignSPHysics in Microsoft Windows and GNU/Linux.

## Requirements

For installing you will need:

  * FreeCAD 0.17 or higher: You can download it [in the FreeCAD official webpage](http://www.freecadweb.org/).
  * Microsoft Windows XP or higher or a GNU/Linux distribution
  * And, of course, the DesignSPHysics installer. You can find it in the [official website](http://design.sphysics.org/).

## Installing on Microsoft Windows
To install DesignSPHysics on Windows you need to unzip the installation files ([download them here](http://design.sphysics.org/)) in any folder. 

You should see 2 items, an 'installer.exe' file and a 'resource' folder. Just execute 'installer.exe' and you should see something like this:

<p align="center">
<img src="http://design.sphysics.org/wiki/lib/exe/fetch.php?w=400&tok=8d2702&media=installer-010a.png"/>
</p>

Just click the Install button and, if everything went fine, you should see a installation complete dialog.

That's it! DesignSPHysics is already installed. Just open FreeCAD and load the macro, and you're ready to go. Check the [Feature Reference](Feature-Reference) page to use the software.

## Installing on GNU/Linux
To install DesignSPHysics on GNU/Linux you need to unzip the installation files ([download them here](http://design.sphysics.org/)) in any folder. 

You should see 2 items, an 'installer' file and a 'resource' folder.

For security reasons is very probable that your GNU/Linux distribution does not give execution permission by default in executables, so open a terminal in the extracted folder and run: ''chmod +x installer''

Now, just execute 'installer' and you should see something like this:

<p align="center">
<img src="http://design.sphysics.org/wiki/lib/exe/fetch.php?w=400&tok=8a0fa5&media=installer-linux-010a.png"/>
</p>

Just click the Install button and, if everything went fine, you should see a installation complete dialog.

That's it! DesignSPHysics is already installed. Just open FreeCAD and load the macro, and you're ready to go. Check the [Feature Reference](Feature-Reference) page to use the software.

## Manually Install

To install DesignSPHysics manually you need to unzip the installation files ([download them here](http://design.sphysics.org/)) in any folder.

Unpackage release-windows.zip or release-linux.tar.gz, choose 'resource' folder and rename the folder to 'DesignSPHysics'. Then copy the folder to the Mod folder of the FreeCAD installation directory.

By default, for example, in Windows, it is located in %appdata%/FreeCAD/Mod or in Linux in ~/.FreeCAD/Mod

Next open the folder and copy the file DesignSPHysics.FCMacro into the FreeCAD macro directory (%appdata%/FreeCAD/Macro on Windows; ~/.FreeCAD/Macro on GNU/Linux).

That's it! DesignSPHysics is already installed. Just open FreeCAD and load the macro, and you're ready to go. Check the [Feature Reference](Feature-Reference) page to use the software.
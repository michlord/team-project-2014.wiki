# Installation instructions

## Makefiles-based project
Run ``cmake-gui`` and specify project path and build path.
![](http://i.imgur.com/CtgWIAh.png)

Add new entry - SFML_ROOT. Type: Path, Value: Path-to-sfml-installation.
![](http://i.imgur.com/1s4SH9q.png)

Press ``Configure`` and then ``Generate``.
![](http://i.imgur.com/bcSqaHM.png)

Go to the project build directory and run ``make`` then run ``game.exe``. Notice that the necessary dlls have been copied for you.
![](http://i.imgur.com/qauogYv.png)

## QtCreator project

In the menu bar select ``File->Open File or Project...``.
Select CMakeLists.txt from the project root.
![](http://i.imgur.com/By33uxM.png)

In ``Arguments`` specify ``-DSFML_ROOT:PATH=<SFML_PATH_ON_YOUR_SYSTEM>``
Press ``Run CMake`` and then press it again.
![](http://i.imgur.com/afNS1cd.png)
![](http://i.imgur.com/LTOOibn.png)

You can run the project.
![](http://i.imgur.com/Um1oVS8.png)
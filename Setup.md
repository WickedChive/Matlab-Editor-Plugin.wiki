# General
* you need Matlab, at least 2014a (i only tried from 2014a to 2016b_pre)
* you need to download the matconsolectl package here https://mvnrepository.com/artifact/com.diffplug.matsim/matconsolectl/4.4.2 (is included in [download](https://github.com/GavriYashar/Matlab-Editor-Plugin/releases) page).

 > matconsolectl: All code up to tags/original: Copyright (c) 2013, Joshua Kaplan)

# Installation
* download the jar files from the latest release ([V1.01](https://github.com/GavriYashar/Matlab-Editor-Plugin/releases)). Make sure that there is only one of each jar file in destination folder. If you rename them make sure that the name begins with `MEP` or with `matconsolectl`
* execute `MEP_V####.jar` or follow the [Manual Installation](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Setup#manual-installation)

## Installer
[[https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Installer.PNG]]

* red means location is invalid either one or both `*.jar` files or `javaclasspath.txt` is not found.
* browse to the location of `*.jar` files, or the `javaclasspath.txt`
  * if there is no `javaclasspath.txt` type `winopen(prefdir)` and create a `javaclasspath.txt` file ([Matlab Help](https://de.mathworks.com/help/matlab/matlab_external/bringing-java-classes-and-methods-into-matlab-workspace.html#f111065)).
* choose an installation directory for MEP

### What it does
The Installer will copy both `*.jar` files and `*.properties` to desired location and will modify the `javaclasspath.txt` accordingly.

## Manual Installation
* Copy both jar files to desired location. e.g.: `C:\Programme\Matlab\MEP\`
* Open `MEP_*.jar` with any archive viewer (e.g. 7zip).
  * copy `DefaultProps.properties` from properties folder and insert it in the same folder as the `*.jar` files.
  * copy `DefaultProps.properties` and rename it to `CustomProps.properties`.
  * to enable live templates follow the instructions found [here](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#setup)
* Type `edit javaclasspath.txt` in matlab and add both of `*.jar` files 
  * optionally you can add them dynamically with `javaaddpath('C:\Programme\Matlab\MEP\*.jar')`, just 
make sure to add matconsolectl before MEP)
  * if there is no javaclasspath.txt type `winopen(prefdir)`, create a `javaclasspath.txt` file ([Matlab Help](https://de.mathworks.com/help/matlab/matlab_external/bringing-java-classes-and-methods-into-matlab-workspace.html#f111065))
* restart Matlab (if static path was chosen)
* continue with the sections below

## Modifying Matlab's startup
If you want to start this plugin on every startup of Matlab you have to modify `startup.m`. Add the following:
```Matlab
    at.justin.matlab.Start.start('<path>/CustomProps.properties', ...
                                 '<path>/DefaultProps.properties');
```

## Creating custom key press callbacks in editor
create `MyKeyReleaseFunction.m` in Matlab's search path
 ```Matlab
    function out = MyKeyReleaseFunction(keyEvent)
        if nargin == 0; out = []; return; end
        % this is necessary, the first thing happen is trying find out whether 
        % the passed function is a valid matlab function or not
        import at.justin.matlab.editor.*
        ctrlFlag = KeyEventWrapper.ctrlFlag(keyEvent);
        shiftFlag = KeyEventWrapper.shiftFlag(keyEvent);
        altFlag = KeyEventWrapper.altFlag(keyEvent);
        ctrlShiftFlag = ctrlFlag && shiftFlag && ~altFlag;
        ctrlShiftAltFlag = ctrlFlag && shiftFlag && altFlag;
        ctrlOnlyFlag = KeyEventWrapper.ctrlOnlyFlag(keyEvent);
        shiftOnlyFlag = KeyEventWrapper.shiftOnlyFlag(keyEvent);
        altOnlyFlag = KeyEventWrapper.altOnlyFlag(keyEvent);

        isEditor = KeyEventWrapper.isEditor(keyEvent);
        isCmdWin = KeyEventWrapper.isCmdWin(keyEvent);
     
        if altOnlyFlag && evnt.getKeyCode == evnt.VK_INSERT
            fprintf('ALT + INSERT\n')
            out = 1;
        end
```
after that go to your `startup.m` file and add this line 
```Matlab
    ea = at.justin.matlab.editor.EditorApp.getInstance();
    ea.addMatlabCallback('MyKeyReleaseFunction');
```

Now it (`startup.m`) should look like this:
```Matlab
    at.justin.matlab.Start.start('<path>/CustomProps.properties', ...
                                 '<path>/DefaultProps.properties');
    ea = at.justin.matlab.EditorApp.getInstance();
    ea.addMatlabCallback('MyKeyReleaseFunction');
```

# Uninstall
* Type `edit javaclasspath.txt` and remove the lines containing `MEP_*.jar` and `matconsolect*.jar`.
* remove necessary lines from `startup.m`
* close Matlab
* remove files from installation folder

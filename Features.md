# Default Keyboard Shortcuts
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>V</kbd>: opens [ClipboardStack](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#clipboard-stack)
* <kbd>CTRL</kbd> + <kbd>F2</kbd>: opens [FileStructureViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#file-structure)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>F12</kbd>: opens : opens [BookmarksViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#bookmarks)
(if <kbd>CTRL</kbd> + <kbd>F2</kbd> is default for bookmarks)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>D</kbd>: Duplicates current line
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>Y</kbd>: Deletes current line
* <kbd>ALT</kbd> + <kbd>INSERT</kbd>: [LiveTemplatesViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#viewer)
* <kbd>CTRL</kbd> + <kbd>SPACE</kbd>: [quick searches](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#quick-search) live templates
* <kbd>SHIFT</kbd> + <kbd>F9</kbd>: executes current line

# Duplicate or Remove current line
to **duplicate** current line press <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>D</kbd>, and to **remove** current line press <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>Y</kbd>

# Auto Detail Viewer
when switching files in matlab the detail viewer will be updated automatically. Changing the state of the Checkbox (see image) will automatically toggle this behavior.
![AutDetailViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/DetailViewer.PNG)

# File Structure 
Opened via <kbd>CTRL</kbd> + <kbd>F12</kbd>, showing either sections or functions, pressing <kbd>CTRL</kbd> +  <kbd>R</kbd> toggles regex search.
 <kbd>DOUBLE LMB</kbd> or <kbd>ENTER</kbd> will jump to that line and will close the window. <kbd>ESC</kbd> will exit without jumping to any line.
It'll also display documentation lines of currently selected function. Three icon sets are available (`Matlab`, `IntelliJ`, `Eclipse`) to display properties of functions.

![FileStructure](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/FileStructure3.PNG)

# Clipboard Stack
Every <kbd>CTRL</kbd> + <kbd>C</kbd> while in Matlab's editor will be stored in the Clipboard stack. This way up to 10 copied texts can be stored.
Pressing <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>V</kbd> willopen up the window. <kbd>UP</kbd> or <kbd>DOWN</kbd> will select desired string to insert pressing <kbd>ENTER</kbd> or performing a <kbd>DOUBLE LMB</kbd> will insert and close the window on currently selected place (line and column in Matlab's editor). <kbd>ESC</kbd> will exit without inserting anything to Matlab's editor.

![ClipboardStack](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/ClipboardStack.PNG)

# Preferences
* MEP is on static path:
  * Preferences can changed in Matlab's default preference window
* MEP is on dynamic path:
  * execute: `p = at.justin.matlab.prefs.PrefsWindow.getInstance(); p.showDialog();`
  * or change properties with any text editor

![Preferences](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Preferences.PNG)

# Bookmarks
Every `Bookmark` added will be stored in the BookmarksViewer. Pressing `<BOOKMARK SHORTCUT> (<kbd>SHIFT</kbd> toggled) will open up the window. 
E.g.: <kbd>CTRL</kbd> + <kbd>F2</kbd> (default) will toggle bookmarks in editor so <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>F2</kbd> will open BookmarksViewer. <kbd>ESC</kbd> will exit the window. Bookmarks are stored and will be restored if an Editor or Matlab has been closed and opened again.
![BookmarksViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Bookmarks.PNG)
## FYI
Editing matlab source code outside of matlab (e.g. notepad, or any version control system like git) will not update bookmarks and might render them useless.

# Custom keyrelease functions
create a Matlab function e.g. `MyKeyReleaseFunction`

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

add your function to the callbackstack:

```Matlab
     ea = at.justin.matlab.editor.EditorApp.getInstance();
     ea.addMatlabCallback('MyKeyReleaseFunction');
```

# Live Templates
Follow [this link](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates)

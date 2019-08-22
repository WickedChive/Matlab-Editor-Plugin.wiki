# Default Keyboard Shortcuts
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>V</kbd>: opens [ClipboardStack](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#clipboard-stack)
* <kbd>CTRL</kbd> + <kbd>F12</kbd>: opens [FileStructureViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#file-structure)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>F2</kbd>: opens [BookmarksViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#bookmarks)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>D</kbd>: [Duplicates current line](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#duplicate-or-remove-current-line)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>Y</kbd>: [Deletes current line](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#duplicate-or-remove-current-line)
* <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>ARROW UP</kbd>: [Moving current lines up](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#moving-current-lines-up-or-down)
* <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>ARROW DOWN</kbd>: [Moving current lines down](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#moving-current-lines-up-or-down)
* <kbd>ALT</kbd> + <kbd>INSERT</kbd>: [LiveTemplatesViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#viewer)
* <kbd>CTRL</kbd> + <kbd>SPACE</kbd>: [quick searches](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#quick-search) live templates
* <kbd>SHIFT</kbd> + <kbd>F9</kbd>: executes current line
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>T</kbd>: Opens [recently closed editors viewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#recently-closed-editor)
* <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>H</kbd>: [Local History viewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Features#local-history)

#### Customizing Shortcuts
To customize shortcuts you've to manually edit your custom `.properties` file. Given MEP-Shortcuts should not interfere with Matlab's internal shortcuts. An exemption may be <kbd>CTRL</kbd>+<kbd>C</kbd>. Once changed you've to restart Matlab. Be reminded that I don't verify properties yet ([#14](https://github.com/GavriYashar/Matlab-Editor-Plugin/issues/14)).
For a complete list of Keyboard Constants follow this link: [docs KeyEvent](https://docs.oracle.com/javase/7/docs/api/java/awt/event/KeyEvent.html)




# Duplicate or Remove current line
to **duplicate** current line press <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>D</kbd>, and to **remove** current line press <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>Y</kbd>
![duplicate delete line](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/DuplicateDeleteLines.gif)


# Moving current lines up or down
to move **down** press <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>ARROW DOWN</kbd>, and to move **up** press <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>ARROW UP</kbd>
![lines up down](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/MoveLines.gif)



# Navigation History
Every click, every editor opened will be added to a stack. If you have a 5-Button Mouse you can use the forward and backward button to move through your navigation history. On default 50 locations will be stored. Be reminded that Matlab is awkwardly selecting the line with forward/backward button. It just looks weird and does not affect navigating.



# Execute current lines
with <kbd>SHIFT</kbd> + <kbd>F9</kbd> you can execute the line(s) the cursor is currently on w/o selecting the whole line.
e.g.; (`| == cursor`)
``` Matlab
% My Script
a = 1; |
```
if you press <kbd>F9</kbd> nothing would happen, with <kbd>SHIFT</kbd> + <kbd>F9</kbd> it would select `a = 1;` and execute the selection.
![lines up down](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/ExecuteCurrentLines.gif)



# Auto Detail Viewer / Switch Current Folder
Switching editor tabs will update current folder and detail viewer. This behaviour can be directly changed in the detail viewer bar. Use ![dvA](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/resources/icons/detail_viewer_A_16.png) to toggle detail viewer and ![gfA](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/resources/icons/go_to_folder_A_16.png) to toggle follow cuurent editor.
![AutDetailViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/AutoSwitchCurrentFolderDetails.gif)


# VarDiff
Compares two Variables in Workspace ([inspired by VarDiff](http://de.mathworks.com/matlabcentral/fileexchange/64897-vardiff) by [Mikhail](https://de.mathworks.com/matlabcentral/profile/authors/2945398-mikhail))

![vardiff_context](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Vardiff_context.png)
![vardiff_comp](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Vardiff_comp.png)



# File Structure 
Opened via <kbd>CTRL</kbd> + <kbd>F12</kbd>, showing either sections or functions, pressing <kbd>CTRL</kbd> +  <kbd>R</kbd> toggles regex search.
 <kbd>DOUBLE LMB</kbd> or <kbd>ENTER</kbd> will jump to that line and will close the window. <kbd>ESC</kbd> will exit without jumping to any line.
It'll also display documentation lines of currently selected function. Three icon sets are available (`Matlab`, `IntelliJ`, `Eclipse`) to display properties of functions. File Structure currently only supports "+Classes", "@Classes" are currently handled as functions.

![FileStructure](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/FileStructureSearch.gif)

# Clipboard Stack
Every <kbd>CTRL</kbd> + <kbd>C</kbd> while in Matlab's editor will be stored in the Clipboard stack. This way up to 10 copied texts can be stored.
Pressing <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>V</kbd> willopen up the window. <kbd>UP</kbd> or <kbd>DOWN</kbd> will select desired string to insert pressing <kbd>ENTER</kbd> or performing a <kbd>DOUBLE LMB</kbd> will insert and close the window on currently selected place (line and column in Matlab's editor). <kbd>ESC</kbd> will exit without inserting anything to Matlab's editor.

![ClipboardStack](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/ClipboardStack.PNG)

# Preferences
* The Preference Dialog is ... bad... for now use any text editor and edit `.properties` directly
* MEP is on static path:
  * Preferences can changed in Matlab's default preference window
* MEP is on dynamic path:
  * execute: `at.mep.Start.openPrefsPanel();` or `p = at.mep.prefs.PrefsWindow.getInstance(); p.showDialog();`
  * or change properties with any text editor

![Preferences](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Preferences.PNG)

# Bookmarks
Every `Bookmark` added will be stored in the BookmarksViewer. <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>F2</kbd> will open BookmarksViewer. <kbd>ESC</kbd> will exit the window. Bookmarks are stored and will be restored if an Editor or Matlab has been closed and opened again.
![BookmarksViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Bookmarks.PNG)
* **MAKE SURE** that you've removed Matlab's shortcut for Bookmarks (`preferences>Matlab>Keyboard>Shortcut>Set/Clear Bookmark`), and set desired shortcut in `.properties` file
## FYI
Editing matlab source code outside of matlab (e.g. notepad, or any version control system like git) will not update bookmarks and might render them useless.


# Recently closed editor
With <kbd>CTRL</kbd> + <kbd>SHIFT</kbd> + <kbd>T</kbd> you can access the recently closed editors to reopen them.
![RecentlyClosed](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/RecentlyClosed.PNG)

# Dockable Windows
Windows are dockable if `feature.enableDockableWindows` is set to `true` ([Properties](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/resources/properties/DefaultProps.properties))
![DockableWindows](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/DockableWindows.png)
![DockableWindows](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/DockableWindows.gif)

# Custom key-release functions
follow this link: [Custom key-release](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Setup#creating-custom-key-press-callbacks-in-editor)

# Local History
opens up local history viewer. On default Matlab's difference viewer is used. File changes are being stored on <kbd>CTRL</kbd> + <kbd>S</kbd>. To setup click [here](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Local-History-Setup)

# Live Templates
Follow [this link](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates)

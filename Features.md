# Auto Detail Viewer
when switching files in matlab the detail viewer will be updated automatically. Changing the state of the Checkbox (see image) will automatically toggle this behavior.
![AutDetailViewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/DetailViewer.PNG)

# File Structure 
Opened via `CTRL + F12`, showing either sections or functions, pressing `CTRL + F12` again toggles regex search.
Pressing `ARROW UP` or `ARROW DOWN` while in the text field will automatically jump to that line in editor (so does clicking). `Double Click` or `ENTER` will jump to that line and will close the window.  `ESC` will exit without jumping to any line.

![FileStructure](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/FileStructure2.PNG)

# Clipboard Stack
Every `CTRL + C` while in Matlab's editor will be stored in the Clipboard stack. This way up to 10 copied texts can be stored.
Pressing `CTRL + SHIFT + V` will open up the window. `ARROW UP` or `ARROW DOWN` will select desired string to insert pressing `ENTER` or performing a `Double Click` will insert and close the window on currently selected place (line and column in Matlab's editor). `ESC` will exit without inserting anything to Matlab's editor.

![ClipboardStack](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/ClipboardStack.PNG)

# Preferences
Preferences can now be changed in Matlab's default preference window
![Preferences](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/Preferences.PNG)
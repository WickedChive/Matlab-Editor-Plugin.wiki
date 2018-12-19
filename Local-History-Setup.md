Only available in a currently not released Version (V1.35)

## Update `*.properties`
* set `feature.enableLocalHistory` to `true`
* set `localHistory.daysToKeep` to desired scalar positive non zero integer value.
  * This value represents how long changes are stored in days.
  * default value is `5` days
* set `kb.localHistory` to desired keyboard shortcut
* set `kb.save` to a value that matches your keyboard save shortcut.
  * default value is `CONTROL + S`
* set `localHistory.command` to desired diff viewer
  * on default the Matlab diffviewer is used: 
 `com.mathworks.comparisons.main.ComparisonUtilities.startComparison($LOCALJAVA, $REMOTEJAVA)`
  * to use [kdiff3](http://kdiff3.sourceforge.net/): `"C:/.../kdiff3.exe" "$LOCAL" "$REMOTE"`
  * to use [vscode](https://code.visualstudio.com/): `"C:/.../code.exe" --diff "$LOCAL" "$REMOTE"`
  * to use [meld](http://meldmerge.org/): `"C:/.../meld.exe" "$LOCAL" "$REMOTE"`


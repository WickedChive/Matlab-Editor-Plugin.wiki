* MEPR is not initialized during Matlab startup. Try one of the following:
    * execute `at.justin.matlab.prefs.Settings.getProperty('path.mepr.rep')`, check both values `path.mepr.rep` and `path.mepr.var`, if the return value looks weird, fix it in your `CustomProps.properties` file.
    * try restarting Matlab
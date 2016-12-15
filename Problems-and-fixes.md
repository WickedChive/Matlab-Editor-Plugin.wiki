* MEPR is not initialized during Matlab startup 
    * execute `at.justin.matlab.prefs.Settings.getProperty('path.mepr.rep')`, if the return value looks weird, fix the path in your `CustomProps.properties` `path.mepr.rep` and `path.mepr.var`.
    * try restarting Matlab
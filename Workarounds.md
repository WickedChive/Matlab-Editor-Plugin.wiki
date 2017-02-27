* MEPR is not initialized during Matlab startup. Try one of the following:
    * execute `at.justin.matlab.prefs.Settings.getProperty('path.mepr.rep')`, check both values `path.mepr.rep` and `path.mepr.var`, if the return value looks weird, fix it in your `CustomProps.properties` file. [[Install](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Setup#installer), [Manual Installation](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Setup#manual-installation)]
    * try restarting Matlab
* Matlab won't start after Installing MEP (static path)
    * try adding `pause(10)` `in startup.m` before starting MEP ([#51](https://github.com/GavriYashar/Matlab-Editor-Plugin/issues/51))
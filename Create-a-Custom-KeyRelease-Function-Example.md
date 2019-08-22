# Move Lines Up/Down
FYI: I've written this without Matlab. I did not have the time to test this yet. If there is a bug (highly probable) I'm sorry, see if you can fix it, if so write me an email with the fix and i'll update this page

## `startup.m`
```Matlab
    import at.mep.util.*;
    import at.mep.editor.*;

    ctrl = true;
    shift = true;
    alt = true;
    
    % Move Lines Down
    ks_MoveLinesDown = KeyStrokeUtil.getKeyStroke(java.awt.event.KeyEvent.VK_INSERT, ~ctrl, shift, ~alt, false);
    EditorApp.addMatlabCallback('ks_MoveLinesDown_function', ks_MoveLinesDown, 'ks_MoveLinesDown_function');
```



```Matlab
    function out = MyKeyReleaseFunction(actionEvent)
        if nargin == 0; out = []; return; end
        % this is necessary, the first thing happen is trying find out whether 
        % the passed function is a valid matlab function or not
        % assignin('base','actionEvent',actionEvent)
        fprintf('ALT + INSERT\n')
        out = 1;
```
* I strongly advise you not to debug these functions via keyboard command (matlab will most likely freeze). Instead call it from command line. If you need access to `actionEvent` use `assignin('base','actionEvent',actionEvent)`

after that go to your `startup.m` file and add these lines
```Matlab
    import at.mep.util.*;
    import at.mep.editor.*;

    ctrl = true;
    shift = true;
    alt = true;

    ks_MyKeyReleaseFunction = KeyStrokeUtil.getKeyStroke(java.awt.event.KeyEvent.VK_INSERT, ~ctrl, ~shift, alt, false);
    EditorApp.addMatlabCallback('MyKeyReleaseFunction', ks_MyKeyReleaseFunction , 'MyKeyReleaseFunction');
```

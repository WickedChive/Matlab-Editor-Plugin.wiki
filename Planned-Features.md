# String replacement commands
Files (.txt or .m) which have default strings inside e.g.:

This file is named `MEPSRC_SC`.
```Matlab
   %% MESRCBEGIN
   % fügt automatisch Datum und Autor ein
   %
   % V1.0 | 2014-06-11 | Andreas Justin    | Ersterstellung
   %% MESRCEND
   % ${DATE}, ${AUTHORLONG}, ${COMPANY}
```

then Typing `%SC%` in matlab's editor will insert `% YYYY-MM-DD, FirstName LastName, COMPANY`.

# Bookmarks
Managing bookmarks, storing them naming them automatically add stored bookmarks (if file is opened).
If a file with stored bookmarks is opened automatically adding bookmarks to bookmarkbar.

(DONE - Future release)


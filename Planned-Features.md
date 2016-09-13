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

# Make foolproof
At the moment settings are not checked. Entering invalid or insane values will probably throw tons of errors or might crash the system as a whole (if this happens... Well done)

# find a way to unit test it.
Seriously I should find a way.
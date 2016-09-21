# Setup
If you where running the installer live templates should be inside your installation folder of MEP. If not
open MEP with any archive viewer (e.g. 7zip) and copy `Replacements` folder in the same directory as MEP*.jar

# How to use Live Templates
I've delivered some basic templates for you as examples. You can either insert them via the Viewer (see [Viewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/wiki/Live-Templates#viewer)) or typing the command directly e.g. `%THIS%`.

# Viewer
The viewer is opened via <kbd>CTRL</kbd> + <kbd>INSERT</kbd> command. You can search by text, or by tags you've given.
Pressing <kbd>Enter</kbd>, or the "Insert" button will insert text at cursor position in currently active editor.
<kbd>UP</kbd> or <kbd>DOWN</kbd> will select previous/next element in list.

![Live Templates Viewer](https://github.com/GavriYashar/Matlab-Editor-Plugin/blob/master/wikiStuff/LiveTemplateViewer.png)

The "Edit" button will open up the selected template in Matlab.
The "New Action" button will create a new template.

# Creating Templates
Open up the TemplateViewer (<kbd>CTRL</kbd> + <kbd>INSERT</kbd>) and press the "New Action" button, and insert a name for your template (note actions are case insensitive). Pressing ok will create the Template with following content.
```Matlab
  %% MEPRBEGIN
  % One line description here please.
  %
  % Tags: Tag1, Tag2
  %
  % V1.0 | ${DATE} | ${AUTHORLONG} | Creation
  %% MEPREND
  %% FUNCHANDLEBEGIN
  $VAR_1$ ${@()questdlg('question?)','title','answer1','answer2','answer3')}
  %% FUNCHANDLEEND
  
  %% custom variables inside this live templates
  var1 = $VAR_1$
```
## Block Comment
`%% MEPRBEGIN` and `%% MEPREND` are block comments, everything between these two lines will be ignored and not inserted.
`% One line description here please.` the first line represents a short comment displayed in the LiveTemplateViewer to make it easier for you to find desired templates
`% Tags:` defines a line to give the templates some tags to filter them in the LiveTemplateViewer
## Function block
`%% FUNCHANDLEBEGIN` and `%% FUNCHANDLEEND` defines a function handle block. to work properly a function handle has to return a string (char).
`$VAR_1$` defines a variable (only for this template) for the return value of the declared function handle.
# Variables
Variables are simple Matlab functions (they have to be executable to work properly).
`${DATE}` calls a variable found in `<install dir of MEP>/Replacements/MEPV_DATE.m`
As example:
```Matlab
    function txt = MEPV_REV(txt)
    % Revision
    %% EXAMPLES
    %{
    % %rev(3.4)% ->
    %  txt = '${REV(3.4)}'
    %  text = MESRV_REV(txt)
    %
    %  returns the following
    %      text =
    %      % V3.4 | 2014-06-16 | Andreas Justin      | Commentary
    %      %
    % %rev%
    %  txt = '${REV}'
    %  text = MESRV_REV(txt)
    %  returns the following
    %      text =
    %      % V#.# | 2014-06-16 | Andreas Justin      | Commentary
    %      %
    %
    %}
    %% REVISIONS
    % V1.0 | 2014-06-12 | Andreas Justin      | Creation
    %
    expr = '\$\{(REV)\(?(\d*\.?\d*)\)?}';
    m = regexp(txt,expr,'tokens','once');
    if ~isempty(m) && ~isempty(m{1})
        refNum = '#.#';
        commentary = 'Commentary';
        if ~isempty(m{2});
            refNum = m{2};
            if strcmp(refNum,'1.0'); commentary = 'Creation'; end
        end
        fieldAuthor = blanks(19);
        nameAuthor = getenv('username');
        fieldAuthor(1:numel(nameAuthor)) = nameAuthor;
        newText = sprintf('%% V%s | %s | %s | %s\n%%', refNum, datestr(now,'yyyy-mm-dd'), fieldAuthor, commentary);
        txt = regexprep(txt, expr, newText);
    end
```    
    


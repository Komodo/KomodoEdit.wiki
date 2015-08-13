# <a name="macroapi_top" id="macroapi_top">Macro API</a>

## <a name="macroapi_overview" id="macroapi_overview">The Komodo Macro API</a>

Macros in Komodo can be written in JavaScript or Python. The Macro API for JavaScript is a subset of the [Komodo JavaScript API](komodo-js-api). Python macros have access to the [XPCOM](http://www.mozilla.org/projects/xpcom/) interface. The `komodo.` namespace for macro functions is deprecated, but currently still available for supporting older macros and providing functions in Python for which there are not direct equivalents in XPCOM.

The interfaces for the two macro languages are described separately:

*   **[JavaScript Macros](#macroapi_js)**
*   **[Python Macros](#macroapi_py)**

### Warning

The macro system is a powerful mechanism by which Komodo users can execute arbitrary code inside the Komodo process. It is easy for novices to write macros that can significantly disrupt Komodo's behavior, leading to instability and data loss. Avoid experimenting with macros while working with important files.

Of particular note:

*   Macros that never terminate (for example, due to infinite loops) can hang Komodo.
*   Macros that modify the buffer should never be run in the background, as multiple threads accessing the editor object could cause crashes.
*   Macros that modify the [scimoz](#macroapi_scimoz) object should be written with care, to avoid data loss.

### Feedback

The Komodo JavaScript API is under active development. If you have questions or feedback about the API, please post to the [Komodo Forums](http://forum.komodoide.com/).

The API described below may change in future releases (we will of course try to minimize backwards-incompatible changes).

## <a name="macroapi_js">JavaScript Macros</a>

For macros, the most important parts of the Komodo JavaScript API are:

*   The `ko.views.manager.currentView` object which contains:
    *   The [`scimoz`](#macroapi_scimoz) object for manipulation of code buffers.
    *   The [`koDoc`](#macroapi_koDoc) object for manipulation of documents in memory.
    *   The [`koDoc.file`](#macroapi_file) object, corresponding to files on disk.
*   The [`ko.commands.doCommand(...)`](#macroapi_doCommand) function to execute Komodo [commands](commandid).
*   The [`ko.open.URI(...)`](#macroapi_openURI) function to open a local or remote file using a URI.
*   The [`ko.projects.findPart(...)`](#macroapi_findPart) function to find other components (snippets, run commands, other macros, etc).
*   The `ko.interpolate` object which contains:
    *   The [`interpolateString(...)`](#macroapi_interpolate) function for evaluation of [interpolation codes](shortcuts#shortcuts_all_codes)
    *   The [`getWordUnderCursor()`](#macroapi_getWordUnderCursor) function to retrieve the word under the editing cursor.
*   The [`ko.run.runEncodedCommand(...)`](#macroapi_runencodedcommand) function to open a local or remote file using a URI.

### <a name="macroapi_scimoz" id="macroapi_scimoz">ko.views.manager.currentView.scimoz</a>

The `ko.views.manager.currentView.scimoz` object corresponds to the main text editing widget that contains and manipulates files in the Editor Pane. It is a thin wrapper around the Scintilla widget, an open-source component written by Neil Hodgson ([www.scintilla.org](http://www.scintilla.org)).

The Scintilla API is large, complex and subject to change. This document only contains the calls most relevant to Komodo, and notes some common patterns of use relevant to changing the **editor** widget.

#### scimoz Attributes

<dl>

<dt><a name="currentPos" id="currentPos">int currentPos</a></dt>

<dd>The location (in character units) of the caret.</dd>

<dt><a name="anchor" id="anchor">int anchor</a></dt>

<dd>The location (in character units) of the selection anchor.</dd>

<dt><a name="text" id="text">string text</a></dt>

<dd>The contents of the buffer.</dd>

<dt><a name="selText" id="selText">string selText</a></dt>

<dd>The contents of the selection (readonly).</dd>

<dt><a name="scrollWidth" id="scrollWidth">long scrollWidth</a></dt>

<dd>The width of the scroll area (in pixels).</dd>

<dt><a name="xOffset" id="xOffset">long xOffset</a></dt>

<dd>The horizontal scroll position (in pixels) of the start of the text view.</dd>

<dt><a name="viewEOL" id="viewEOL">boolean viewEOL</a></dt>

<dd>Whether to show end-of-line markers or not.</dd>

<dt><a name="viewWS" id="viewWS">long viewWS</a></dt>

<dd>Whether to show whitespace characters (0: no, 1: yes).</dd>

<dt><a name="eOLMode" id="eOLMode">long eOLMode</a></dt>

<dd>The characters that are inserted when the user presses 'Enter': either 'CRLF' (0 - the default on Windows), 'CR' (1) or 'LF' (2 - the default on Linux).</dd>

<dt><a name="tabWidth" id="tabWidth">long tabWidth</a></dt>

<dd>The size of a tab as a multiple of the size of a space character.</dd>

<dt><a name="indent" id="indent">long indent</a></dt>

<dd>The size of indentation in terms of the width of a space.</dd>

<dt><a name="useTabs" id="useTabs">boolean useTabs</a></dt>

<dd>Whether indentation should be created out of a mixture of tabs and spaces (1) or be based purely on spaces (0).</dd>

<dt><a name="indentationGuides" id="indentationGuides">boolean indentationGuides</a></dt>

<dd>Whether to show indentation guides or not.</dd>

<dt><a name="firstVisibleLine" id="firstVisibleLine">readonly long firstVisibleLine</a></dt>

<dd>The line number of the first visible line in the text view.</dd>

<dt><a name="lineCount" id="lineCount">long lineCount</a></dt>

<dd>The number of lines in the text view.</dd>

<dt><a name="textLength" id="textLength">long textLength</a></dt>

<dd>The length of the current buffer in characters.</dd>

<dt><a name="targetStart" id="targetStart">long targetStart</a></dt>

<dd>The start of the target region; see [replaceTarget](#replaceTarget).</dd>

<dt><a name="targetEnd" id="targetEnd">long targetEnd</a></dt>

<dd>The end of the target region; see [replaceTarget](#replaceTarget).</dd>

<dt><a name="linesOnScreen" id="linesOnScreen">long linesOnScreen</a></dt>

<dd>The number of complete lines visible on the screen.</dd>

</dl>

#### scimoz Methods

<dl>

<dt><a name="emptyUndoBuffer" id="emptyUndoBuffer">void emptyUndoBuffer()</a></dt>

<dd>Empty the undo buffer.</dd>

<dt><a name="undo" id="undo">void undo()</a></dt>

<dd>Undo the last action.</dd>

<dt><a name="cut" id="cut">void cut()</a></dt>

<dd>Cut current selection.</dd>

<dt><a name="copy" id="copy">void copy()</a></dt>

<dd>Copy current current selection.</dd>

<dt><a name="paste" id="paste">void paste()</a></dt>

<dd>Replace current selection with the clipboard contents.</dd>

<dt><a name="clear" id="clear">void clear()</a></dt>

<dd>Clear current selection.</dd>

<dt><a name="replaceTarget" id="replaceTarget">long replaceTarget(in long length, in string text)</a></dt>

<dd>Replace the target text with the argument text. Text is counted so it can contain NULs. Returns the length of the replacement text..</dd>

<dt><a name="getTextRange" id="getTextRange">string getTextRange(in long min, in long max)</a></dt>

<dd>Return a range of characters from the current buffer.</dd>

<dt><a name="insertText" id="insertText">void insertText(in long pos, in string text)</a></dt>

<dd>Insert text at a specified position.</dd>

<dt><a name="colourise" id="colourise">void colourise(in long start, in long end)</a></dt>

<dd>Force the re-coloring of the specified range.</dd>

<dt><a name="getWCharAt" id="getWCharAt">wchar getWCharAt(in long pos)</a></dt>

<dd>Get the (Unicode) character at the specified position.</dd>

<dt><a name="addText" id="addText">void addText(in long length, in string text)</a></dt>

<dd>Add text to the end of the current buffer.</dd>

<dt><a name="selectAll" id="selectAll">void selectAll()</a></dt>

<dd>Select the entire buffer.</dd>

<dt><a name="gotoLine" id="gotoLine">void gotoLine(in long line)</a></dt>

<dd>Jump to the specified line.</dd>

<dt><a name="gotoPos" id="gotoPos">void gotoPos(in long pos)</a></dt>

<dd>Jump to the specified position in the buffer.</dd>

<dt><a name="deleteBack" id="deleteBack">void deleteBack()</a></dt>

<dd>Delete the character to the left of the cursor.</dd>

<dt><a name="newLine" id="newLine">void newLine()</a></dt>

<dd>Add a newline (note: this is a less 'smart' newline than can be obtained using `ko.commands.doCommand('cmd_newlineExtra')`.</dd>

<dt><a name="redo" id="redo">void redo()</a></dt>

<dd>Redo the last action.</dd>

<dt><a name="canRedo" id="canRedo">boolean canRedo()</a></dt>

<dd>There is an action that can be redone.</dd>

<dt><a name="beginUndoAction" id="beginUndoAction">void beginUndoAction()</a></dt>

<dd>Begin an undo block (see [note](#undoNote)).</dd>

<dt><a name="endUndoAction" id="endUndoAction">void endUndoAction()</a></dt>

<dd>End an undo block (see [note](#undoNote)).</dd>

<dt><a name="getColumn" id="getColumn">long getColumn(in long pos)</a></dt>

<dd>Get the column (0-based) of the specified position.</dd>

<dt><a name="getLineEndPosition" id="getLineEndPosition">long getLineEndPosition(in long line)</a></dt>

<dd>Get the position corresponding to the last character on the specified line (not including EOL characters).</dd>

<dt><a name="setSel" id="setSel">void setSel(in long start, in long end)</a></dt>

<dd>Make selection start at `start` and end at `end`.</dd>

<dt><a name="lineFromPosition" id="lineFromPosition">long lineFromPosition(in long pos)</a></dt>

<dd>Get the line number (0-indexed) from character position `pos`.</dd>

<dt><a name="positionFromLine" id="positionFromLine">long positionFromLine(in long line)</a></dt>

<dd>Get character position which begins the specified line.</dd>

<dt><a name="lineScroll" id="lineScroll">void lineScroll(in long columns, in long lines)</a></dt>

<dd>This will attempt to scroll the display by the number of columns and lines that you specify. Positive line values increase the line number at the top of the screen (i.e. they move the text upwards as far as the user is concerned). Negative line values do the reverse.</dd>

<dt><a name="scrollCaret" id="scrollCaret">void scrollCaret()</a></dt>

<dd>If the current position (this is the caret if there is no selection) is not visible, the view is scrolled to make it visible.</dd>

<dt><a name="lineLength" id="lineLength">long lineLength(in long line)</a></dt>

<dd>Return the length of the current line.</dd>

<dt><a name="replaceSel" id="replaceSel">void replaceSel(_string_)</a></dt>

<dd>Replace current selection with the text in the _string_.</dd>

<dt><a name="lineDown" id="lineDown">void lineDown()</a></dt>

<dd>Move cursor down one line.</dd>

<dt><a name="lineDownExtend" id="lineDownExtend">void lineDownExtend()</a></dt>

<dd>Extend selection down one line.</dd>

<dt><a name="lineUp" id="lineUp">void lineUp()</a></dt>

<dd>Move cursor up one line.</dd>

<dt><a name="lineUpExtend" id="lineUpExtend">void lineUpExtend()</a></dt>

<dd>Extend selection up one line.</dd>

<dt><a name="charLeft" id="charLeft">void charLeft()</a></dt>

<dd>Move cursor one character to the left.</dd>

<dt><a name="charLeftExtend" id="charLeftExtend">void charLeftExtend()</a></dt>

<dd>Extend selection one character to the left.</dd>

<dt><a name="charRight" id="charRight">void charRight()</a></dt>

<dd>Move cursor one character to the right.</dd>

<dt><a name="charRightExtend" id="charRightExtend">void charRightExtend()</a></dt>

<dd>Extend selection one character to the right.</dd>

<dt><a name="wordLeft" id="wordLeft">void wordLeft()</a></dt>

<dd>Move cursor one word to the left.</dd>

<dt><a name="wordLeftExtend" id="wordLeftExtend">void wordLeftExtend()</a></dt>

<dd>Extend selection one word to the left.</dd>

<dt><a name="wordRight" id="wordRight">void wordRight()</a></dt>

<dd>Move cursor one word to the right.</dd>

<dt><a name="wordRightExtend" id="wordRightExtend">void wordRightExtend()</a></dt>

<dd>Extend selection one word to the right.</dd>

<dt><a name="home" id="home">void home()</a></dt>

<dd>Move cursor to the Home position.</dd>

<dt><a name="homeExtend" id="homeExtend">void homeExtend()</a></dt>

<dd>Extend selection to the Home position.</dd>

<dt><a name="lineEnd" id="lineEnd">void lineEnd()</a></dt>

<dd>Move cursor to the end of the line.</dd>

<dt><a name="lineEndExtend" id="lineEndExtend">void lineEndExtend()</a></dt>

<dd>Extend selection to the end of the line.</dd>

<dt><a name="documentStart" id="documentStart">void documentStart()</a></dt>

<dd>Move cursor to the start of the document.</dd>

<dt><a name="documentStartExtend" id="documentStartExtend">void documentStartExtend()</a></dt>

<dd>Extend selection to the start of the document.</dd>

<dt><a name="documentEnd" id="documentEnd">void documentEnd()</a></dt>

<dd>Move cursor to the end of the document.</dd>

<dt><a name="documentEndExtend" id="documentEndExtend">void documentEndExtend()</a></dt>

<dd>Extend selection to the end of the document.</dd>

<dt><a name="pageUp" id="pageUp">void pageUp()</a></dt>

<dd>Page up.</dd>

<dt><a name="pageUpExtend" id="pageUpExtend">void pageUpExtend()</a></dt>

<dd>Extend selection one page up.</dd>

<dt><a name="pageDown" id="pageDown">void pageDown()</a></dt>

<dd>Page down.</dd>

<dt><a name="pageDownExtend" id="pageDownExtend">void pageDownExtend()</a></dt>

<dd>Extend selection one page down.</dd>

<dt><a name="editToggleOvertype" id="editToggleOvertype">void editToggleOvertype()</a></dt>

<dd>Toggle overtype mode.</dd>

<dt><a name="vCHome" id="vCHome">void vCHome()</a></dt>

<dd>Move cursor to the first non-whitespace character on a line or, if none, the beginning of a line.</dd>

<dt><a name="vCHomeExtend" id="vCHomeExtend">void vCHomeExtend()</a></dt>

<dd>Extend the selection to the first non-whitespace character on a line or, if none, the beginning of a line.</dd>

<dt><a name="zoomIn" id="zoomIn">void zoomIn()</a></dt>

<dd>Increase font size.</dd>

<dt><a name="zoomOut" id="zoomOut">void zoomOut()</a></dt>

<dd>Decrease font size.</dd>

<dt><a name="delWordLeft" id="delWordLeft">void delWordLeft()</a></dt>

<dd>Delete word to the left of the cursor.</dd>

<dt><a name="delWordRight" id="delWordRight">void delWordRight()</a></dt>

<dd>Delete word to the right of the cursor.</dd>

<dt><a name="lineCopy" id="lineCopy">void lineCopy()</a></dt>

<dd>Copy line at the cursor.</dd>

<dt><a name="lineCut" id="lineCut">void lineCut()</a></dt>

<dd>Cut line at the cursor.</dd>

<dt><a name="lineDelete" id="lineDelete">void lineDelete()</a></dt>

<dd>Delete line at the cursor.</dd>

<dt><a name="lineTranspose" id="lineTranspose">void lineTranspose()</a></dt>

<dd>Transpose current line and previous line.</dd>

<dt><a name="lineDuplicate" id="lineDuplicate">void lineDuplicate()</a></dt>

<dd>Duplicate current line.</dd>

<dt><a name="lowerCase" id="lowerCase">void lowerCase()</a></dt>

<dd>Convert selection to lower case.</dd>

<dt><a name="upperCase" id="upperCase">void upperCase()</a></dt>

<dd>Convert selection to upper case.</dd>

<dt><a name="lineScrollDown" id="lineScrollDown">void lineScrollDown()</a></dt>

<dd>Scroll display down one line.</dd>

<dt><a name="lineScrollUp" id="lineScrollUp">void lineScrollUp()</a></dt>

<dd>Scroll display up one line.</dd>

<dt><a name="deleteBackNotLine" id="deleteBackNotLine">void deleteBackNotLine()</a></dt>

<dd>Delete last character except if at beginning of line.</dd>

<dt><a name="homeDisplay" id="homeDisplay">void homeDisplay()</a></dt>

<dd>Move cursor to Home position for the current display line (as opposed to the buffer line when word wrap is enabled).</dd>

<dt><a name="homeDisplayExtend" id="homeDisplayExtend">void homeDisplayExtend()</a></dt>

<dd>Extend selection to the Home position for the current display line (as opposed to the buffer line when word wrap is enabled).</dd>

<dt><a name="lineEndDisplay" id="lineEndDisplay">void lineEndDisplay()</a></dt>

<dd>Move cursor to end of the current display line (as opposed to the buffer line when word wrap is enabled).</dd>

<dt><a name="lineEndDisplayExtend" id="lineEndDisplayExtend">void lineEndDisplayExtend()</a></dt>

<dd>Extend selection to the end of the current display line (as opposed to the buffer line when word wrap is enabled).</dd>

<dt><a name="wordPartLeft" id="wordPartLeft">void wordPartLeft()</a></dt>

<dd>Move cursor a word segment to the left. Word segments are marked by capitalization (aCamelCaseIdentifier) or underscores (an_under_bar_ident).</dd>

<dt><a name="wordPartLeftExtend" id="wordPartLeftExtend">void wordPartLeftExtend()</a></dt>

<dd>Extend selection a word segment (as described in [void wordPartLeft()](#wordPartLeft)) to the left.</dd>

<dt><a name="wordPartRight" id="wordPartRight">void wordPartRight()</a></dt>

<dd>Move cursor a word segment (as described in [void wordPartLeft()](#wordPartLeft)) to the right.</dd>

<dt><a name="wordPartRightExtend" id="wordPartRightExtend">void wordPartRightExtend()</a></dt>

<dd>Extend selection a word segment (as described in [void wordPartLeft()](#wordPartLeft)) to the right.</dd>

<dt><a name="delLineLeft" id="delLineLeft">void delLineLeft()</a></dt>

<dd>Delete to beginning of line.</dd>

<dt><a name="delLineRight" id="delLineRight">void delLineRight()</a></dt>

<dd>Delete to end of line.</dd>

<dt><a name="paraDown" id="paraDown">void paraDown()</a></dt>

<dd>Move cursor one paragraph down.</dd>

<dt><a name="paraDownExtend" id="paraDownExtend">void paraDownExtend()</a></dt>

<dd>Extend selection one paragraph down.</dd>

<dt><a name="paraUp" id="paraUp">void paraUp()</a></dt>

<dd>Move cursor one paragraph up.</dd>

<dt><a name="paraUpExtend" id="paraUpExtend">void paraUpExtend()</a></dt>

<dd>Extend selection one paragraph up.</dd>

</dl>

#### scimoz Notes

**Invalid Parameters**: The Scintilla API assumes that users of the API do their own error-checking. Passing arguments that are out of bounds or otherwise erroneous can result in Komodo crashing.

<a name="undoNote" id="undoNote">**The Undo Stack**</a>: Scintilla manages the "undo" stack. To treat a sequence of operations as a single operation for the sake of Undo/Redo, wrap these operations in a `[beginUndoAction](#beginUndoAction)` / `[endUndoAction](#endUndoAction)` pair. The `endUndoAction` must be called even in the case of an exception in the code. Otherwise, the undo stack will be corrupted and might lose data.

For example, for JavaScript:

<pre class="code">ko.views.manager.currentView.scimoz.beginUndoAction()
try {
    ...  // do your sequence here
} finally {
    ko.views.manager.currentView.scimoz.endUndoAction()
}
```

### <a name="macroapi_koDoc" id="macroapi_koDoc">ko.views.manager.currentView.koDoc</a>

The `ko.views.manager.currentView.koDoc` object refers to the current document; the contents of the file being edited. These contents will be different than those of the file on disk if the file is unsaved or "dirty".

`koDoc` replaces the `document` object present in Komodo 5 and previous versions. If you need to write macros compatible with earlier versions, use capability-detection style code such as:

JavaScript

<pre class="code">var koDoc = (komodo.koDoc === undefined ? komodo.document : komodo.koDoc);
```

Python

<pre class="code">koDoc = (komodo.koDoc if hasattr(komodo, "koDoc") else komodo.document)
```

#### koDoc Attributes

<dl>

<dt><a name="doc_baseName" id="doc_baseName">string baseName</a></dt>

<dd>The basename of the document (e.g. `"myfile.txt"`).</dd>

<dt><a name="doc_displayPath" id="doc_displayPath">string displayPath</a></dt>

<dd>The display path of the document (e.g. `"C:\Code\myfile.txt"`).</dd>

<dt><a name="doc_file" id="doc_file">file</a></dt>

<dd>The [koDoc.file](#macroapi_file) object corresponding to the document (null if the document is unsaved).</dd>

<dt><a name="doc_buffer" id="doc_buffer">string buffer</a></dt>

<dd>The contents of the document (Unicode string).</dd>

<dt><a name="doc_isDirty" id="doc_isDirty">boolean isDirty</a></dt>

<dd>Whether there are unsaved changes to the document.</dd>

<dt><a name="doc_isUntitled" id="doc_isUntitled">boolean isUntitled</a></dt>

<dd>Whether the document has never been saved.</dd>

<dt><a name="doc_language" id="doc_language">string language</a></dt>

<dd>The language that this document is viewed as (`"Python"`, `"Perl"`, etc.</dd>

</dl>

### <a name="macroapi_file" id="macroapi_file">ko.views.manager.currentView.koDoc.file</a>

The `file` object is an attribute of [`koDoc`](#macroapi_koDoc) objects, and corresponds to a wrapper object around the file object.

#### `document.file` attributes

<dl>

<dt><a name="file_URI" id="file_URI">string URI</a></dt>

<dd>The URI to the file (e.g. `"file:///C:/Code/myfile.txt"`).</dd>

<dt><a name="file_displayPath" id="file_displayPath">string displayPath</a></dt>

<dd>The display path of the file (e.g. `"C:\Code\myfile.txt"`), or the URI if the URI is not of the `file://` scheme.</dd>

<dt><a name="file_baseName" id="file_baseName">string baseName</a></dt>

<dd>The base name of the file (e.g. `"myfile.txt"`).</dd>

<dt><a name="file_dirName" id="file_dirName">string dirName</a></dt>

<dd>The directory of the file (e.g. `"C:\Code"`).</dd>

</dl>

### <a name="macroapi_doCommand" id="macroapi_doCommand">ko.commands.doCommand()</a>

**Signature**:

<pre class="code">ko.commands.doCommand(commandId)
```

Execute the internal Komodo command specified by `commandId`.

Command IDs and their corresponding functions are available in the [Command ID reference](commandid).

Most editor-related commands require that the Editor Pane be in focus. To ensure focus before invoking `doCommand`, set the focus explicitly as follows:

<pre class="code">ko.views.currentView.setFocus()
```

### <a name="macroapi_openURI" id="macroapi_openURI">ko.open.URI()</a>

**Signature**:

<pre class="code">ko.open.URI(uri_string#line_number)
```

Open the file specified by the URI string and move the cursor to the line number specified after '#' (if any).

All file access protocols used by Komodo are valid. For example:

<pre class="code">ko.open.URI("file:///home/user/example.txt#33");
ko.open.URI("ftp://example.org/pub/example.xml");
ko.open.URI("scp:///host.example.org/home/user/file.txt#11");
```

### <a name="macroapi_findPart" id="macroapi_findPart">ko.projects.findPart()</a>

**Signature**:

<pre class="code">ko.projects.findPart(type, name, where) -> part
```

Find a "part" (the internal name for a [component](toolbox#toolbox_top) such as a snippet, another macro, a run command, etc) in the Toolbox or a project.

*   `type`: The type of component to search for. It can be one of:
*   *   `"snippet"`
    *   `"command"`
    *   `"macro"`
    *   `"file"`
    *   `"folder"`
    *   `"dialog"`
    *   `"URL"`
    *   `"template"`
    *   `"DirectoryShortcut"`
*   `name`: The component's name.
*   `where`: A string corresponding to the component container that should be searched. Supported values are:

    <dl>

    <dt>`"toolbox"`</dt>

    <dd>search in the Toolbox</dd>

    <dt>`"shared toolbox"`</dt>

    <dd>search in the Shared Toolbox (if enabled)</dd>

    <dt>`"toolboxes"`</dt>

    <dd>search in both the Toolbox and the Shared Toolbox</dd>

    <dt>`"container"`</dt>

    <dd>search the project or Toolbox that contains the current macro</dd>

    <dt>`"*"`</dt>

    <dd>search all of the above</dd>

    </dl>

### <a name="macroapi_interpolate" id="macroapi_interpolate">ko.interpolate.interpolateString()</a>

**Signature**:

<pre class="code">ko.interpolate.interpolateString(s[, bracketed], queryTitle]]) -> string
```

Evaluate [interpolation shortcuts](shortcuts#shortcuts_top) in the given string.

*   `s`: The string to interpolate.
*   `bracketed`: An optional boolean value indicating whether plain (e.g. `%F`) or bracketed (e.g. `[[%F]]`) syntax is being used. If not specified, plain interpolation is used (i.e. `bracketed=false`)</.

### <a name="macroapi_getWordUnderCursor" id="macroapi_getWordUnderCursor">ko.interpolate.getWordUnderCursor()</a>

**Signature**:

<pre class="code">ko.interpolate.getWordUnderCursor() -> string
```

This function returns the word under the cursor in the current buffer.

### <a name="macroapi_runencodedcommand" id="macroapi_runencodedcommand">ko.run.runEncodedCommand()</a>

**Signature**:

<pre class="code">ko.run.runEncodedCommand(window, command[, callback]) -> string
```

Runs a shell command and optional callback function.

*   `window`: Required (literal) argument indicating Komodo's top-level window object. This allows the method to be called from dialog boxes or other sub-windows.
*   `command`: The shell command to run. Can include arguments in Python `dict` format.
*   `callback`: An optional callback function.

For example:

<pre class="code">function did_it() {
  alert("Done.");
}
ko.run.runEncodedCommand(window, 'sleep 5', did_it);
```

Command options and environment variables can be added in curly braces "{...}" _after_ the command in Python `dict` format. For example:

<pre class="code">ko.run.runEncodedCommand(window,
  'svn up "%F" {"cwd": "%D", "env": "SVN_SSH=plink.exe"}')
```

The following JavaScript macro uses Komodo's `cmd_refreshStatus` function as the callback in `ko.run.runEncodedCommand()`. This updates the SCC status information after running '`svn up`' on the file in the current editor tab:

<pre class="code">if (komodo.view) {
  komodo.view.setFocus();

  ko.run.runEncodedCommand(window,
      'svn up "%F"',
      (function (view) {
          return function () {
              view.setFocus();
              komodo.doCommand('cmd_refreshStatus');
          }
      })(komodo.view)
  );
}; 
```

## <a name="macroapi_py">Python Macros</a>

Macros written in Python can use the [XPCOM](http://www.mozilla.org/projects/xpcom/) interface. Though it is deprecated, `komodo.` namespace is still available for those functions (`interpolate()` and `getWordUnderCursor()`) which cannot be done easily with XPCOM.

To use the XPCOM components described below, add the following to your macro:

<pre class="code">from xpcom import components
```

### <a name="xpcom_currentView">Creating a view object</a>

There is no global object in Python macros to get the current "view" (i.e. the main active Komodo tab) because this can change during macro execution. Instead, a view object can be created in the macro at the point where it will be used. For example:

<pre class="code">from xpcom import components
viewSvc = components.classes["@activestate.com/koViewService;1"]\
    .getService(components.interfaces.koIViewService)
view = viewSvc.currentView.queryInterface(components.interfaces.koIScintillaView)
```

The `view` object will have the same properties as `ko.views.manager.currentView`, exposing:

*   The [`scimoz`](#macroapi_scimoz) object for manipulation of code buffers.
*   The [`koDoc`](#macroapi_koDoc) object for manipulation of documents in memory.
*   The [`koDoc.file`](#macroapi_file) object, corresponding to files on disk.

### <a name="xpcom_openURI">Accessing the editor</a>

Get the view and then utilize the Scintilla (scimoz) instance:

<pre class="code">from xpcom import components
viewSvc = components.classes["@activestate.com/koViewService;1"]\
    .getService(components.interfaces.koIViewService)
view = viewSvc.currentView
view = view.queryInterface(components.interfaces.koIScintillaView)
sm = view.scimoz
sm.currentPos   # current position in the editor
sm.text         # editor text
sm.selText      # the selected text
scimoz.replaceSel("new text") # replace the current selection
  
```

### <a name="xpcom_openURI">Opening a URI</a>

To open a URI:

<pre class="code">from xpcom import components
obsvc = components.classes["@mozilla.org/observer-service;1"].\
    getService(components.interfaces.nsIObserverService);
obsvc.notifyObservers(None, 'open-url', uri);
```

### <a name="komodo_interpolate">Interpolate a string</a>

There is currently no equivalent in XPCOM for evaluating [interpolation codes](shortcuts#shortcuts_all_codes). This can be done using the old `komodo` namespace as follows:

<pre class="code">import komodo
komodo.interpolate()
```

Some interpolation shortcuts cannot be used within Python macros. These include `%P` and `%ask`, and the `:orask` modifier on other shortcuts. A `ValueError` is raised if they are used.

### <a name="komodo_getWordUnderCursor">Get word under cursor</a>

There is currently no equivalent in XPCOM to retrieve the word under the editing cursor. This can be done using the old `komodo` namespace as follows:

<pre class="code">import komodo
komodo.getWordUnderCursor()
```

### <a name="xpcom_doCommand">Running a Komodo command</a>

To execute Komodo [command](commandid):

<pre class="code">from xpcom import components
def doCommand(commandId):
    observerSvc = components.classes["@mozilla.org/observer-service;1"]\
        .getService(components.interfaces.nsIObserverService)
    observerSvc.notifyObservers(None, 'command-docommand', commandId);
```

### <a name="xpcom_findPart">Find a part</a>

To find other components (snippets, run commands, other macros, etc):

<pre class="code">from xpcom import components
partSvc = components.classes["@activestate.com/koPartService;1"]\
            .getService(components.interfaces.koIPartService);
partSvc.findPartForRunningMacro(type, name, where);
```

* * *
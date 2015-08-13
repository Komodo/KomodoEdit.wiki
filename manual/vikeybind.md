[[_TOC_]]

# <a name="vikeybind_top" id="vikeybind_top">Vi Key Bindings</a>

Vi emulation mimics the modal behavior of the Vi editor. The [Vi scheme](#vi_scheme) (and custom schemes created with Vi emulation) require this emulation in order to assign keystrokes to appropriate actions in the various modes.

Keybinding schemes and Vi emulation are configured in [Edit|Preferences|Editor|Keybindings](prefs#Config_Key_Bindings).

## <a name="vi_emulation" id="vi_emulation">Vi Emulation</a>

Komodo emulates the following Vi modes:

*   **Normal**: navigation and editing.

    When you open a file in Komodo with the Vi scheme enabled, you start off in command mode. Keystrokes in this mode control movement, deletion, cutting, pasting and other standard editing commands that are generally mapped to Ctrl and Alt key combinations in other schemes.

*   **Input**: entering text.

    Hitting an "input" command key in Normal mode (i.e. '**i**' to insert, '**a**' to append, or '**o**' to open a new line and insert) puts the editor into Input mode. Keystrokes in this mode enter text. Use the 'Esc' key to exit into Normal mode.

*   **Visual**: visual selection of text with navigation keystrokes.

    Similar to Vim's visual modes. Entering '**v**' enables selection by character, '**V**' enables linewise selection, and '**Ctrl**'+'**v**' enables blockwise selection. Navigation keystrokes within these modes expand and contract the selection area. Use the 'Esc' key to exit into Normal mode.

*   **Command-line**: running vi/ex commands.

    In Normal mode, entering '**:**' opens a text box in the status bar at the bottom of the Komodo window for entering Vi commands. The following Vi and Vim commands have been implemented in the default Vi scheme:

    *   edit
    *   exit
    *   help
    *   next
    *   previous
    *   quit
    *   set
    *   splitview
    *   undo
    *   write
    *   wq
    *   xit
    *   number <line number>
    *   <range>s/<search string>/<substitution>/[g|i|I]

### <a name="vi_commands" id="vi_commands">Custom Vi Commands</a>

To add your own Vi commands, create a [Toolbox](toolbox) folder named **Vi Commands**, then add [Macros](macros) or [Run Commands](run) to the folder. The macro or command is executed when you type its name in the Vi command-line text box.

Command-line arguments can be passed to Macros using the `koIViCommandDetail` XPCOM service. The IDL for this service is:

```
attribute long startLine;         // Start line (current line when unset)
attribute long endLine;           // End line (current line when unset)
attribute boolean forced;         // Command name ended with a "!"
attribute wstring commandName;    // Command name being run
attribute wstring leftover;       // Everything after the command
attribute wstring rawCommandString; // Raw command string as typed in
void getArguments(out unsigned long count,
                  [array, size_is(count), retval] out wstring args);
void setArguments(in unsigned long count,
                  [array, size_is(count)] in wstring args);
void clear();
```

**JavaScript sample macro**:

```
var viCommandDetails = Components.classes['@activestate.com/koViCommandDetail;1'].
                                getService(Components.interfaces.koIViCommandDetail);
var count = new Object();
var args = viCommandDetails.getArguments(count);
var msg = "startLine:" + viCommandDetails.startLine + "\n" +
          "endLine:" + viCommandDetails.endLine + "\n" +
          "commandName:" + viCommandDetails.commandName + "\n" +
          "arguments:" + args + "\n" +
          "rawCommandString:" + viCommandDetails.rawCommandString;
alert(msg);
```

**Python sample macro**:

```
from xpcom import components
viCommandDetails = components.classes['@activestate.com/koViCommandDetail;1'].getService(components.interfaces.koIViCommandDetail)
msg = [ "startLine: %d" % viCommandDetails.startLine ]
msg.append("endLine: %d" % viCommandDetails.endLine)
msg.append("commandName: %s" % viCommandDetails.commandName)
msg.append("arguments: %r" % viCommandDetails.getArguments())
msg.append("rawCommandString: %s" % viCommandDetails.rawCommandString)
print "\n".join(msg)
```

## <a name="vi_scheme" id="vi_scheme">Vi Scheme</a>

The default Vi scheme is based on the Default scheme (which varies slightly between platforms) and includes all Default keybindings which do not conflict with those used in Vi emulation. To view the list of key bindings for your current scheme, select **Help|List Key Bindings**. The following are key bindings which are unique to the Vi scheme.

### Vi-specific key bindings

<table width="100%">

<tbody>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Cancel</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+[</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Close the Current Buffer Without Saving</td>

<td width="50%">Z, Q</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Cut One Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>x</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Cut One Character to Left</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>X</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Cut Whole Line and Enter Insert Mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>S</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Cut to End of Line and Enter Insert Mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>C</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Delete the Current Character and Enter Insert Mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>s</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Deletes from cursor to end of line.</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>D</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Enter Insert Mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>i</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Enter Insert Mode after the Cursor Position</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>a</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Enter Insert Mode at Start of the Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>I</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Enter Insert mode at the End of the Current Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>A</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Enter command mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>:</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Enter visual block mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+V</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Enter visual character mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>v</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Enter visual line mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>V</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Go to Next Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>j</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Go to Previous Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+P</td>

</tr>

<tr>

<td>k</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Goto Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>G</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Join current and next lines</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>J</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move Left One Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>h</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move One Word Left</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>b</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move Right One Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Space</td>

</tr>

<tr>

<td>l</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move To End of Word To Right</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>e</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move To Start of Word To Right</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>w</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move one page down</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+F</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move one page up</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+B</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move one word left, past any punctuation</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>B</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move one word right, past any punctuation</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>W</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move to Beginning of Line (first visible char/first column)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>^</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Vi: Move to Beginning of the Current Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>|</td>

</tr>

<tr>

<td>0</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Vi: Move to Beginning of the Previous Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>-</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>

### Code Browser

<table width="100%">

<tbody>

<tr bgcolor="#EEEEEE">

<td width="50%">Locate current scope...</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+K, Ctrl+L</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>

### Debugger

<table width="100%">

<tbody>

<tr bgcolor="#EEEEEE">

<td width="50%">Clear All Breakpoints</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+F9</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Disable/Enable Breakpoint</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F9</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">New Session</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+F5</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Run Script</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F7</td>

</tr>

<tr>

<td>Ctrl+F7</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Run to Cursor</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+F10</td>

</tr>

<tr>

<td>Ctrl+Shift+F10</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Show Current Statement</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+*</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Start</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F5</td>

</tr>

<tr>

<td>Ctrl+F5</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Start/Find/Hide Default Interactive Shell</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F12</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Step In</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F11</td>

</tr>

<tr>

<td>Ctrl+F11</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Step Out</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+F11</td>

</tr>

<tr>

<td>Ctrl+Shift+F11</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Step Over</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F10</td>

</tr>

<tr>

<td>Ctrl+F10</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Stop</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+F5</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>

### Editor

<table width="100%">

<tbody>

<tr bgcolor="#EEEEEE">

<td width="50%">Back</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Backspace</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Backspace</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Backspace</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Beginning of Line (first visible char/first column)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Home</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Cancel AutoComplete</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Escape</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Close Current Buffer</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+W</td>

</tr>

<tr>

<td>Ctrl+F4</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Copy</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+C</td>

</tr>

<tr>

<td>Ctrl+Insert</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Cut</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+X</td>

</tr>

<tr>

<td>Shift+Delete</td>

</tr>

<tr>

<td>Ctrl+Shift+X</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Delete</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Delete</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Delete Word Left</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Backspace</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Delete Word Right</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Delete</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">End of Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>End</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Go to End of Document</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+End</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Go to End of word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+E</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Go to Line...</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+G</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Go to Next Bookmark</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>F2</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Go to Next Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Go to Previous Bookmark</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+F2</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Go to Previous Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Go to Top of Document</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Home</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Insert Abbreviation Snippet by Name</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+T</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Insert Newline</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Return</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Insert Newline (align with current line)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+Return</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Insert Newline (continue comments)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Return</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Insert Newline (no favors)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Return</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Insert Next Key as Literal Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+M</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Join current and next lines</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+K, Ctrl+J</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Move Back Part of Word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Move Forward Part of Word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Move Left One Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Move One Character Right</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Move One Word Left</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Move One Word Right</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Page Down</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Page_Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Page Up</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Page_Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Paste</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+V</td>

</tr>

<tr>

<td>Shift+Insert</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Paste and Select</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+V</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Redo</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Y</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Reflow paragraph(s)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Q</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Remove All Bookmarks</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+F2</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Repeat next keystroke N times</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+K, Ctrl+U</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Scroll One Line Down</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Scroll One Line Up</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select All</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+A</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Next Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Next Word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Page Down</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Page_Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Page Up</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Page_Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Previous Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Previous Word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Rectangular Next Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Right</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Rectangular Page Down</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Page_Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Rectangular Page Up</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Page_Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Rectangular Previous Character</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Left</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Rectangular to Beginning of Line (first char/first column)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Home</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Rectangular to End of Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+End</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select Rectangular to Next Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select Rectangular to Previous Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Alt+Shift+Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select to Beginning of Line (first char/first column)</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Home</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select to Beginning of word</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+W</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select to End of Document</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+End</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select to End of Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+End</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select to Next Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Down</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Select to Previous Line</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Shift+Up</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Select to Top of Document</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Shift+Home</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Toggle Bookmark</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+F2</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Toggle Overtype/Insert Mode</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Insert</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr bgcolor="#EEEEEE">

<td width="50%">Trigger preceding AutoComplete list or CallTip</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+J</td>

</tr>

</tbody>

</table>

</td>

</tr>

<tr>

<td width="50%">Undo</td>

<td width="50%">

<table>

<tbody>

<tr>

<td>Ctrl+Z</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>

* * *
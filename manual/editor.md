[[_TOC_]]

# <a name="editor_top" id="editor_top">Editing</a>

**Feature Showcases**

*   previewing css in a [browser](tutorial/tourlet_viewcss#viewcss_top)
*   storing a code fragment for [reuse](tutorial/tourlet_reuse#reuse_top)

Komodo's editor has extensive code intelligence features for JavaScript, Node.js, HTML, XML, XSLT, Perl, PHP, Python, Ruby, and Tcl. Komodo provides syntax highlighting and common editor features for most other programming languages. Many of these features can be customized in Komodo's [editor preferences](prefs#prefs_editor).

Right-clicking in the editor pane brings up a context menu with common editing functions. In addition to standard Cut, Copy, Paste, Select All, and Print commands, the following options are available:

*   **Add as Snippet in Toolbox**: Stores the selected code in the Toolbox.
*   **Disable/Enable Breakpoint**: Toggles a breakpoint between enabled, disabled, or deleted states. Komodo IDE only.
*   **Add/Edit Breakpoint**: Adds or edits a conditional breakpoint. Komodo IDE only.
*   **Add/Edit Spawnpoint**: Adds or edits a Tcl spawnpoint on the line where the cursor is positioned Komodo IDE only.
*   **Go to Definition**: Jumps to the corresponding definition of the code object currently under the cursor. See [Go to Definition](#go_to_def).
*   **Jump to Corresponding Line**: When viewing changes in a diff file, jump from the current line in the diff to the corresponding line in the the source code.
*   **Toggle Bookmark**: Insert or remove a [bookmark](editor#bookmarks).
*   **Show Unsaved Changes**: Opens a window showing changes made to the file since the last time it was saved (in unified diff format). Press **F8** to jump to the next change, **F7** to jump to the previous change, **F9** jump to a highlighted change in the original file, and **Esc** to close the window.
*   **Format Using**: Opens a sub-menu showing configured [code formatters](#editor_formatters). (Komodo IDE only)
*   **Refresh Status**: Refresh the current file's status. See [Customizing File Settings](prefs#File_Associations) for more information.
*   **Source Control**: Opens a sub-menu with [source code control](scc#scc_top) commands. Available only for files under version control Komodo IDE only.
*   **Properties and Settings**: Select to adjust the [properties and settings](files#files_settings) of the current file.

## <a name="editor_lang" id="editor_lang">Language Support</a>

### <a name="Syntax_Coloring" id="Syntax_Coloring">Syntax Coloring and Indentation</a>

The Komodo editor is language-sensitive. When you open a file in a supported language, Komodo will color the syntax, format indentation, and provide indentation guides.

[[img/editor_syncol.gif]]

More Information:

*   [Customizing Fonts and Colors](prefs#Customizing_Fonts)
*   [File Associations](prefs#File_Associations)
*   [Viewing the Current File as Another Language](#View_as_Lang)
*   [Extending the Syntax Checker](linter-reference#linter_reference_top)
*   [Customizing Indentation](prefs#Indentation_Features)

### <a name="Linting" id="Linting">Background Syntax Checking</a>

As you write code in Komodo, it periodically checks for syntax errors. Syntax errors are underlined with a red wavy line; syntax warnings are underlined with a green wavy line. Komodo uses the language interpreter's own error-checking functions, so there may be slight differences in the way that syntax errors are detected and displayed depending on the version of the interpreter.

The syntax checking icon in the status bar displays the syntax status of the current file displayed in the Editor Pane:

*   A green check mark over the icon indicates that the language interpreter does not detect any warnings or errors in the program.
*   A red exclamation mark over the icon indicates one or more errors. To see the number of errors and warnings contained in the program, hover your mouse pointer over the syntax checking icon. A pop-up tool tip will display the total number of errors and warnings.
*   An hourglass over the icon indicates that syntax analysis is in progress.

You can view the error message from the interpreter in the status bar if the editing cursor is on the same line as the error. If it is not, hover the mouse pointer over the error and the interpreter error will be displayed in a pop-up tool tip.

To move the editing cursor to the line containing the error or warning, double-click the syntax checking icon. If there are multiple errors or warnings, each time you double-click the icon, the editing cursor will move to the next error.

If background syntax checking is disabled in [Preferences](prefs#syntax_checking), shift-click on the syntax checking icon to check the syntax of the file.

Clicking on the syntax checking icon in the status bar brings up the context menu.

*   Check syntax now (same as shift-click)
*   Jump to next result (same as double-click)
*   Clear warning/error squigglies
*   Show Syntax Checking Panel

Komodo supports background syntax checking for the following programming and template languages:

<table width="95%">

<tbody>

<tr>

<td width="34%" valign="top">

*   ActiveScript
*   CSS (Less and SCSS)
*   HTML
*   HTML5
*   JavaScript (CoffeeScript if installed)
*   JSON
*   Node.js

</td>

<td width="33%" valign="top">

*   Perl
*   Python
*   Python3
*   Ruby
*   Tcl
*   XBL & XUL
*   XML
*   XSLT

</td>

<td width="33%" valign="top">

*   Django
*   EJS
*   epMojo
*   Mason
*   RHTML
*   Smarty
*   TemplateToolkit

</td>

</tr>

</tbody>

</table>

More Information:

*   [Preferences | Editor | Smart Editing](prefs#syntax_checking)

### <a name="AutoComplete" id="AutoComplete">AutoComplete and CallTips</a>

Autocomplete and calltips are two related features to help you write code more efficiently.

**Autocomplete** presents a pop-up list of relevant choices at certain trigger points as you are editing a document. Autocomplete functionality varies according to language; for example, Python autocomplete lists object methods when you type the '.' (period) trigger character, Perl autocomplete lists available sub-packages when you type the '::' trigger string in a "use" statement, and XSLT autocomplete lists appropriate element and attribute names when starting XML tags.

[[img/editor_autocomp.png]]

Use the arrow keys to scroll through the list; use the 'Tab' or 'Enter' key to insert the currently selected item into your document; use the 'Esc' key to cancel the pop-up list.

A **calltip** presents you with a call signature for, and possibly a short description of, a function or method call.

[[img/editor_calltips.png]]

Generally, a calltip is opened when you enter the open parenthesis, "(", of a function call. However, this varies according to language. Use the 'Esc' key to close the calltip.

Komodo includes autocomplete and calltip support for several languages. Language-specific functionality for each supported language is described below.

More Information:

*   [Enabling and Disabling AutoComplete and CallTips](prefs#code_intel)
*   [Writing Syntax Checking Extensions](linter-reference)

#### <a name="Perl_AutoComplete" id="Perl_AutoComplete">Perl AutoComplete and CallTips</a>

Komodo supports the following types of Perl autocomplete and calltips:

*   **Autocomplete for sub-modules in `use` statements**: Available sub-modules are listed upon entering "::" in `use` and `require` statements. For example:

```
use LWP::|
```

*   **Autocomplete for sub-modules, subroutines, and variables**: Sub-modules, subroutines, and variables are listed upon entering "::" in a fully qualified Perl name. For example:

```
use LWP;
    $HTTP::Request::|
```

*   **Autocomplete for module subroutines**: Subroutines are listed upon entering "->" after a module name. For example:

```
use LWP;
    LWP::UserAgent->|
```

*   **Autocomplete for object methods**: Object methods are listed upon entering "->" after an object reference. For example:

```
use Data::Dumper;
    my $d = Data::Dumper->new($foo);
    $d->|
```

*   **Calltips for subroutine calls**: A calltip is shown for subroutine and object method calls upon entering "(" after a sub-routine name, if information is available for that subroutine. **Note**: Perl supports subroutine calls without the parentheses. Komodo only triggers a calltip without the parentheses for certain built-in Perl functions such as, "chdir", "split", "join", etc.

A Perl autocomplete list or calltip can also be explicitly initiated by typing 'Ctrl'+'J' ('Cmd'+'J' on Mac OS X).

#### <a name="Python_AutoComplete" id="Python_AutoComplete">Python AutoComplete and CallTips</a>

Komodo supports the following types of Python autocomplete and calltips:

*   **Autocomplete for object methods and attributes**: Object methods and attributes are listed upon entering "." after an object reference. For example:

```
import sys
    sys.|
```

    This also applies to strings. For example:

```
"This is a string".|
```

*   **Autocomplete for `import` statements**: Modules are listed after an `import` or `from` statement. Available members (i.e. sub-modules, variables, functions, and classes) are listed after a `from ... import` construct. For example:

```
from sys import |
```

*   **Autocomplete for [PythonDoc tags](http://effbot.org/zone/pythondoc.htm#syntax)**: Tags are listed upon entering "@" at the beginning of a comment line. For example:

```
##
    # This is the description.
    # @|
```

*   **Calltips for function calls**: A calltip will be shown for function and object method calls upon entering "(" after the function name -- if information is available for that function.

A Python autocomplete list or calltip can also be explicitly initiated by typing 'Ctrl'+'J' ('Cmd'+'J' on Mac OS X).

#### <a name="Ruby_AutoComplete" id="Ruby_AutoComplete">Ruby AutoComplete and CallTips</a>

Komodo supports the following types of Ruby autocomplete and calltips:

*   **Autocomplete for `require` statements**: Available Ruby libraries are listed upon entering the opening quote and for slashes in the quotes. For example:

```
require '| require 'net/|
```

*   **Autocomplete for available attributes on a class or module namespace**: Available methods, constants and sub-modules are listed upon entering "::" in a fully qualified Ruby name. For example:

```
class Animal
        def initialize(species)
            @@species = species
        end

        def grunt
            "ugh"
        end

        def run
        end
    end

    Animal::|
```

*   **Autocomplete for methods on an class instance**: Available methods on an instance are listed upon entering ".". For example:

```
a = Animal.new("dog")
    a.|
```

*   **Calltips for method calls**: The method signature (and possibly some method documentation) is shown in a calltip upon entering the "(" for a method call.

```
a = Animal.new(|"dog")
```

A Ruby autocomplete list or calltip can also be explicitly initiated by typing 'Ctrl'+'J' ('Cmd'+'J' on Mac OS X).

#### <a name="PHP_AutoComplete" id="PHP_AutoComplete">PHP AutoComplete and CallTips</a>

Komodo supports the following types of PHP autocomplete and calltips:

*   **Classes and Methods**: Classes in the current file, and classes in any included files, are displayed upon entry of the keyword "new". Methods for a class instance are displayed after you enter "->" on the instance variable or alternatively if the scope is inside the class you will get completions after "this->", "self::", "parent::" operators. Static and constants are displayed after you enter "::" after a class name.

```
class Student {
              const UNIVERSITY = "Pluto";
              var $id = "";
              var $name = "";
              function Print() {
                echo "Id: " . $this->id . " Name: " . $this->name . "\n";
              }
            }
            $student1 = new |Student();
            $student1->|name = "Student 1";
            $uni = Student::|UNIVERSITY;
  ```

*   **Functions**: Standard PHP functions and functions defined within the script (and within any included files) are displayed after you have typed three characters that match one or more function names. Function calltips are displayed after the opening parentheses "(" on a function call.

```
php|info();
            phpversion(|);
  ```

*   **Constants**: PHP constants are included with the functions list triggering after three characters have been typed.

```
echo "Filename is: " . __F|ILE__ . "\n";
  ```

*   **Variables**: Variables declared in the current file, or in any included files, are displayed when you enter the symbol "$" followed by one letter.

```
$student1 = new Student();
            $s|tudent1->name = "Student 1";
  ```

#### <a name="Tcl_AutoComplete" id="Tcl_AutoComplete">Tcl AutoComplete and CallTips</a>

Komodo supports the following types of Tcl autocomplete and calltips:

*   **Autocomplete for command names**: A list of matching Tcl commands is displayed after you have typed three characters in a command. For example,

```
str|
```

*   **Calltips for command arguments**: A calltip is displayed for a Tcl command upon entering ' ' (space) after the command name. For example,

```
string is alpha |
```

**<a name="editor_custom_auto_tips_tcl" id="editor_custom_auto_tips_tcl">Customizing Tcl AutoComplete</a>**

Tcl autocomplete and calltips use the built-in function definitions contained in Tcl _.tip_ files, which are in the _lib/support/tcl_ subdirectory of the [Komodo installation directory](trouble#install_dir).

**Windows**

```
_<komodo-install-directory>_\lib\support\tcl
```

**Linux**

```
_<komodo-install-directory>_/lib/support/tcl
```

**Mac OS X**

```
_<komodo-install-directory>_/Contents/SharedSupport/tcl
```

Edit the _.tip_ files to customize or extend Tcl autocomplete and calltips in Komodo. Review the existing _.tip_ files for examples before editing.

#### <a name="XSLT_AutoComplete" id="XSLT_AutoComplete">XSLT AutoComplete</a>

Komodo supports the following types of XSLT autocomplete:

*   **Autocomplete for XSLT elements**: A list of appropriate elements in the XSL-namespace for the current context is supplied upon entering "<" to start a tag.
*   **Autocomplete for XSLT attributes**: A list of appropriate attributes in the XSL-namespace for the current element is supplied upon entering ' ' (space) in a tag.
*   **Autocomplete for end-tags**: A one item list containing the appropriate closing tag for the current position is supplied upon entering '</'.
*   **Autocomplete for output**: A list of elements and attributes for HTML or XML output (as defined in the `method` attribute of the `xsl:output` element) is supplied upon entering "<" within `xsl:template` blocks. If the output method is a specific dialect of XML, specifying the `publicId` or `systemId` of that dialect in the `doctype-public` or `doctype-system` (respectively) enables autocompletion appropriate to that dialect.

#### <a name="XML_AutoComplete" id="XML_AutoComplete">XML AutoComplete and CallTips</a>

Komodo supports XML autocomplete and calltips for basic XML as well as a a number of XML dialects, including:

<table id="xml_dialects" title="Supported XML Dialects" align="center" width="75%">

<tbody>

<tr>

<td width="33%">

*   HTML
*   XHTML
*   SGML
*   RELAX
*   RELAX NG
*   RDF
*   MXML

</td>

<td width="33%">

*   XML Schema
*   Atom
*   Dublin Core
*   DocBook
*   WAP
*   XSLT

</td>

<td width="33%">

*   VXML
*   SVG
*   MathML
*   XBL
*   XUL
*   XML Catalog

</td>

</tr>

</tbody>

</table>

Support for additional XML dialects can be configured by adding an [XML Catalog](catalogs) for the dialect in the [SGML/XML Catalogs](prefs#xml_catalogs) section of the Code Intelligence Preferences.

Komodo supports the following types of XML autocomplete:

*   **Autocomplete for elements**: A list of elements available in the current namespace is supplied upon entering "<". If the current document's XML dialect is not recognized (i.e. it is not in the above list or in a configured catalog), the completion list is drawn from elements used in the document.
*   **Autocomplete for attributes**: A list of attributes available within in the current element is supplied upon entering a space after the element name.
*   **Autocomplete for end-tags**: A list (of length one) to close the current tag is supplied upon entering '</'.

If the document does not have an XML declaration, autocomplete will default to XHTML 1.1\. The DOCTYPE and namespace can be manually set under [File Properties](files#files_settings_props).

### <a name="Variable_Highlighting" id="Variable_Highlighting">Variable Highlighting</a>

Komodo will automatically highlight variables that you click on, as well as highlighting all other occurrences of this variable. This is extremely useful in distinguishing where you have used a particular variable. Note that this only works for languages that use variable styling (that's most languages).

You will also be able to trigger this variable highlighting manually using a command key binding, which you can configure through the Komodo [key binding](prefs#Config_Key_Bindings) preferences.

### <a name="Soft_Char" id="Soft_Char">Soft Characters</a>

With **Enable soft characters** selected in Komodo's [editor preferences](prefs#Soft_Chars), typing one of "[" "{" "(" will put the matching, highlighted closing character to the right of the cursor. The highlighting indicates that it's a "soft" character. If you move over the soft character with navigation keys or move to a new cursor position outside of the delimiters with the mouse, the soft characters become fixed (i.e. are inserted as normal text). You can also "type over" soft characters. For example:

```
object.method(value|)
```

Hitting the right arrow key or typing a ")" results in:

```
object.method(value)|
```

In most programming languages, typing a string-start character in a "default" context (i.e. not in a string or comment), will generate the appropriate soft quote to the right of the cursor. Komodo is aware that in some languages characters like single-quote are used to start a comment, so no soft character is generated.

Cursor movement (e.g. moving over the soft character with the right-arrow) "hardens" soft characters.

### <a name="Fast_Chars" id="Fast_Chars">Fast Characters: Hopping Over Soft Characters</a>

When a line ends with soft characters, typing a supported **Fast Character** will skip over them, and do the expected thing. Pressing **Tab** always moves to the end of the line. In many languages, pressing **;** moves over some of the soft characters, and deposits the **;** on the right hand side of the run of soft characters. For example, in the following PHP code:

```
f(strlen(s|))
```

pressing **;** results in the following situation:

```
f(strlen(s));|
```

Notice that the right-hand closing parentheses are no longer soft.

Komodo also doesn't hop when **;** is typed in **C**-style **for** loops.

(Erlangers are welcome to substitute **.** for **;** in the above discussion.)

### <a name="View_as_Lang" id="View_as_Lang">Viewing the Current File as Another Language</a>

Komodo's syntax coloring, background syntax checking, and indentation are language-specific. However, Komodo provides the option to view a file as another language. This is useful when you open, for example, a Perl file that has no extension. You can select the Perl language option, then edit the file as a regular Perl file. Komodo's File Associations do not allow you to set a language association with a file that doesn't have an extension.

To view the current file as another language:

1.  On the **View** menu, select **View as Language**.
2.  From the list, select the desired language.

If you have opened a file that does not have a file association specified in the Preferences dialog box, Komodo displays the file as text. You can select to view the file as another language, but Komodo does not remember again. If you will be working with a new type of file, it is recommended that you specify a file association.

For example, if you open a DocBook (*.docb) file in Komodo, it does not have XML syntax coloring. Specify a file association to tell Komodo to open *.docb files as XML files. For more information on specifying file associations, see [Customizing File Associations](prefs#File_Associations).

If you choose to view a file in a different language and then save the file, the original language will not be restored when you re-open the file. If you are unsure of the original language, you can select **View|View As Language|Reset to best guess**. Komodo will ignore the user preference, and analyze the file in an attempt to determine its language.

### <a name="Code_Commenting" id="Code_Commenting">Commenting Blocks of Code</a>

The commenting function is used to convert a single line or a group of lines into a comment, with the syntax appropriate for the file's language. Komodo supports commenting for the following languages:

More Information:

*   [Commenting and Un-commenting Lines or Blocks of Code](#Commenting)

## <a name="editor_mancode" id="editor_mancode">Manipulating Code</a>

### <a name="line_cut_copy" id="line_cut_copy">Cutting and Copying Lines</a>

When no text is selected, the Cut and Copy commands operate on the entire line. For example, pressing 'Ctrl'+'X' while editing a line will cut the entire line even though there is no selection. **Note**: This behavior also applies to blank lines.

Copying or cutting lines repeatedly from the same cursor position adds each line to the clipboard rather than overwriting the previous clipboard contents.

### <a name="line_select_drag" id="line_select_drag">Selecting and Dragging Lines</a>

If the [line number column](#line_numbers_on) is displayed, lines can be selected by and clicking on the line number. The selection will only be highlighted while the mouse button is depressed. To select multiple lines click on the starting line number, press 'Shift', then click the ending line number.

To drag a single line, click the line number and (keeping the left mouse button depressed) drag it to the desired location. The same operation can be done with multi-line selections.

### <a name="repeat_keystrokes" id="repeat_keystrokes">Automatically Repeating Keystrokes</a>

Komodo can repeat a single keystroke for a given number of characters. To have Komodo repeat a key sequence a specified number of times:

1.  Select **Code|Repeat Next Keystroke N Times**. The status bar at the bottom of the Komodo workspace prompts you for the number of times the keystroke will be repeated.
2.  Type a number using only numeric characters.
3.  Enter the keystroke. The results of the sequence are displayed in the Editor Pane the specified number of times.

### <a name="Indenting" id="Indenting">Indenting and Un-indenting Lines of Code</a>

To indent a single line or a selected block of code:

*   **Single Line**: Position the cursor at the start of the text on the desired line. Press **Tab**, or select **Code|Indent**.
*   **Multiple Lines**: Select the desired lines by clicking and dragging in the Editor Pane. Press **Tab**, or select **Code|Indent**.

To un-indent a single line or a selected block of code:

*   **Single Line**: Position the cursor at the start of the text on the desired line. Select **Code|Dedent** or use the associated [key binding](prefs#Config_Key_Bindings).
*   **Multiple Lines**: Select the desired lines by clicking and dragging in the Editor Pane. Select **Code|Dedent**, or use the associated [key binding](prefs#Config_Key_Bindings).

Specify the number of spaces per tab in the Indentation Editor Preferences (**Edit|Preferences|Editor|Indentation**).

### <a name="reflow" id="reflow">Reflowing Paragraphs</a>

To reformat a section of code so that it is left-aligned and displays within the [Edge line column](prefs#Config_Edge_Line), select the section of code to be reflowed, and then select **Code|Reflow Paragraph**. Alternatively, use the associated [key binding](prefs#Config_Key_Bindings).

### <a name="editor_formatters" id="editor_formatters">Formatting Code</a> (Komodo IDE only)
Komodo offers integrations with external code formatters. Selected text, or an entire document can be passed to the formatter, processed, returned via stdin and reinserted in the buffer. You can add or edit code formatters in the [Code Formatters preferences](prefs#code_formatters).

To use a formatter on the current buffer:

*   Select the formatter from the list under **Code|Format Using**. The first sub-menu shows the formatters available based on Komodo's language detection. Additional formatters are available under the **Other Formatters** sub-menu.
*   Use the **Editor: Format Code or Text** command ('cmd_format'). Komodo will run the formatter on the selection if there is one. If there is no selection, the entire document will be formatted. By default, this command does not have a key binding; you can assign one in the [Key Bindings](prefs#Config_Key_Bindings) preferences.

**Note**: Komodo uses HTML Tidy as the default formatter for HTML documents. Since this parser cannot differentiate between isolated sections of HTML and complete documents, use **Tidy Fragment** when formatting selection and **Tidy Document** when formatting the entire file.

### <a name="join_lines" id="join_lines">Joining Lines</a>

To cause two lines of code to display on the same line, position the cursor in the first of the two lines, and select **Code|Join Lines**. The second line is joined with the first line.

### <a name="Case" id="Case">Converting between Uppercase and Lowercase</a>

To convert a selection of text from uppercase to lowercase (or vice-versa), from the **Code** menu, select **Make Uppercase** or **Make Lowercase  
**, or use the associated [key binding](prefs#Config_Key_Bindings).

### <a name="transpose" id="transpose">Transposing Characters</a>

To reverse the position of the two characters to the left of the editing cursor, use the associated [key binding](prefs#Config_Key_Bindings).

### <a name="raw_keys" id="raw_keys">Literal Characters</a>

To insert literal characters into the editor, select **Code|Enter Next Character as Raw Literal**, and then enter the key or key combination representing the literal character. (Alternatively, use the associated [key binding](prefs#Config_Key_Bindings).) For example, to insert a form feed, enter 'Ctrl'+'L'. The following characters are common:

*   **Ctrl+L**: Form Feed (shown as "FF")
*   **Esc**: Escape character (shown as "ESC")
*   **Return or Ctrl+M**: Carriage Return (shown as "CR")
*   **Ctrl+J**: Line Feed (shown as "LF")
*   **Tab** or **Ctrl+I**: Tab (shown as "---->")

### <a name="Commenting" id="Commenting">Commenting and Un-commenting Lines or Blocks of Code</a>

To comment a single line of code, place the cursor on the desired line, then, from the **Code** menu, select **Comment Region**. Alternatively, use the associated [key binding](prefs#Config_Key_Bindings).

To un-comment a line of code, place the cursor is on the desired line, then, from the **Code** menu, select **Uncomment Region**. Alternatively, use the associated [key binding](prefs#Config_Key_Bindings).

To comment a block of code, select the lines you wish to comment by clicking and dragging the mouse in the Editor Pane. Then, from the **Code** menu, select **Comment Region**. Alternatively, use the associated [key binding](prefs#Config_Key_Bindings).

To un-comment a line of code, place your cursor is on the desired line, then, from the **Code** menu, select **Uncomment Region**, or use the associated [key binding](prefs#Config_Key_Bindings).

### <a name="Cleaning" id="Cleaning">Cleaning Line Endings</a>

If a file contains line endings for more than one platform, you can replace the unwanted line endings with the line endings specified in file's [Properties and Settings](files#files_settings) dialog box.

1.  On the **View** menu, click **View EOL Markers** to show line endings.
2.  Select the line(s) for which you want to replace the endings.
3.  On the **Code** menu, click **Clean Line Endings**. The line endings are replaced with the line endings specified in the file's settings.

### <a name="Tabifying" id="Tabifying">Tabifying and Untabifying Regions</a>

"Tabifying" a region converts leading spaces to tabs. If you select a line of code that has some leading spaces and you choose to tabify the region, you convert all the leading spaces into Tab characters. The Tabify region dialog box sets the ratio of space characters to Tab characters. If you select 8, then each 8 space characters will be represented as 1 Tab character.

To tabify a region:

1.  From the **Code** menu, select **Tabify Region**.
2.  In the dialog box, set the number of spaces, from 1 to 16, to apply to a tab.  
     Click **OK** or press **Enter**.

To untabify a region:

1.  From the **Code** menu, select **Untabify Region**.
2.  In the dialog box, set the number of spaces, from 1 to 16, to apply to a tab.
3.  Click **OK** or press **Enter**.

To illustrate tabifying, follow this procedure:

1.  Open the sample_project.kpf.
2.  Open perl_sample.pl.
3.  Turn on the [Line Numbers](#line_numbers_on).
4.  Turn on the [Whitespace](#whitespace) characters.
5.  Find the following line: `$sum += $prices[$i];` There are four leading spaces on this line. You can tabify this line and convert each space character into one Tab character.
6.  [Tabify](#Tabifying) this line. Set the number of spaces to 1\. This means each space character will be converted to one Tab character.
7.  Now this line has four Tab characters, represented as right arrows, preceding `print $sum += $prices[$i];`. This causes the line to be indented too far.
8.  [Untabify](#Tabifying) this line. Set the number of spaces to 1\. This returns the line to the original state.

Now look at another line with 8 leading spaces.

1.  Open python_sample.py
2.  Find the following line: `print "element %s is a string" % element`. There are 8 leading spaces on this line.
3.  [Tabify](#Tabifying) this line. Set the number of spaces to 8\. This means the 8 spaces will be converted to one Tab character. 
4.  Now this line has one Tab character, represented as a right arrow, preceding `print "element %s is a string" % element;`. This does not change the line's indentation.
5.  [Untabify](#Tabifying) this line. Set the number of spaces to 8\. This returns the line to the original state.

You can set the width of Tab characters in the [Preferences](prefs#Indentation_Features) dialog box. The default value is 8.

### <a name="Column_Select" id="Column_Select">Column / Rectangular Selection</a>

Rectangular selection is useful in selecting columns and other space or tab delimited text.

<table summary="Rectangular Selection by OS" >

<tbody>

<tr>

<td>**Platform**</td>

<td>**Via Mouse**</td>

<td>**Via Keyboard**</td>

</tr>

<tr>

<td>Windows</td>

<td>'Alt'+'left-click' + drag</td>

<td>'Alt'+'Shift' + direction key</td>

</tr>

<tr>

<td>Mac OS X</td>

<td>'Cmd'+'left-click' + drag</td>

<td>'Ctrl'+'Shift' + direction key</td>

</tr>

<tr>

<td>Linux</td>

<td>'Ctrl'+'left-click' + drag</td>

<td>'Alt'+'Shift' + direction key</td>

</tr>

</tbody>

</table>

Cut, Copy, Paste and Delete commands will operate on the highlighted block.

**Note**: On Linux, the default key bindings may conflict with ones used by the window manager. To avoid this, re-map the "Editor: Select Rectangular..." commands in the [Key Binding Preferences](prefs#Config_Key_Bindings) to unused key combinations.

### <a name="column_edit" id="column_edit">Column Editing</a>

Once a rectangular selection has been made, text insertion will operate on each line of the selection; the characters will be duplicated on all selected lines.

For example to change "directory-name" in the file list below, select the column containing that name as described above.

![Column Selection](img/column_select.png)

Once the column is selected, begin typing. The cursor will appear only at the top line of the selection, but the new text will appear on all subsequent lines within the colum selection.

![Column Editing](img/column_edit.png)

Click the mouse or press any direction key to exit column editing mode.

**Note**: Column selections in areas beyond line endings will not appear correctly. The areas beyond the end of line will not be highlighted, but column editing will still work. Text will be inserted immediately after the longest line in the selection.

With **[Vi emulation](vikeybind)** enabled, mouse selection and Vi visual blockwise selection ('Ctrl'+'V') will not trigger column editing. While in Input mode, use 'Alt'+'Shift' with the direction keys to make the column selection, and 'Esc' to exit column editing mode.

### <a name="multiple_carets" id="multiple_carets">Multiple Carets</a>

The Komodo editor lets you modify text at more than one point in a document by setting multiple selections and/or **carets** (zero-length selections). Multiple selections are edited in _multi-caret sessions_. To start a session, press **Ctrl-K Ctrl-Y** to include the current caret or selection. Then subsequent **Ctrl-Click** and **Ctrl-Select** presses (or **Ctrl-K Ctrl-Y**) add new carets and selections to the session, respectively. Each new selection should be highlighted with the **Multiple-Caret Selection** indicator, configurable at **Edit|Preferences|Fonts & Colors|Indicators**.

Inserting or deleting any characters moves the session from _gathering mode_ to _editing mode_. At this point, all edits are applied to each caret in the selection, similar to column editing mode.

Pressing 'Esc' exits the multi-caret session, returning to standard editing mode. Additionally, in editing mode, pressing an arrow key also exits the session.

### <a name="Complete_Word" id="Complete_Word">Completing Words</a>

The Komodo editor maintains an index of words in the current file. Rather than re-entering words that already exist in the current file, use the **Complete Word** feature to finish words.

Enter one or more characters, then select **Code|Complete Word**, or use the associated [key binding](prefs#Config_Key_Bindings). Words are completed based on the most recent occurrence in the current file. For example, if you type "pr", Komodo searches backward from the insertion point to find the first instance of a word that begins with "pr". Repeating the keybinding will cycle through all possible completions for the word. The **Complete Word** feature is case sensitive.

### <a name="Select_Block" id="Select_Block">Selecting Blocks of Code</a>

Quickly select blocks of code using Komodo's **Select Block** function (**Edit|Select|Select Block**, or use the associated [key binding](prefs#Config_Key_Bindings)). This function uses the [Code Folding](editor#Folding) logic.

When the **Select Block** function is invoked, Komodo analyzes the cursor position relevant to the blocks of code in the document. If the cursor is within a block, the entire block will be selected. (If the cursor is within a nested block, only the current sub-block will be selected, not the block that contains the entire nested structure.) If the cursor is not inside a block, the entire document will be selected.

### <a name="Rename_Tag" id="Rename_Tag">Quickly Renaming Start- and End-Tags</a>

In any markup language based on HTML or XML, you can rename the element name in a start-tag and its matching end-tag simultaneously by right-clicking on either tag and selecting the **Rename Tag** menu item. Komodo highlights both instances of that tag (even if one of them is scrolled off screen) in multi-caret selections, so all changes are applied to both instances.

This only changes a single pair of tags. If you want to change the name of all instances of a particular element, using **Find and Replace** would be better.

## <a name="editor_dispchar" id="editor_dispchar">Editor Display Characteristics</a>

### <a name="whitespace" id="whitespace">Toggling Whitespace On and Off</a>

Whitespace is any space in a file not taken up by text. Line breaks, spaces, and tabs are considered whitespace.

To toggle whitespace on and off, select **View|View Whitespace**, or use the associated [key binding](prefs#Config_Key_Bindings).

To set a default for whitespace display, see [Customizing Editor Features](prefs#prefs_editor) for more information.

### <a name="indentation_guides" id="indentation_guides">Toggling Indentation Guides On and Off</a>

Indentation guides display vertical lines in the Editor Pane that indicate the number of whitespace indents. The width of indentation guides is determined by the value in the Indentation Width preference. See [Customizing Indentation](prefs#Indentation_Features) for more information.

To toggle indentation guides on and off, select **View|View Indentation Guides**, or use the associated [key binding](prefs#Config_Key_Bindings).

### <a name="line_numbers_on" id="line_numbers_on">Toggling Line Numbers On and Off</a>

Line numbers can help orient you when working in a long file.

To toggle line numbers on and off, select **View|View Line Numbers**, or use the associated [key binding](prefs#Config_Key_Bindings).

To set this option globally, see [Customizing General Editor Features](prefs#prefs_editor) for more information.

### <a name="EOL" id="EOL">Toggling EOL (end of line) Markers On and Off</a>

End-of-line markers indicate where and how a line ends, such as by a hard return or another key. If you use Enter to end a line, the EOL marker could be CR or CR+LF.

To toggle EOL markers on and off, select **View|View EOL markers**, or use the associated [key binding](prefs#Config_Key_Bindings).

To set this option globally, see [Customizing General Editor Features](prefs#prefs_editor) for more information.

### <a name="font_size" id="font_size">Increasing and Decreasing the Code Font Size</a>

To increase the font size in the Editor Pane, select **View|Font**, and then **Increase** or **Decrease**. Alternatively, use the associated [key binding](prefs#Config_Key_Bindings). Repeat until the font size is appropriate. The size specification applies to all files open in the Editor Pane.

When you save a file, the new font size is saved.

### <a name="Toggling_Font_Width" id="Toggling_Font_Width">Toggling Fixed and Non-Fixed Width Fonts</a>

In Komodo, you can use fixed width or non-fixed width fonts for editing. You can also toggle between these settings. The default font is non-fixed width. Note that this setting does not persist. If you toggle to a different setting, the next time you open the file it will restore the width specified on the Fonts tab of the Fonts and Colors page in Komodo Preferences.

To toggle between fixed and non-fixed width font:

1.  On the **View** menu, select **Font**, then **Toggle Fixed/Proportional Fonts**. This changes the font to fixed width.
2.  Repeat to reverse.

### <a name="Folding" id="Folding">Folding and Unfolding Code</a>

Code folding symbols appear in the left margin of the Editor Pane immediately left of the line of code that is or can be folded. Minus signs indicate the beginning of a block of code that can be collapsed or folded. Plus signs indicate the beginning of a block of code that can be expanded or unfolded. This line of code is also underlined.

Either specific code blocks or all code blocks can be folded.

To collapse or fold _a single block of code_:

*   Click the minus sign immediately to the left of a block of code  
     or
*   On the **View** menu, select **Fold**, then **Collapse  
    ** or
*   Use the associated [key binding](prefs#Config_Key_Bindings).

To collapse or fold _all foldable blocks_ of code:

*   On the **View** menu, select **Fold**, then **Collapse All  
    **  
     All foldable blocks of code collapse and the minus signs all become plus signs.

To expand or unfold _a single block of code_:

*   Click the plus sign immediately to the left of a block of code  
     or
*   On the **View** menu, select **Fold**, then **Expand  
    ** or
*   Use the associated [key binding](prefs#Config_Key_Bindings).

To expand or unfold all foldable blocks of code:

*   On the **View** menu, select **Fold**, then **Expand All**  

    All foldable blocks of code expand and the plus signs all become minus signs.

## <a name="editor_nav" id="editor_nav">Navigating Within Files</a>

### <a name="Moving_to_a_line" id="Moving_to_a_line">Moving to a Specific Line</a>

While editing, you can move to a specific line number as follows:

1.  On the **View** menu, select **Goto Line**.
2.  In the dialog box, enter the line number, or, to move backward or forward from the current line enter "+" or "-" in front of the number. For example, enter "+5" to move five lines ahead.
3.  You can also specify a column to go to, by putting ",", an optional "+" or "-", followed by a column count, after the target line number. For example, "+5,-3" will move five lines ahead, and then five columns to the right of the starting column.
4.  If you leave the initial line number off, you can move by column on the current line. For example, ",+40" will move 40 columns to the right on the current line.
5.  Click **Goto Line** or press **Enter**.

### <a name="go_to_def" id="go_to_def">Go to Definition</a>

You can jump to the definition of a code object under your cursor (e.g. a variable, a subroutine, a module, etc.) in any of the following ways:

*   Select **Navigation|Go to Definition**
*   Right-click to bring up the context menu and select **Go to Definition**
*   Typing 'Ctrl'+'K','Ctrl'+'G'

Alternatively, double-click the symbol node for the object in the [Code Browser](codeintel#codeintel_codebrowser) tree.

Objects defined within the file, in user-defined modules, and in the site library are accessible in this way; objects defined in a language's standard library are not.

In Rails applications, you can also jump to symbol definitions in models from controller files.

### <a name="bookmarks" id="bookmarks">Setting and Moving to Bookmarks and Marks</a>

Bookmarks are points of interest in a file. Komodo displays blue triangles on the left margin beside bookmarked lines. Marks, which are derived from the Emacs editor, are similar to bookmarks. The key difference is that marks have no graphical representation in Komodo. Marks make it possible to create an invisible reminder of previously visited locations in a file.

**<a name="books" id="books">Bookmarks</a>**

*   **To set or unset a bookmark**: Position the editing cursor on the line of interest. Select **Navigation|Toggle Bookmark** or use the associated [key binding](prefs#Config_Key_Bindings) to bookmark the line. If the line is already bookmarked, the bookmark will be removed.
*   **To move to the next bookmark**: Select **Navigation|Next Bookmark** or use the associated [key binding](prefs#Config_Key_Bindings).
*   **To move to the previous bookmark**: Select **Navigation|Previous Bookmark** or use the associated [key binding](prefs#Config_Key_Bindings).
*   **To clear all bookmarks**: Select **Navigation|Remove All Bookmarks** or use the associated [key binding](prefs#Config_Key_Bindings).

**<a name="marks" id="marks">Marks</a>**

Komodo has three commands for Emacs-style transient marks, which have following defaults using the Emacs key binding scheme:

*   Editor: Set Mark - Ctrl+Space
*   Editor: Exchange Current Point and Mark - Ctrl+X, Ctrl+X
*   Editor: Move to previous mark in mark ring - Ctrl+U, Ctrl+Space

These commands can be bound to custom key sequences in the [Key Bindings preferences](prefs#Config_Key_Bindings) with any key binding scheme.

### <a name="matching_brace" id="matching_brace">Matching Braces</a>

Use the **Matching Brace** functions to quickly jump between opening and closing braces and parentheses. Notice that when the editing cursor is adjacent to a brace or parenthesis, the brace is displayed in bold red. The associated closing or opening brace is also displayed in bold red.

To jump to the matching brace, select **Navigation|Jump to Matching Brace**, or use the associated [key binding](prefs#Config_Key_Bindings). To select the braces and the contents they contain, select **Edit|Select|Select to Matching Brace**.

## <a name="Detect_Changed" id="Detect_Changed">Detecting Changed Files</a>

Komodo can be configured to monitor the status of files that are opened in the editor. If the file is changed on disk, you will be prompted to reload the latest version under the following circumstances:

*   when you change between tabs in the editor
*   when you switch back to Komodo from another application
*   when you save a file

Use Komodo's [Preferences](prefs#prefs_editor) to enable or disable this function.

## <a name="Track_Changes" id="Track_Changes">Track Changes</a>

Track Changes allows you to revert regardless of their location relative to your undo history. Using the Track Changes margin, found to the right of line numbers, you can see deleted lines (default red), edited lines (default blue), and added lines (default green). The default colors can be customized in your preferences under [Color Schemes: Colors](prefs#colors).

The tracker margin includes Source Code Control (SCC, IDE only) changes when the file is under revision control. If the document is in SCC, the tracker margin shows changes against the last commit.

If the file is not under SCC control it shows the unsaved changes compared to what is on disk.

Track Changes feature is also in Komodo Edit, although it does not have the SCC components, so the margin will show unsaved changes to what's on disk.

When a "change" is clicked in the Track Changes margin, you are given the option to _Revert Changes_ or _Share on Kopy.io_. Reverting does exactly what it implies. It reverts that single section. Sharing on [Kopy.io](editor#kopy) will simply push that single section to kopy.io so you can share it with a colleague.

Use Komodo's [Preferences](prefs#prefs_editor) to enable or disable this function.

## <a name="kopy" id="kopy">Kopy.io Integration</a>

kopy.io is a pastebin-like service created by the Komodo developers, it allows you to easily share snippets of code right from Komodo.

To share code via kopy.io, simply select code (or don't - if you want to share the entire file) and right click in the editor. Select "Share Code via kopy.io". If this is your first time using kopy.io in Komodo you will be ran through some introductionary steps.

You can also share code from [Track Changes](#Track_Changes) simply by hitting the "Share via Kopy.io" button.

## <a name="browser_preview" id="browser_preview">Preview in Browser</a>

You can configure Komodo to preview a variety of file types in your default browser, or in the [Editor Pane](workspace#Editor_Pane). The Preview in Browser feature is particularly useful when working with HTML or XML files.

The browser preview will be displayed in a separate window, in the Editor Pane, or in a split view of the Editor Pane, depending on which [preference](prefs#web) has been set.

The context menu in the Editor Pane is only available when the "source" tab is in focus. If Komodo does not support previewing of a specific file type, the Preview in Browser option will not be available from either the toolbar or the View menu.

To preview a file with the Preview in Browser feature:

1.  Open the file in the Komodo Editor Pane. Or, if the file is already open, make sure it is the selected tab in the Editor Pane.
2.  Select **View|Preview in Browser**. A dialog box will appear, prompting you to choose which file to preview.
3.  If you want to preview the current file, select **Preview with this file**, or, if you want to preview using another file that includes the current file (e.g., use an HTML file to preview a CSS file), select **Preview with another file or URL**, then click **Browse** to navigate to the desired file location. If you do not want to be prompted each time you preview a specific file, select **Remember this selection for this file**. If you later decide that you want to specify a different preview selection, change the [Browser Preview](files#browser_preview) file or URL in the current file's [Properties and Settings](files#files_settings_props).
4.  Click **Preview**. The file will be displayed in the Editor Pane or in a separate window, depending on which preference has been set.

## <a name="Markdown_Preview" id="Markdown_Preview">Markdown Preview</a>

View live HTML output directly within Komodo with the Markdown preview. It will update itself whenever you make a change to the Markdown text.

A file must be set to Markdown as it's language. Once this is done you can open the Markdown preview from the tool bar button or through the menu: _View : Markdown Preview_.

## <a name="Minimap" id="Minimap">The Minimap</a>

The Minimap gives a 30,000-foot overview of your document. It uses the same coloring as in the main document, but with a much smaller font. You can either use the scrollbar as usual, or click at a point in the Minimap to go to that point in the editor.

You can change the minimap font size via the minimap context menu on Windows and OSX (to be added to Linux at a later date), or use the usual Ctrl+Shift+MouseWheel combination (Cmd+Shift+MouseWheel on OSX). If you zoom out too far, nothing appears to change, but you'll need to zoom back in the same number of positions to get to the point where the font size again appears to change.

You can show the minimap with specific files via the **View | View Minimap** checkbox menu, or control it globally via the **Editor | Scrolling | Use the Minimap Scrollbar** preference.

## <a name="editor_tabs" id="editor_tabs">Editor Tab Display</a>

Use the following commands on the **Window** menu to manage the way previews and tab groups are displayed in the Editor Pane:

*   **Move to Other Tab Group**: Splits the Editor Pane (if not already split) and moves the active file to the other tab group.
*   **Split View**: Splits the Editor Pane (if not already split) and displays the active file in both tab groups.
*   **Rotate Tab Groups**: If two tab groups are displayed, this option switches between a horizontal and vertical split.

If displayed in the Editor Pane, previews include a toolbar with basic Web browser functionality, including (from left to right) "Back", "Forward" "Reload", and "Stop" buttons.
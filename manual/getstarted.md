[[_TOC_]]

# <a name="getstarted_top" id="getstarted_top">Getting Started with the Sample Project</a>

Komodo's sample project includes a number of programs in different languages. Use these sample programs to familiarize yourself with Komodo's functionality.

## <a name="Opening_the_Sample_Project" id="Opening_the_Sample_Project">Opening the Sample Project and Files</a>

In Komodo's menu bar, click **Projects > Sample Project**. The Sample Project and its associated files will display on the [Places](workspace#places_sidebar) sidebar.

To open a sample program, double-click the file name on the **Places** sidebar. The contents of the file will display in the [Editor Pane](workspace#Editor_Pane).

## <a name="Editing_Sample_File" id="Editing_Sample_File">Editing a Sample Program</a>

Komodo includes sample programs written in Perl, Python, JavaScript, PHP, Tcl, and XSLT. Each program is annotated with comments and exercises that describe Komodo's language-specific features. Open the sample programs for languages that interest you, and read the comments to explore Komodo's editing features.

## <a name="Running_the_Debugger" id="Running_the_Debugger">Debugging a Sample Program</a>

Komodo provides debugging support for Perl, Python, PHP, Ruby, Tcl and XSLT. Komodo works with the core language distribution for Perl, Python, PHP and Ruby to provide interpreter support. XSLT, on the other hand, is entirely self-contained. To debug the sample files for Perl, Python, PHP, Ruby and Tcl, you must configure the location of the language interpreter. See [Configuring the Perl Debugger](debugperl#Configuring_Perl_Debugger), [Configuring the Python Debugger](debugpython#Configuring_Python_Debugger), [Debugging PHP](debugphp#debugphp_top) [Configuring the Ruby Debugger](debugruby#Configure_Ruby_Debugger), or [Configuring the Tcl Debugger](debugtcl#Configuring_Tcl_Debugger), for instructions. Then open the sample file for the desired language, and view the comments in the "Debugging" section. General debugging functionality is discussed below.

1.  **Breakpoints**: In the sample program, click on the gray margin to the immediate left of the Editor Pane. A green circle will appear, indicating that a [breakpoint](debugger#breakpoints_and_spawnpoints) has been set. When you run the debugger, program processing will stop at lines where breakpoints have been set.
2.  **Start / Step Over / Step In**: To start [debugging](debugger#debugger_top), click the "Go" button on the Debug Toolbar. When debugging begins, the [Bottom Pane](workspace#Output_Pane) will be displayed beneath the Editor Pane in the Komodo workspace. The program will run until a breakpoint is encountered; when program execution pauses at a breakpoint, click "Step In" to move through the program in single line increments, or "Step Over" to execute the entire function (as applicable), or "Step Out" to execute the remainder of a function (as applicable).
3.  **Debug Tab**: The tab labeled **Debug: <_filename_>** is displayed when debugging begins. In addition to the debug output, the [Debug tab](debugger#debug_session) displays the call stack, variables, and variable values.

* * *
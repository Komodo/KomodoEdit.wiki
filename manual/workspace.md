[[_TOC_]]

# <a name="workspace_top" id="workspace_top">The Komodo Workspace</a>

## <a name="Menus" id="Menus">Menus</a>

The default drop-down menus are: **File**, **Edit**, **Code**, **Navigation** **View**, **Debug**, **Project**, **Tools**, and **Help**. The functions accessed from each menu are described in detail in the relevant section of the User Guide. For example, the items accessed from the Debug menu are described in [Debugging Programs](debugger#debugger_top).

On **Mac OS X**, there is also a **Komodo** menu on the far left.

## <a name="Context_Menus" id="Context_Menus">Context Menus</a>

Komodo displays right-click context menus with options relative to the area of Komodo where the option was invoked, depending the location of the mouse pointer. Use the left mouse button to select items from context menus.

*   **Menu Bar Areas and Toolbar Areas**: Options to view or hide individual toolbars and toolbar text (unavailable on Mac OS X).
*   **Projects Sidebar (Project Name)**: Options to open, save, activate, and close the projects, and to add a file to the selected project.
*   **Projects Sidebar (File Name)**: Options to edit, remove or export the selected file ,and access to [source code control](scc#scc_commands) commands.
*   **Toolbox Sidebar**: Options to work with the specified component.
*   **Editor Pane (File Editing Area)**: Options to cut, copy, and paste text, to set a breakpoint, and to edit the [file properties and settings](files#files_settings).
*   **Editor Pane (Tabs)**: Options to close the selected file and to view the file's properties and settings.
*   **Bottom Pane**: The context menus available on tabs in the [Bottom Pane](#Output_Pane) (e.g. the **Debug** tab and the **Breakpoints** tab) contain subsets of Komodo's top-level menus.  

    [[img/tab_cntxt_menu.gif]]

## <a name="Toolbars" id="Toolbars">Toolbars</a>

To hide or show toolbars, or to hide or show button text, do one of the following:

*   From the **View** menu, select **Toolbars**.
*   Right-click on a menu bar or toolbar, and toggle the check mark beside the pertinent option.
*   From the **Edit** menu, select **Preferences**. (On Mac OS X, from the **Komodo** menu, select **Preferences**.) Then, click the **Appearance** option and select or clear the desired options.

The Standard Toolbar provides quick access to common editing functions. Launch the Komodo User Guide by clicking the Help button.

[[img/toolbar_std.png]]  

The Tools Toolbar contains the commonly used commands on the **Tools** menu, including [Preview in Browser](editor#browser_preview), the [Regular Expression Toolkit](regex#regex_top), and the [the interactive shell](intshell#intshell_top).

[[img/toolbar_tools.png]]Komodo IDE only  

The Workspace Toolbar toggles the main components of the Komodo workspace. Use this toolbar to show/hide the [Left Pane](#Left_Pane), [Bottom Pane](#Output_Pane) and [Right Pane](#Right_Pane), and to display or shift focus to a specific tab in one of these panes (e.g. the **Toolbox** tab).

[[img/toolbar_wkspc.png]]  

The Debug Toolbar provides quick access to common debugging functions, such as Step In and Step Over. For more information about debugging programs, see [Debugging Programs](debugger#debugger_top).

[[img/toolbar_debug.png]]Komodo IDE only  

Use the Open/Find Toolbar to open files and search for strings. Find strings in files currently displayed in the editor or in files not currently open in Komodo but located on the filesystem. See [Open/Find Toolbar](search#search_find_toolbar) for more information.

[[img/toolbar_open_find.png]]  

The Source Code Control Toolbar Komodo IDE only makes it easy to work with files that are stored in [Perforce](http://www.perforce.com/) or [CVS](http://www.nongnu.org/cvs/). For more about using the Source Code Control Toolbar, see [Source Code Control](scc#scc_commands).

[[img/toolbar_scc.png]]Komodo IDE only  

The Macros Toolbar makes it easier to record, play and save macros. For more information see [Macros](macros#macros_top).

[[img/toolbar_macro.png]]  

For users of PDK 6.0 and later, the PDK Toolbar provides quick access to Perl Dev Kit tools. Buttons for launching the core PDK tools (PerlApp, PerlSvc, PerlCtrl, and PerlTray) are grayed out unless a Perl file is the active file in the Editor Pane. Availability of buttons depends on which features are included in your PDK version. If the PDK is not installed on your system, all toolbar options are grayed out when the PDK Toolbar is displayed. For more information on how the PDK integates with Komodo, see [Komodo and the Perl Dev Kit](pdk#pdk_top).

[[img/toolbar_pdk.png]]  

It is also possible to create [Custom Toolbars](custtbi#custtbi_top) consisting of items in the [Toolbox](toolbox#toolbox_top) or Komodo [projects](project#project_top) (e.g. run commands, code snippets and directory shortcuts).

## <a name="moveable_widgets" id="moveable_widgets">Panes and Movable Widgets</a>

The Editor Pane has three panes surrounding it which can be shown or hidden as required. Listed below are the default locations of sidebars and tabs, but any of these "widgets" can be moved by right clicking on its title and selecting **Move widget to** (Right Pane|Left Pane|Bottom Pane|New Floating Pane).

## <a name="Left_Pane" id="Left_Pane">Left Pane</a>

The Left Pane of the Komodo workspace contains the **Places**, **Code** and **DOM** sidebars.

### <a name="places_sidebar" id="places_sidebar">Places</a>

The **Places** sidebar displays a file manager and a list of recently used projects. To display it, select **View|Tabs & Sidebars|Places**, or use the associated [key binding](prefs#Config_Key_Bindings).

[[img/places_projects.png]]  

Related Topics:

*   [Places](places)
*   [Projects](project)
*   [Managing Sidebars, Tabs and Panes](#manage)

### <a name="Code_Tab" id="Code_Tab">Code Sidebar</a> (Komodo IDE only)
The **Code** sidebar displays a hierarchical view of all code symbols (for example, variables, methods, imports) in an open file. Symbols can be sorted and filtered, and the current scope of a symbol can be located. To display the **Code** sidebar, select **View|Tabs & Sidebars|Projects**, or use the associated [key binding](prefs#Config_Key_Bindings).

[[img/sidebar_code.png]]  

Related Topics:

*   [Code Browser](codeintel#codeintel_codebrowser)
*   [Managing Sidebars, Tabs and Panes](#manage)

### <a name="DOM_Tab" id="DOM_Tab">DOM Viewer Sidebar</a> (Komodo IDE only)
The **DOM Viewer** tab displays the DOM nodes (e.g. elements and attributes) of the current document as a collapsible tree. The DOM Viewer lets you find, view and jump to any of these nodes quickly.

[[img/sidebar_dom.png]]  

Related Topics:

*   [DOM Viewer](dom#dom_top)
*   [Managing Tabs and Panes](#manage)

### <a name="DB_Explorer_Tab" id="db_tab">Database Explorer Sidebar</a> (Komodo IDE only)
The **[Database Explorer](db_explorer#database_exp_top)** shows ...

## <a name="Right_Pane" id="Right_Pane">Right Pane</a>

The Right Pane of the Komodo workspace contains the [Toolbox](toolbox#toolbox_top) and, optionally, a [Shared Toolbox](toolbox).

### <a name="Toolbox_Tab" id="Toolbox_Tab">Toolbox Sidebar</a>

Use the **Toolbox** sidebar to manage and store Komodo components (for example, code snippets, commands, and URLs). Add items to the Toolbox, as well as to folders within the Toolbox. Items can be imported to the Toolbox and exported as Komodo project files and packages. Items added to the Toolbox are displayed with associated icons for easy identification. To display the **Toolbox** sidebar, select **View|Tabs & Sidebars|Toolbox**, or use the associated [key binding](prefs#Config_Key_Bindings).

[[img/sidebar_toolbox.png]]  

Related Topics:

*   [Using the Toolbox](toolbox#toolbox_top)
*   [Managing Tabs and Panes](#manage)

### <a name="Shared_Toolbox_Tab" id="Shared_Toolbox_Tab">Shared Toolbox Sidebar</a> (Komodo IDE only)
A Shared Toolbox has the same functionality as the [Toolbox](#Toolbox_Tab) except that it can be shared among multiple users. For example, use a Shared Toolbox to store code snippets that are frequently used by a number of programmers. The **Toolbox** sidebar is only available if the Shared Toolbox preference has been set (select **Edit|Preferences|Shared Support**, or, on Mac OS X, select **Komodo|Preferences|Shared Support**).

Related Topics:

*   [Shared Toolboxes](toolbox#toolbox_top)
*   [Managing Tabs and Panes](#manage)

## <a name="Editor_Pane" id="Editor_Pane">Editor Pane</a>

The large pane in the middle of the Komodo workspace is the Editor Pane. The Editor Pane is used for editing and debugging. Each open file has a corresponding tab at the top of the Editor Pane. Change the order of the tabs by clicking and dragging tabs to the desired position. The name of the active file (that is, the file that is currently displayed in the Editor Pane) is displayed in bold text. Use the left and right arrow buttons on the right side of the tabs to scroll though open files. Use the close button "X" on the right side of the tab display to close the active file. An asterisk beside the filename indicates that the file has been changed since it was opened, and needs to be saved. If a file is under source code control, a [file status icon](scc#file_status) to the left of the filename indicates its current status.

[[img/editor_pane.png]]  

Related Topics:

*   [Editing Files](editor#editor_top)
*   [Managing Projects and Files](project#project_top)
*   [Managing Tabs and Panes](#manage)

## <a name="Output_Pane" id="Output_Pane">Bottom Pane</a>

The Bottom Pane spans the width of the Komodo workspace and displays at the bottom of the screen. The Bottom Pane contains the following tabs:

*   **Breakpoints Tab**: manage [breakpoints and spawnpoints](debugger#breakpoints_and_spawnpoints) in the current debugging session(s)
*   **Command Output Tab**: displays the results of commands run in the [Run Command](run#run_create) dialog box
*   **Find Results Tabs**: displays the results of the **Find All**, **Find in Files** or **Replace in Files** functions
*   **Test Results**: displays [Unit Testing](unittest) results.
*   **Notifications Tab**: displays details of [source code control](scc#scc_top) commands, code intelligence notifications, and other errors, warnings and messages.
*   **Syntax Checking Status**: shows errors and warnings for [Syntax Checking](editor#Linting).
*   **Interactive Shell Tab**: displayed when the [interactive shell](intshell#intshell_top) is launched as a stand-alone tool or from within a debugging session
*   **Debug Tab**: consolidates views of the [debugger output](debugger#output_tab), [call stack](debugger#Call_Stack), [program variables](debugger#viewing_variables) (local and global), and [watched variables](debugger#Watching_Variables).

[[img/bottom_pane.png]]  

The Breakpoints, Test Results, Interactive Shell, and Debug tabs are only available in [Komodo IDE](http://activestate.com/products/komodo_edit/edit_vs_ide.plex).

## <a name="Status Bar" id="Status_Bar">Status Bar</a>

At the very bottom of each Komodo window is the Status Bar. From left to right, it displays:

*   **Editor Mode**: when using Vi Emulation, this shows which mode you are in (e.g. Visual vs. Insert).
*   **Status**: shows messages from Komodo describing events (e.g. the return of external commands).
*   **[Section List](sections_list)**: an expandable list of code or markup objects in the current file. When not expanded, it displays the object at the current cursor position.
*   **Syntax Checking Status**: shows the current status of syntax checking. Clicking this gives options to "Check Syntax Now", "Jump to next result", or "Clear warning/error squiglies".
*   **File Encoding**: shows the encoding of the current file (e.g. ASCII, UTF-8, Latin-1, etc.)
*   **Line and Column position**: shows the current position of the cursor.
*   **Selection**: shows the character and line count of the selection (if there is one).
*   **Language**: shows which programming language Komodo is parsing the current file as. Click to select a different language from the pop-up list or "Reset to best guess."

[[img/status_bar.png]]  

## <a name="manage" id="manage">Managing Tabs, Sidebars and Panes</a>

Use the View menu, Workspace Toolbar or Komodo [key bindings](prefs#Config_Key_Bindings) to choose which sidebars and tabs are displayed in the Komodo workspace.

### <a name="show_hide_tabs" id="show_hide_tabs">Showing and Hiding Tabs and Sidebars</a>

To display a tab or sidebar in the left, right or bottom pane, select **View|Tabs & Sidebars|<_Name_>**, or see Komodo's default key bindings (Help|List Key Bindings) for the appropriate keyboard shortcut. Alternatively, click the **Show Specific Sidebar/Tab** button on the Workspace toolbar.

### <a name="show_hide_panes" id="show_hide_panes">Showing and Hiding Panes</a>

To show and hide the left, right or bottom pane, click the associated button on the Workspace Toolbar. Click the close arrow in the top right corner of a pane to close it.

### <a name="Resizing_Panes" id="Resizing_Panes">Resizing Panes</a>

When you are focusing on coding alone, you may want to maximize the Editor Pane. To increase the size of the Editor Pane, hide the Left Pane and the Right Pane. The Left, Right and Bottom Panes can be resized by clicking and dragging.

### <a name="Combining_Tabs" id="Combining_Tabs">Combining Tabs</a>

Widgets in panes can be combined into one tab by right-clicking on a tab and choosing any option from the **Combine With Tab** submenu. They can be separated into their own tab again by choosing the **Separate Tab** option.

### <a name="Floating_Panes" id="Floating_Panes">Floating Panes</a>

Any of the sidebars and tabs can be detached from the main Komodo window by right clicking on its title and selecting **Move to Pane|New Floating Pane**. The new window can then be repositioned on screen as desired. The widgets can be returned to the Komodo window either by using the same menu, or simply closing its window. It is also possible to float all of the tabs at once by selecting the **Detach Pane** option in the menu.

## <a name="full_screen" id="full_screen">Enabling Full Screen Mode</a>

To take advantage of as much of the Komodo workspace as possible, select **View|Full Screen**. When Full Screen mode is enabled, the workspace is maximized, and the toolbars and status bar are hidden. To restore the previous view, select **View|Full Screen** again.

* * *
[[_TOC_]]

# <a name="macros_top" id="macros_top">Macros</a>

Macros are scripts which automate Komodo. They are stored [toolboxes](toolbox#toolbox_top) and can be launched by double-clicking the macro icon, pressing an associated [custom key binding](#key_bindings), or by binding them to event [triggers](#triggers_macros).

The **Macros** toolbar provides quick access for recording, running, and saving macros. To show or hide the toolbar, select **View|Toolbars|Macros**. You can also use the **Tools|Macros** menu items.

## <a name="creating_macros" id="creating_macros">Creating Macros</a>

Macros can be created by recording keystroke and command sequences, or written from scratch in JavaScript or Python using the [Macro API](macroapi#macroapi_top).

### <a name="macros_recording" id="macros_recording">Recording Macros</a>

Recording is a simple method for creating a macro. Only keystrokes (not mouse movements) are recorded.

To record a macro:

1.  Select **Tools|Macros|Start Recording** (or use the **Record Macro** button in the Macro toolbar). The Komodo status bar displays "Recording Macro".
2.  In the Editor Pane, enter the keystrokes to store in the macro. While entering keystrokes, pause recording by selecting **Tools|Macros|Pause Recording**. Select **Start Recording** when ready to resume macro creation.
3.  To end macro recording, select **Tools|Macros|Stop Recording**. The status bar displays "Macro Recorded".

**Note**: Though keystrokes in the Editor pane can be captured and recorded in this manner, several Komodo commands cannot. If your resulting macro does not replay certain operations, you may be able to add them manually by editing the recorded macro. Consult the [Writing Macros](#macros_writing) section in conjunction with the [Command ID List](commandid) and the [Macro API](macroapi#macroapi_top) for further information.

To save the most recent macro:

1.  Select **Tools|Macros|Save to Toolbox**, or click **Macro: Save to Toolbox** on the Macro Toolbar.
2.  Give the new macro a unique name in the **Enter name for new macro** field. A reference to the macro is automatically added to the [Toolbox](toolbox#toolbox_top).

### <a name="macros_writing" id="macros_writing">Writing Macros</a>

Use the "New Macro" Properties dialog box to write macros in either Python or JavaScript. This dialog box has tabs for specifying [key bindings](#key_bindings) and Komodo event [triggers](#triggers_macros) that invoke the macro automatically.

To add a macro:

1.  Select **Add New Macro...** from the Toolbox drop-down menu or a folder's right-click context menu.
2.  **Language**: Specify the language (Python or JavaScript) in which to program the macro.
3.  Set any desired [macro properties](#macros_properties).
4.  Write the macro in the editor field or save what you have so far by clicking **OK**. You can open it in an editor tab by right-clicking on the macro icon and selecting **Edit Macro**. This is useful as it provides autocompletion and other Komodo editing features.

Refer to the [Macro API](macroapi#macroapi_top) for information about writing JavaScript and Python macros in Komodo.

## <a name="macros_running" id="macros_running">Running Macros</a>

To run the most recently recorded macro, select **Tools|Macros|Execute Last Macro**. If the Macro Toolbar is open (**View|Toolbars|Macro**), click **Macro: Run Last Macro**.

To run a macro that has been saved to a [project](project#project_top) or [toolbox](toolbox#toolbox_top), double-click the macro or use the key binding you have assigned to it. Alternatively, right-click the macro and select **Execute Macro**.

## <a name="macros_managing" id="macros_managing">Managing Macros</a>

Macros can be dragged into any [toolbox](toolbox#toolbox_top) or toolbox folder. Right-clicking on a macro brings up a context menu with the following additional options:

*   **Execute Macro**: Runs the selected macro.
*   **Edit Macro**: Opens the macro in an editor tab.
*   **Cut/Copy/Paste**: Used to duplicate or move a macro when dragging is not convenient (e.g. to a project which is currently closed).
*   **Show in File Manager**: Shows the JSON file for the macro in the system's default file manager.
*   **Export as Zip File...**: Exports the macro in a standard ".zip" archive.
*   **Rename**: Changes the macro name.
*   **Delete**: Permanently removes the selected macro from the toolbox.

## <a name="macros_properties">Macro Properties</a>

Right-click on a macro and select **Properties** to view or edit the macro or configure the following properties.

### <a name="key_bindings" id="key_bindings">Assigning Key Bindings to Macros</a>

Use the **Key Binding** tab to specify a key combination or sequence for invoking the macro. To add a new keybinding:

1.  Select the **New Key Sequence** field
2.  Press the desired key combinations. The **Key Sequence Currently Used By** field will alert you if there are any conflicts.
3.  Click **Add** (multiple keybindings are allowed).
4.  Click **OK** on the Properties dialog box to close it.

If the macro is in a toolbox, the assigned keybinding will always trigger the macro. If it's in a project, the keybinding will work only when that project is open.

### <a name="Cust_Icons" id="Cust_Icons">Assigning Custom Icons to Macros</a>

The default macro icon can be replaced with custom icons. Komodo includes more than 600 icons, but you can use any 16x16-pixel image you wish.

To assign a custom icon to a macro:

1.  In the macro's Properties dialog box, click **Change Icon**.
2.  In the Pick an Icon dialog box, select an icon set from the drop list, choose a new icon, and click **OK**. To choose an icon from your filesystem, click **Choose Other**, and browse to the desired image file.
3.  Click **OK** on the Properties dialog box to close it. The custom icon is displayed next to the macro.

To revert to the default icon for a selected macro, use the **Reset** button.

### <a name="run_background" id="run_background">Running Macros in the Background</a>

Macros that invoke and do not affect the current file should be run in the background to minimize interference with Komodo responsiveness. Macros that run in the background are run in threads (Python), or in a timeout (JavaScript). To set this option:

1.  Right-click the macro in the Toolbox and select **Properties**.
2.  Select the **Run in Background** option.
3.  Click **Apply**.

If a macro is not associated with a Komodo event, it can run either in the foreground or in the background.

Macros that perform "editor" functions or modify open files should always run in the foreground to "block" and prevent user interference. This prevents the user from moving the cursor and disrupting the macro currently in progress.

### <a name="triggers_macros" id="triggers_macros">Specifying Macro Triggers</a>

Macros can be configured to execute on certain Komodo events. When an event occurs (for example, a file is opened in Komodo), the macro is triggered.

Check to make sure macro triggers are enabled in the [Projects and Workspace](prefs#projects) preferences. In the **Triggering Macros** area, select **Enable triggering of macros on Komodo events**, and then click **OK**.

To add a trigger to a macro:

1.  Select the **Triggers** tab on the Macro Properties dialog
2.  Select the **Macro should trigger on a Komodo event** check box.
3.  Choose one of the following triggers:
    *   On startup (occurs at the end of the Komodo startup process)
    *   After file open
    *   Before file save (see [Macro Return Values](#macros_return_values) below)
    *   After file save
    *   Before file close (see [Macro Return Values](#macros_return_values) below)
    *   After file close
    *   On shutdown (see [Macro Return Values](#macros_return_values) below)
    *   On a system notification
4.  Set the **Rank** (optional): Enter a numerical rank for the macro. For example, if three macros all invoke "After a file is opened", a macro executes first (100), second (101), or third (102). The default is 100 to provide room for macros to run before the default (1-99). Note that if two macros trigger on the same event with the same rank, both execute in indeterminate order.
5.  Click **Apply**.

#### <a name="macros_trigger_subject">Trigger Macro subject Variable</a>

Trigger macros run with an argument called "subject", available as a global variable within the macro. This variable references the [ko.views.manager.currentView object](macroapi#macroapi_js) for post-open, pre/post-save, and pre-close trigger macros. For post-close macros, it references the URI since the view object is empty at that point. For example, in a macro with an "After file open" trigger you could use:

```
alert("Just opened file " + subject.document.displayPath);
```

#### <a name="macros_return_values">Macro Return Values</a>

Komodo macros that use the event triggers "Before file save", "Before file close", or "On shutdown", can make use of return values. Macros that return that return a true value (e.g. `True` in Python, `true` in JavaScript) can interrupt the process under execution. For example, the following JavaScript macro triggering "Before file save" prevents you from saving files on Sunday:

```
var currentTime = new Date();
if (currentTime.getDay() == 7) {
  alert("Never on a Sunday!")
  return true;
}
else {
  return null;
}
```

## <a name="vi_macros" id="vi_macros">Vi Command Mode Macros</a>

Komodo's [Vi emulation](vikeybind#vi_emulation) offers a command-line mode. Entering '**:**' opens a text box for entering commands. To access a macros from this mode, create a [toolbox](toolbox) folder named **Vi Commands** and move or copy the macro into it. Type the macro name in the Vi command text box to run it.

* * *
[[_TOC_]]

Events and Notifications
========================

This document describes the current set of DOM events and observer
notifications used by Komodo.

DOM Events
==========

Dom events occur within the context of a window and can bubble/cascade
over multiple elements (Nodes) in the DOM hierarchy.

### Komodo Events

-   **komodo-ui-started**

    Sent after Komodo startup UI initialization is complete. Sent to the
    window.

-   **komodo-post-startup**

    Sent a few seconds after *komodo-ui-started*. Sent to the window.

-   **workspace-restored**

    Sent after workspace has been fully restored. Sent to the window.

-   **view\_opened**

    View (event.originalTarget) has just been opened. Sent to the view.

-   **view\_closing**

    View (event.originalTarget) is about to be closed. Sent to the view.

-   **view\_closed**

    View (event.originalTarget) has just been closed - happens at the
    very last moment, so some things will not be available, such as the
    document. Sent to the view.

-   **view\_list\_closed**

    No views opened anymore. Sent to the viewlist class.

-   **current\_view\_changed**

    View (event.originalTarget) has just been made current. Sent to the
    viewlist class.

-   **current\_view\_linecol\_changed**

    View (event.originalTarget) editor (caret) position has changed.
    Sent to the view. DataEvent, containing 'currentPos', 'line' (0
    offset) and 'column' of where the caret is now positioned.

-   **current\_view\_scroll\_changed**

    View (event.originalTarget) scrolling position has changed. Sent to
    the view.

-   **view\_document\_attached**

    View (event.originalTarget) now has a koDoc attached. Sent to the
    view.

-   **view\_document\_detaching**

    View (event.originalTarget) is about to have it's koDoc detached.
    Sent to the view.

-   **view\_dirty\_status\_changed**

    View (event.originalTarget) has been modified and now has an unsaved
    buffer. Sent to the view.

-   **current\_view\_encoding\_changed**

    Current view's encoding has been changed. Sent to the window.

-   **current\_view\_language\_changed**

    Current view's programming language has been changed. Sent to the
    window.

-   **editor\_text\_modified**

    Sent when the editor text has been changed. Sent to the window. The
    event.data contains these attributes: 'view', 'position',
    'modificationType' (insertion or deletion), 'text', 'bytelength',
    'linesAdded', 'line', 'foldLevelNow' and 'foldLevelPrev'.

-   **editor\_margin\_clicked**

    Sent when one of the editor margins is clicked on. Dispatched to the
    view. The event.data contains these attributes: 'view', 'margin'
    (number 0-4), 'position', 'line', and 'modifiers'.

-   **editor\_dwell\_start**

    Sent when the mouse hovers over the particular editor position.
    Dispatched to the view. The event.data contains these attributes:
    'view', 'position', 'x', and 'y'.

-   **editor\_dwell\_end**

    Sent when the mouse ends it's hovering over a particular editor
    position. Dispatched to the view. The event.data contains these
    attributes: 'view', 'position', 'x', and 'y'.

-   **scintilla-add-char**

    Sent when the editor adds a character, originated by a key press
    event. Sent from scintilla editor inside the view. DataEvent,
    containing 'pos' and 'charCode' of where the character was added.

-   **file\_saved**

    Sent after the editor file has been saved. Sent to the window.
    DataEvent, containing 'view' for which view's editor was saved.

-   **bookmark\_added**

    Sent when an editor bookmark is added. Sent to the window.
    DataEvent, containing 'line' (0 offset) of where the bookmark was
    added.

-   **bookmark\_deleted**

    Sent when an editor bookmark is removed. Sent to the window.
    DataEvent, containing 'line' (0 offset) of where the bookmark was
    removed.

-   **project\_opened**

    Sent when an project is opened. Sent to the window.

-   **current\_project\_changed**

    Sent when the active project is changed. Sent to the window.

-   **current\_project\_saved**

    Sent when a project is saved. Sent to the window.

-   **codeintel\_status\_changed**

    Sent when the codeintel system is activated (started) or deactivated
    (stopped). You can use `` `ko.codeintel.isActive ``\` to check the
    current status.

-   **codeintel\_autocomplete\_showing**

    Sent when the codeintel completions dialog is first shown. Sent to
    the view. DataEvent, containing 'trg' codeintel trigger.

-   **codeintel\_autocomplete\_selected**

    Sent when an autocompletion selection is chosen and about to be
    inserted into the editor. Sent to the scintilla editor inside the
    view. DataEvent, containing 'position' and 'text' to insert.

-   **debugger\_state\_changed**

    When the debugger's state (running, stopped) has changed. Sent to
    the window.

### Using DOM Events

Here is an example of Komodo dom events:

> var listener = function(event) {  
> var view = event.originalTarget; alert("komodo view changed to: " +
> view.koDoc.displayPath);
>
> }; window.addEventListener(listener, "current\_view\_changed");

Here is an example of sending a dom event from Komodo:

> xtk.fireEvent(window, "hi\_there");

nsIObserver Notifications
=========================

The nsIObserver notifications are a litte different, in that they are
sent globally, rather than through a specific window (like DOM events).

### Komodo nsIObserver notifications

-   **komodo-ui-started**

    Sent after Komodo startup UI initialization is complete.

-   **komodo-post-startup**

    Sent a few seconds after *komodo-ui-started*.

-   **application-activated**

    A notification on Windows and OSX when Komodo is made the active
    application in the window manager (not available on Linux).
    'subject' is a nsISupportsPRBool - true when activated, false when
    deactivated.

-   **open-url**

    Notifies that Komodo should open the given url. 'data' is the url.

-   **open\_file**

    Same as open-url.

-   **project\_added**

    Sent when a project is opened/added. 'subject' is a koIProject.

-   **project\_removed**

    Sent when the project is removed. 'subject' is a koIProject.

-   **current\_project\_changed**

    Sent when the active project is changed. 'subject' is a koIProject
    (or None when no project is active).

-   **scheme-changed**

    The editor color scheme has been changed (e.g. the "Fonts and
    Colors" preferences). 'subject' is the koIScintillaScheme instance,
    'data' contains the scheme name.

-   **keybinding-scheme-changed**

    The editor keybinding scheme has been changed (e.g. the "Editor \>
    Keybindings" preferences). 'subject' is the koIKeybindingScheme
    instance, 'data' contains the scheme name.

-   **status\_message**

    Used to send to the statusbar, to display the given status message.
    'subject' is a koIStatusMessage instance.

-   **file\_changed**

    Sent to notify that the given file/project/tool has been changed
    somehow. 'data' is a url. The file status service watches for this
    notification, and subsequently schedules the file to have it's
    status (scc, permissions) checked in the background.

-   **file\_status**

    The file status service sends this notification when it detects the
    status of a file has changed (scc, permissions). 'data' is a list of
    url's (seperated by newlines).

-   **codeintel\_buffer\_scanned**

    The codeintel system has finished (re)scanning the given buffer.
    'subject' is a koICodeIntelBuffer, 'data' is the path of the buffer.

-   **user\_environment\_changed**

    The user environment changed in Komodo, which may be caused from the
    user customing the environment preferences, or switching to/from a
    project that defined custom environment settings.

-   **invocation\_terminated**

    A debugger session has finished/terminated.

-   **run\_terminated**

    A run command has finished/terminated. 'subject' is a koIRunProcess.

### Using nsIObserver notifications

Here is an example of observing notifications:

> var obsSvc = Components.classes[<'@mozilla.org/observer-service;1'>]  
> .getService(Components.interfaces.nsIObserverService);
>
> var listener = {  
> observe: function(subject, topic, data) {  
> alert("received observer subject: " + subject);
>
> }
>
> }; obsSvc.addObserver(listener, "application-activated", false);

Here is an example of sending notifications:

> var obsSvc = Components.classes[<'@mozilla.org/observer-service;1'>]  
> .getService(Components.interfaces.nsIObserverService);
>
> obsSvc.notifyObservers(null, "my-topic", "some string data");
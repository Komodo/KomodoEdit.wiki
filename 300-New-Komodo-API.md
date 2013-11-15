Define a better core editor API. Make it easily accessible, easy to use and ensure it's properly documented.

Examples (conceptual):

 * ko.views.manager.currentView (really? ain't that a little verbose?), how about ko.editor, or ko.currentEditor?
 * make a lightweight wrapper around Scintilla, to provide common operations like: next word, nextStylingPosition, isIdentifier, isKeyword...
 * ensure there are events dispatched for common editor operations - text modified, paste, keypress, scrolling, resize

**Concept**

 * [Concept Implementation](http://bugs.activestate.com/show_bug.cgi?id=101685#c1)
 * [Pseudo-code of how the API "could" be used](https://gist.github.com/Naatan/7375126)
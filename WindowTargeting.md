Window targeting is the process of selecting a Win32 window handle that identifies the application or specific window that should be the recipient of an action.

PowerOverlay supports a few different modes of window targeting depending on the needs and semantics of a specific action:

* Single or multiple targets
* Predefined window targets such as the desktop or Windows She'll
* Individual top-level windows, identified by application executable, window title or both. Regular expressions are supported
* The "active application" which is the application window that was in the foreground when PowerOverlay was activated

Note that application windows are enumerated in Z-index order. This only makes a difference when only a single match is targeted. Note also that hidden windows and topmost windows are not matched at present.
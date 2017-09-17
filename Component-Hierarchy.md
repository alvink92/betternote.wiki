# React Component Hierarchy

## Root
* ```Root```
  * ```App```
    * ```NavBarContainer```
    * ```MainContentContainer```
    * ```OverlayContainer```
      * Route: ```/#/:type/new```

## NavBarContainer
* ```NavBarContainer```
  * Components
    * ```NewNoteButtonContainer``` + ```NewNoteButton```
    * ```IndexButtonContainer``` + ```IndexButtons```
    * ```LogoutButtonContainer``` + ```LogoutButton```

## MainContentContainer
* ```MainContentContainer```
  * ```SlidingPanel```
    * Route(exact): ```/#/notebooks``` OR ```/#/tags```
  * ```NotesIndexSidebar```
    * State: ```ui.notesIndexDisplay```
  * ```MainContent```
    * State: ```ui.currentNoteDisplay```

## OverlayContainer
* ```OverlayContainer```
  * Components
    * ```NewNoteForm```
      * Route: ```/#/notes/new```
      * State: ```notes```
    * ```NewNotebookForm```
      * Route: ```/#/notebooks/new```
      * State: ```notebooks```
    * ```NewTagForm```
      * Route: ```/#/tags/new```
      * State: ```tags```
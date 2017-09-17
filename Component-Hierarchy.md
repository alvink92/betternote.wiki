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
    * ```ButtonGroup```
      * ```NewNoteButton```
    * ```ButtonGroup```
      * ```NotesIndexButton```
      * ```NotebooksIndexButton```
      * ```TagsIndexButton```
    * ```ButtonGroup```
      * ```LogoutButton```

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
  * ```NewNoteForm```
    * Route: ```/#/notes/new```
  * ```NewNotebookForm```
    * Route: ```/#/notebooks/new```
  * ```NewTagForm```
    * Route: ```/#/tags/new```
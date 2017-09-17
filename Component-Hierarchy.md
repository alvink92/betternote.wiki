# React Component Hierarchy

## Root
* ```Root```
  * ```App```
    * ```NavBarContainer```
    * ```MainContentContainer```
    * ```OverlayContainer```
      * Route: ```/#/:format/new```

## NavBarContainer
* ```NavBarContainer```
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
  * ```MainContent```

## OverlayContainer
* ```OverlayContainer```
  * ```NewNoteForm```
    * Route: ```/#/notes/new```
  * ```NewNotebookForm```
    * Route: ```/#/notebooks/new```
  * ```NewTagForm```
    * Route: ```/#/tags/new```
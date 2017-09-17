# React Component Hierarchy

## Root
* ```Root```
  * ```App```
    * ```NavBarContainer```
      * Route: ```/#/```
    * ```MainContentContainer```
      * Route: ```/#/```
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
  * ```SlidingPanelContainer```
    * Route(exact): ```/#/notebooks``` OR ```/#/tags```
  * ```NotesIndexContainer```
  * ```MainContentContainer```

## OverlayContainer
* ```OverlayContainer```
  * ```NewNoteForm```
    * Route: ```/#/notes/new```
  * ```NewNotebookForm```
    * Route: ```/#/notebooks/new```
  * ```NewTagForm```
    * Route: ```/#/tags/new```
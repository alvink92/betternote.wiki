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
  * Components
    * ```SlidingPanel```
      * Route(exact): ```/#/notebooks``` OR ```/#/tags```
    * ```NotesIndexSidebar```
      * State: ```notes```, ```ui.notesIndexDisplay```
    * ```MainContent```
      * State: ```notes[:id]```, ```ui.currentNoteDisplay```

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

## SlidingPanel
* ```SlidingPanel```
  * Components
    * Placeholder

## NotesIndexSidebar
* ```NotesIndexSidebar```
  * Components
    * ```NotesIndexingTypeTitle```
      * Route: ```/#/:indexingType```
    * ```NotesIndexedItems``` + ```NotesIndexedItem```
      * State: ```notes```, ```ui.notesIndexDisplay```

## MainContent
* ```MainContent```
  * Components
    * ```TextStyleEditorBar```
    * ```Title``` + ```Body```
      * State: ```user[:id]```, ```ui.currentNoteDisplay```
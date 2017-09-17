# React Component Hierarchy


## Top Level Components
* Root
  * App
    * NavBar 
    * NotesIndexView
    * Switch - TagsSlidingPanel, NotebookSlidingPanel (Hidden)
    * MainContent

## Nav Bar
* NavBar
  * Icon
  * ButtonGroup1
    * NewNoteButton
  * ButtonGroup2
    * NotesIndexButton - default
    * NotebooksIndexButton
    * TagsIndexButton
  * LogoutButton
    * LogoutMenu

## Notes
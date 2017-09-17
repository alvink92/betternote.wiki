# React Component Hierarchy


## Top Level Components
* Root
  * App
    * NavBar 
    * NotesIndexPanel
    * SlidingPanel(hidden)
    * MainContent

## Nav Bar
* NavBar
  * Icon
  * ButtonGroup1
    * NewNoteButton
  * ButtonGroup2
    * NotesIndexButton
      * State(default): notes[:user_id], ui
    * NotebooksIndexButton
      * State: notebooks[:user_id], ui
    * TagsIndexButton
      * State: tags[:user_id], ui
  * ButtonGroup3
    * LogoutButton
      State: session

## NotesIndexPanel
* NotesIndexPanel
  * 
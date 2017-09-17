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
    * NotebooksIndexButton
    * TagsIndexButton
  * ButtonGroup3
    * LogoutButton
    * State: session

## NotesIndexPanel
* NotesIndexPanel
  * Header
  * NotesIndexContainer
    * NoteIndexItems

## SlidingPanel
* SlidingPanel
  * PanelHeader
  * Searchbar
  * PanelTypeIndexContainer
    * PanelTypeIndexItems

## MainContent
* MainContent
  * TextStyleEditorBar
  * Content
    * Header
    * Body
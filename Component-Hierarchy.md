# React Component Hierarchy

## Root
* Root
  * App
    * NavBarContainer
    * MainContentContainer
    * OverlayContainer(hidden)

## NavBarContainer
* NavBarContainer
  * Icon
  * ButtonGroup1
    * NewNoteButton
  * ButtonGroup2
    * NotesIndexButton
    * NotebooksIndexButton
    * TagsIndexButton
  * ButtonGroup3
    * LogoutButton

## MainContentContainer
* MainContentContainer
  * SlidingPanelContainer(hidden)
  * NotesIndexContainer
  * MainContentContainer

## OverlayContainer
* OverlayContainer(hidden)
  * NewNoteForm
  * NewNotebookForm
  * NewTagForm



# First Draft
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
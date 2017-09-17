# React Component Hierarchy

## Root
* Root
  * App
    * NavBarContainer
    * MainContentContainer
    * OverlayContainer

## NavBarContainer
* NavBarContainer
  * Icon
  * ButtonGroup
    * NewNoteButton
  * ButtonGroup
    * NotesIndexButton
    * NotebooksIndexButton
    * TagsIndexButton
  * ButtonGroup
    * LogoutButton

## MainContentContainer
* MainContentContainer
  * SlidingPanelContainer
  * NotesIndexContainer
  * MainContentContainer

## OverlayContainer
* OverlayContainer(hidden)
  * NewNoteForm
  * NewNotebookForm
  * NewTagForm
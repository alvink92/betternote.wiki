# Routes

## API Endpoints

### ```users```
* ```POST /api/users``` - user signup
// GET /api/users - get by session token?

### ```session```
* ```POST /api/session``` - login user
* ```DELETE /api/session``` - logout user

### ```notes```
* ```GET api/notes``` - gets all of current user's notes
* ```POST api/notebooks/:notebookId/notes``` - creates a new note under notebookId
* ```PATCH api/notes/:id``` - updates note by note id
* ```GET api/notes/:id``` - gets note by note id
* ```DELETE api/notes/:id``` - deletes note by note id

### ```notebooks```
* ```GET api/notebooks``` - get all of current user's notebooks
* ```POST api/notebooks``` - creates a new notebook
* ```PATCH api/notebooks/:id``` - updates notebook by notebook id
* ```GET api/notebooks/:id``` - gets notebook by notebook id
* ```DELETE api/notebooks/:id``` - deletes a notebook by notebook id
* ```GET api/notebooks/:id/notes``` - gets ids of notes that belong to notebook with notebook id

### ```tags```
* ```GET api/tags``` - get all current user's tags
* ```POST api/tags``` - creates a new tag
* ```PATCH api/tags/:id``` - updates tag by tag id
* ```GET api/tags/:id``` - gets tag by tag id
* ```DELETE api/tags/:id``` - deletes tag by tag id
* ```GET api/tags/:id/notes``` - gets ids of notes with tag with tag id

# Frontend Routes
* ```/login``` - user login form
* ```/signup``` - user account creation form
* ```/notes``` - notes index
* ```/notes/new``` - note creation form
* ```/notes/:noteId``` - shows note by note id on main content view
* ```/notebooks``` - shows sliding notebooks index panel
* ```/notebooks/new``` - notebook creation form
* ```/notebooks/:notebookId/notes``` - notes index filtered by notebookId
* ```/tags``` - shows sliding tags index panel
* ```/tags/new``` - tag creation form
* ```/tags/:tagId/notes``` - notes index filtered by tagId
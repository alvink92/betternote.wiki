# Routes

## API Endpoints

### users
* ```POST /api/users``` - user signup

### session
* ```POST /api/session``` - login user
* ```DELETE /api/session``` - logout user

### notes
* ```GET api/notes``` - gets all of current user's notes
* ```POST api/notes``` - creates a new note
* ```PATCH api/notes/:id``` - updates note by note id
* ```GET api/notes/:id``` - gets note by note id
* ```DELETE api/notes/:id``` - deletes note by note id

### notebooks
* ```GET api/notebooks``` - get all of current user's notebooks
* ```POST api/notebooks``` - creates a new notebook
* ```PATCH api/notebooks/:id``` - updates notebook by notebook id
* ```GET api/notebooks/:id``` - gets notebook by notebook id
* ```DELETE api/notebooks/:id``` - deletes a notebook by notebook id
* ```GET api/notebooks/:id/notes``` - gets notes that belong to notebook by notebook id

### tags
* ```GET api/tags``` - get all current user's tags
* ```POST api/tags``` - creates a new tag
* ```PATCH api/tags/:id``` - updates tag by tag id
* ```GET api/tags/:id``` - gets tag by tag id
* ```DELETE api/tags/:id``` - deletes tag by tag id
* ```GET api/tags/:id/notes``` - gets notes with tag of tag id

# Frontend Routes
* /login
* /signup

* /notes
* /notes/new
* /notes/:noteId

* /notebooks
* /notebooks/new
* /notebooks/:notebookId/notes

* /tags
* /tags/new
* /tags/:tagId/notes
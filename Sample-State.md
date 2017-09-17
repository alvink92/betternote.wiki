# Sample State

```
{
  entities: {
    notes: {
      1: {
        id: 1,
        authorId: 1,
        notebookId: 1,
        title: "8 Recipes for Octopus",
        body: "Here are 8 recipes for octopus, one for each arm!"
      },
      2: {
        id: 2,
        authorId: 1,
        notebookId: 2,
        title: "Original Poem by me",
        body:
          "Roses are red, violets are blue, octopuses can turn red, and they can turn blue"
      },
      3: {
        id: 1,
        authorId: 1,
        notebookId: 1,
        title: "My Original Snickerdoodle Recipe",
        body: "Here is a recipe for my original snickerdoodles with a twist!"
      }
    },
    notebooks: {
      1: {
        id: 1,
        ownerId: 1,
        title: "Recipes",
        notesIndices: [1, 3]
      },
      2: {
        id: 2,
        ownerId: 1,
        title: "Poems",
        notesIndices: [2]
      }
    },
    tags: {
      1: {
        id: 1,
        ownerId: 1,
        name: "original",
        notesIndices: [2, 3]
      },
      2: {
        id: 2,
        ownerId: 1,
        name: "recipe",
        notesIndices: [1, 3]
      },
      3: {
        id: 3,
        ownerId: 1,
        name: "octopus",
        notesIndices: [1, 2]
      }
    }
  },
  ui: {
    currentNote: 1,
    notesDisplay: [1, 2],
    autoSaving: true,
    mainContentFullscreen: false,
    slidingPanel: {
      notebooks: true,
      tags: false
    },
    newForm: {
      note: false,
      notebook: false,
      tag: false
    }
  },
  errors: {
    general: [
      "Note title can't be left blank",
      "Note body can't be left blank"
    ],
    sessionErrors: ["Username/password is invalid!"]
  },
  session: {
    currentUser: {
      id: 1,
      username: "notetaker23@gmail.com",
      email: "notetaker23@gmail.com"
    }
  }
};
```
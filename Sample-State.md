# Sample State

```
{
  entities: {
    notes: {
      1: {
        id: 1,
        notebook: {title: "Recipes"},
        title: "8 Recipes for Octopus",
        body: "Here are 8 recipes for octopus, one for each arm!"
      },
      2: {
        id: 2,
        notebook: {title: "Poems"},
        title: "Original Poem by me",
        body:
          "Roses are red, violets are blue, octopuses can turn red, and they can turn blue"
      },
      3: {
        id: 1,
        notebookId: {title: "Recipes"},
        title: "My Original Snickerdoodle Recipe",
        body: "Here is a recipe for my original snickerdoodles with a twist!"
      }
    },
    notebooks: {
      1: {
        id: 1,
        title: "Recipes"
      },
      2: {
        id: 2,
        ownerId: 1,
        title: "Poems"
      }
    },
    tags: {
      1: {
        id: 1
        name: "original"
      },
      2: {
        id: 2
        name: "recipe"
      },
      3: {
        id: 3
        name: "octopus"
      }
    }
  },
  ui: {
    noteDisplay: 1
    notesIndexTile: "TAG: OCTOPUS"
  }, 
  errors: {
    notes: ["Note title can't be left blank", "Note body can't be left blank"],
    notebooks: ["Notebook must contain a title"],
    tags: ["Tags must not be null"],
    session: ["Username/password is invalid!"]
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
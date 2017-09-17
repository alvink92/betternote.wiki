# Sample State
{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        author_id: 11,
        likes: 12,
        // current_user_likes allows us to know whether to post or delete a user's like!
        current_user_likes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        author_id: 25,
        likes: 45,
        current_user_likes: true
      },
      3: {
        id: 3,
        body: "mayhaps I will sleep for the winter",
        author_id: 25,
        likes: 16,
        current_user_likes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    currentUser: {
      id: 57,
      username: "blue_hawk",
      img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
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
}
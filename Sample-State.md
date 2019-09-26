```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "emily@gmail.com",
        authoredBoards: [1, 2, 3]
      },
      2: {
        id: 2,
        email: "jenny@gmail.com",
        authoredBoards: [4]
      }
    },
    boards: {
      1: {
        id: 1,
        authorId: 1,
        name: "Street Fashion"
      },
      2: {
        id: 2,
        authorId: 1,
        name: "DIY"
      },
      3: {
        id: 3,
        authorId: 1,
        name: "Home Decor"
      },
      4: {
        id: 4,
        authorId: 2,
        name: "Wedding dresses"
      }
    },
    pins: {
      1: {
        id: 1,
        authorId: 1,
        boardId: 1,
        title: "Colorblock skirt"
        description: "Designed by Marc Jacobs"
      },
      2: {
        id: 2,
        authorId: 1,
        boardId: 2,
        title: "DIY photo frame"
      },
      3: {
        id: 3,
        authorId: 1,
        boardId: 3,
        title: "Suede armchair"
        description: "Teal"
      },
      4: {
        id: 4,
        authorId: 2,
        boardId: 4,
        title: "Lace wedding dress"
      }
    },
    follows: {
      1: {
        followerId: 1,
        followeeId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password."],
    pinForm: ["Pin must be an image."]
  }
}
```
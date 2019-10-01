```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "emily@gmail.com",
        firstName: "Emily",
        lastName: "Johnson",
        location: "New York",
        boardIds: [1, 2, 3],
        pinIds: [1, 2, 3],
        userFollowIds: [ 5, 6, 7],
        boardFollowIds: [2],
        followerIds: [4]
      },
      2: {
        id: 2,
        email: "jenny@gmail.com",
        firstName: "Jenny",
        lastName: "Johnson",
        location: "Boston",
        boardIds: [4],
        pinIds: [4],
        userFollowIds: [ 2, 6, 7],
        boardFollowIds: [9, 10, 11],
        followerIds: [4, 6, 7]
      }
    },
    boards: {
      1: {
        id: 1,
        authorId: 1,
        name: "Street Fashion",
        description: "NYC street fashion for all seasons",
        pinIds: [1],
        followerIds: [2, 5, 6]
      },
      2: {
        id: 2,
        authorId: 1,
        name: "DIY",
        description: "Fun at-home projects",
        pinIds: [2],
        followerIds: [2, 8, 9]
      },
      3: {
        id: 3,
        authorId: 1,
        name: "Home Decor",
        pinIds: [3],
        followerIds: [1, 2, 3]
      },
      4: {
        id: 4,
        authorId: 2,
        name: "Wedding dresses"
        pinIds: [4]
        followerIds: []
      }
    },
    pins: {
      1: {
        id: 1,
        authorId: 1,
        boardId: 1,
        title: "Colorblock skirt"
        description: "Designed by Marc Jacobs",
        imageURL: "http://www.stylebistro.com/lookbook/Dresses+Skirts/Ms27388_sOt/angle/-VJOTLHvUJo"
      },
      2: {
        id: 2,
        authorId: 1,
        boardId: 2,
        title: "DIY photo frame",
        imageURL: "https://thriftdiving.com/wp-content/uploads/2017/11/How-to-Make-DIY-Picture-Frames-to-Frame-Anything-Thrift-Diving.jpg",
        linkURL: "https://thriftdiving.com/how-to-make-diy-picture-frames-without-power-tools/",
      },
      3: {
        id: 3,
        authorId: 1,
        boardId: 3,
        title: "Suede armchair",
        description: "Teal",
        imageURL: "https://www.houzz.com/product/115452395-gdf-studio-michaela-mid-century-velvet-accent-chair-teal-midcentury-armchairs-and-accent-chairs"
      },
      4: {
        id: 4,
        authorId: 2,
        boardId: 4,
        title: "Lace wedding dress"
        imageURL: "https://www.kleinfeldbridal.com/product/enaura-bridal-embellished-lace-and-tulle-v-neck-a-line-wedding-dress-ef603/"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Invalid username or password."],
    pinForm: ["Pin must be an image."]
  },
  session: { currentUserId: 5 }
}
```
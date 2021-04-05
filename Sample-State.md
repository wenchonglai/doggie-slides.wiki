```js
{ 
  entities: {
    users: {
      1: {
        id: 1,
        email: "user@mail.com"
      },
      // there should be only one user before the bonus feature of collaboration 
    },

    docs: {
      1: {
        id: 1,
        filename: "presentation",
        ownerId: 1,
        slideIds: [1, 2]
      },
      // there should be only one doc
    },

    slides: {
      1: {
        id: 1,
        docId: 1,
        order: 1,   
        skipped: false,            
        groupIds: [1,2],
        wrapperIds: [1,2,3,4],
      },
      2: {
        id: 2,
        docId: 1,
        order: 0,   
        skipped: true,            
        groupIds: [],
        wrapperIds: [5,6]
      },
      //...
    },

    groups: {
      1: {
        id: 1,
        sliceId: 1,
        order: 2,
        transformString: "",
        wrapperIds: [2, 4]
      },
      2: {
        id: 2,
        sliceId: 1,
        order: 1,
        transformString: "translate(50 100)",
        wrapperIds: [3]
      },
      //...
    },

    wrappers: {
      1: {
        id: 1,
        objectId: 1,
        groupId: null,
        slideId: 1,
        order: 0,
        type: "TEXTBOX",
        width: 300,
        height: 150,
        transformString: "",
      },
      2: {
        id: 2,
        objectId: 1,
        groupId: 1,
        slideId: 1,
        order: 3,
        type: "SHAPE",
        width: 50,
        height: 50,
        transformString: "rotate(45)"
      },
      3: {
        id: 3,
        objectId: 1,
        groupId: 2,
        slideId: 1,
        order: 1,
        type: "IMAGE",
        width: 100,
        height: 100,
        transformString: "scale(1 0.5)"
      },
      4: {
        id: 4,
        objectId: 2,
        groupId: 1,
        slideId: 1,
        order: 2,
        type: "IMAGE",
        width: 200,
        height: 200,
        transformString: "translate(50 50)"
      },
      5: {
        id: 5,
        objectId: 2,
        groupId: null,
        slideId: 2,
        order: 2,
        type: "TEXTBOX",
        width: 20,
        height: 20,
        transformString: ""
      },
      6: {
        id: 6,
        objectId: 2,
        groupId: null,
        slideId: 2,
        order: 1,
        type: "SHAPE",
        width: 20,
        height: 20,
        transformString: "translate(100 0)"
      },
      //...
    },

    shapes: {
      1: {
        id: 1,
        wrapperId: 2,
        type: "RECTANGLE",
        pathString: "",
        styleString: "fill=#000000"
      },
      2: {
        id: 2,
        wrapperId: 6,
        type: "CIRCLE",
        pathString: "",
        styleString: "stroke-width=6; stroke=blue"
      },
      //...
    },

    images: {
      1: {
        id: 1,
        wrapperId: 3,
        width: 240,
        height: 120,
        transformString: "scale(0.5 1) translate(-10 -10)",
        styleString: ""
      },
      2: {
        id: 2,
        wrapperId: 4,
        width: 100,
        height: 100,
        transformString: "scale(2 2)",
        styleString: ""
      },
      //...
    },

    textboxes: {
      1: {
        id: 1,
        wrapperId: 1,
        text: "Hello World!",
        styleIds: [1, 2]
      },
      2: {
        id: 2,
        wrapperId: 5,
        text: "yo!"
        styleIds: []
      },
      //...
    },

    textStyles: {
      1: {
        id: 1,
        textboxId: 1,
        styleString: "font: 300 16px Times",
        offset: 0
      },
      2: {
        id: 2,
        textboxId: 1,
        styleString: "font: 800 16px; fill: red",
        offset: 6
      },
      //...
    }
  },

  session: { currentUserId: 1 },

  errors: {
    login: [
      "Incorrect username/password combination",
      "Not connected to the server",
    ],
    collaboration: [
      "Cannot collaborate on the same element",
    ],
    performance: [
      "Text too long",
      "Too many objects",
      "Too many text styles"
    ]
  },

  ui: {
    viewMode: "FILM_STRIP"//, "GRID", "PRESENTATION"
    currentSlideId: 1,
  },
}
```
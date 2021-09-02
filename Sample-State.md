```JavaScript
{

  entities: {

    users: {
      5: {
        id: 5, 
        email: "zariah123@verizon.net", 
        fullName: "Zariah Hopper",
        workspaceId: 2
      },
      9: {
        id: 9, 
        email: "phillip@reynholm.com"
      },
      12: {
        id: 12, 
        email: "leslie_rau@yahoo.com", 
        fullName: "Leslie Rau",
        workspaceId: 5
      },
      8: {
        id: 8, 
        email: "humberto@organi.test",
        workspaceId: 2
      },
      15: {
        id: 15, 
        email: "willhercules@gmail.com",
        fullName: "Hercules Willis"
      }
    },

    tasks: {
      24: {
        id: 24,
        title: "Reach out to Jenna from partner company about pooling some resources",
        startDate: "08/26/21",
        dueDate: "08/30/21",
        status: "working on it",
        wordsContained: ["reach", "out", "to", "Jenna", "from", "partner", "company", "about", "pooling", "some", "resources", "working", "on", "it", "August"],
        listId: 18,
        boardId: 6,
      },
      7: {
        id: 7,
        title: "Complete wireframe for new app concept",
        wordsContained: ["complete", "wireframe", "for", "new", "app", "concept"],
        listId: 3,
        boardId: 6,
      },
      12: {
        id: 12,
        title: "Email tech support about resolving software issue",
        status: "done",
        wordsContained: ["email", "tech", "support", "about", "resolving", "software", "issue", "done"],
        listId: 2,
        boardId: 11,
      },
      29: {
        id: 29,
        title: "Figure out why device side light doesn't turn off when expected",
        startDate: "08/26/21",
        dueDate: "09/30/21",
        status: "stuck",
        wordsContained: ["figure", "out", "why", "device", "side", "light", "doesn't", "turn", "off", "when", "expected", "August", "September", "stuck"],
        listId: 5,
        boardId: 2,
      }
    },

    columns: {
      3: {
        id: 3,
        taskId: 84,
        type: "status",
        restricted: "false"
      },
      5: {
        id: 5,
        taskId: 12,
        type: "timeline",
        restricted: "true"
      },
      2: {
        id: 2,
        taskId: 29,
        type: "people",
        restricted: "true"
      }
    },

    lists: {
      12: {
        id: 12,
        creatorId: 8,
        color: "green",
        boardId: 11
      },
      6: {
        id: 6,
        creatorId: 12,
        color: "yellow",
        boardId: 4
      }
    },

    boards: {
      11: {
        id: 11,
        creatorId: 8,
        workspaceId: 3,
        name: "September Project"
      },
      6: {
        id: 6,
        creatorId: 5,
        workspaceId: 2,
        name: "Ant Colony Game"
      }
    },

    comments: {
      10: {
        id: 10,
        authorId: 12,
        taskId: 19,
        body: "This is a great idea! Maybe we could even make it possible for users to edit their own stuff."
      },
      23: {
        id: 23,
        authorId: 8,
        taskId: 19,
        body: "Glad this was brought up - I'll get right on it."
      }
    },

    likes: {
      3: {
        id: 3,
        userId: 12,
        commentId: 16
      },
      18: {
        id: 18,
        userId: 5,
        commentId: 13
      }
    },

    activities: {
      16: {
        id: 16,
        userId: 12,
        taskId: 7,
        timeAgo: "3d",
        description: "Leslie Rau - Timeline - Update"
      },
      4: 
        id: 4,
        userId: 22,
        taskId: 13,
        timeAgo: "16h",
        description: "Thomas Smith - Status - Delete"
      }
    },

    usersTasks: {
      14: {
        id: 14,
        userId: 7,
        taskId: 3
      },
      2: {
        id: 2,
        userId: 16,
        taskId: 15
      }
    },

    workspaces: {
      8: {
        id: 8,
        leaderId: 12,
        boardId: 3
      },
      11: {
        id: 11,
        leaderId: 4,
        boardId: 13
      }
    }

  },

  ui: {
    loading: false
  },

  session: {
    currentUser: 12
  },

  errors: {
    login: ["Incorrect email or password"]
  },

}
```
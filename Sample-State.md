```JavaScript
{

  entities: {

    users: {
      5: {
        id: 5, 
        email: "zariah123@verizon.net", 
        full_name: "Zariah Hopper",
        workspace_id: 2
      },
      9: {
        id: 9, 
        email: "phillip@reynholm.com"
      },
      12: {
        id: 12, 
        email: "leslie_rau@yahoo.com", 
        full_name: "Leslie Rau",
        workspace_id: 5
      },
      8: {
        id: 8, 
        email: "humberto@organi.test",
        workspace_id: 2
      },
      15: {
        id: 15, 
        email: "willhercules@gmail.com",
        full_name: "Hercules Willis"
      }
    },

    tasks: {
      24: {
        id: 24,
        title: "Reach out to Jenna from partner company about pooling some resources",
        start_date: "08/26/21",
        due_date: "08/30/21",
        status: "working on it",
        words_contained: ["reach", "out", "to", "Jenna", "from", "partner", "company", "about", "pooling", "some", "resources", "working", "on", "it", "August"],
        list_id: 18,
        board_id: 6,
      },
      7: {
        id: 7,
        title: "Complete wireframe for new app concept",
        words_contained: ["complete", "wireframe", "for", "new", "app", "concept"],
        list_id: 3,
        board_id: 6,
      },
      12: {
        id: 12,
        title: "Email tech support about resolving software issue",
        status: "done",
        words_contained: ["email", "tech", "support", "about", "resolving", "software", "issue", "done"],
        list_id: 2,
        board_id: 11,
      },
      29: {
        id: 29,
        title: "Figure out why device side light doesn't turn off when expected",
        start_date: "08/26/21",
        due_date: "09/30/21",
        status: "stuck",
        words_contained: ["figure", "out", "why", "device", "side", "light", "doesn't", "turn", "off", "when", "expected", "August", "September", "stuck"],
        list_id: 5,
        board_id: 2,
      }
    },

    columns: {
      3: {
        id: 3,
        task_id: 84,
        type: "status",
        restricted: "false"
      },
      5: {
        id: 5,
        task_id: 12,
        type: "timeline",
        restricted: "true"
      },
      2: {
        id: 2,
        task_id: 29,
        type: "people",
        restricted: "true"
      }
    },

    lists: {
      12: {
        id: 12,
        creator_id: 8,
        color: "green",
        board_id: 11
      },
      6: {
        id: 6,
        creator_id: 12,
        color: "yellow",
        board_id: 4
      }
    },

    boards: {
      11: {
        id: 11,
        creator_id: 8,
        workspace_id: 3,
        name: "September Project"
      },
      6: {
        id: 6,
        creator_id: 5,
        workspace_id: 2,
        name: "Ant Colony Game"
      }
    },

    comments: {
      10: {
        id: 10,
        author_id: 12,
        task_id: 19,
        body: "This is a great idea! Maybe we could even make it possible for users to edit their own stuff."
      },
      23: {
        id: 23,
        author_id: 8,
        task_id: 19,
        body: "Glad this was brought up - I'll get right on it."
      }
    },

    likes: {
      3: {
        id: 3,
        user_id: 12,
        comment_id: 16
      },
      18: {
        id: 18,
        user_id: 5,
        comment_id: 13
      }
    },

    activities: {
      16: {
        id: 16,
        user_id: 12,
        task_id: 7,
        time_ago: "3d",
        description: "Leslie Rau - Timeline - Update"
      },
      4: 
        id: 4,
        user_id: 22,
        task_id: 13,
        time_ago: "16h",
        description: "Thomas Smith - Status - Delete"
      }
    },

    users_tasks: {
      14: {
        id: 14,
        user_id: 7,
        task_id: 3
      },
      2: {
        id: 2,
        user_id: 16,
        task_id: 15
      }
    },

    workspaces: {
      8: {
        id: 8,
        leader_id: 12,
        board_id: 3
      },
      11: {
        id: 11,
        leader_id: 4,
        board_id: 13
      }
    }

  },

  ui: {
    loading: false
  },

  session: {
    current_user: 12
  },

  errors: {
    login: ["Incorrect email or password"]
  },

}
```
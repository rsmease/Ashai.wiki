 ```javascript
const prospectiveState = {
  entities: {
    users: {
      1: {
        id: 1,
        name: "John Snow",
        email: "jsnow@thewall.got",
        password_digest: "[protected]",
        bio: null,
        profile_image_url:
         "https://media.giphy.com/media/xTcnTehwgRcbgymhTW/giphy.gif",
        task_ids: [1, 27, 1242, 1243]
      },
      2: {
        id: 2,
        name: "Lord Varys",
        email: "varys@kingslanding.got",
        password_digest: "[protected]",
        bio: "spying",
        profile_image_url: null,
        task_ids: [4, 28]
      }
    },
    tasks: {
      1: {
        id: 1,
        creator_id: 2,
        project_id: null,
        name: "Slay the Night King",
        due_date: null,
        completion_status: false,
        description: null,
        assignee_id: 1,
        parent_task_id: null
      },
      4: {
        id: 4,
        creator_id: 2,
        project_id: 1,
        name: "Buy more silk",
        due_date: null,
        completion_status: false,
        description: "Cheaper in Slaver's Bay",
        assignee_id: 2,
        parent_task_id: null
      }
    },
    projects: {
      1: {
        id: 1,
        owner_id: 2,
        name: "Varys Recurring Errands",
        description: "errands to run while travelling",
        task_ids: [4],
        member_ids: [2]
      }
    },
    teams: {
      1: {
        id: 1,
        owner_id: 2,
        name: "Small Council",
        description: "Advisors to Queen Danaerys",
        member_ids: [2]
      }
    }
  },
  ui: {},
  errors: {
    session_errors: ["Username already taken"]
  },
  session: {
    currentUser: {
      id: 1,
      name: "John Snow",
      email: "jsnow@thewall.got",
      password_digest: "[protected]",
      bio: null,
      profile_image_url:
       "https://media.giphy.com/media/xTcnTehwgRcbgymhTW/giphy.gif",
      task_ids: [1, 27, 1242, 1243]
    }
  },
};
```